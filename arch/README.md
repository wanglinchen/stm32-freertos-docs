# stm32-freertos 架构文档

本目录回答一个问题：**这套固件为什么这样切分，各块的边界在哪，改一处会牵动谁。**
需求（"应该怎样"）在 `boot/docs/reqs/`，实现细节在各自仓库的 `README.md` 与源码注释里，这里只写结构与约束。

![系统架构总览](../assets/arch-overview.png)

## 文档清单

| 文档 | 内容 | 什么时候看 |
| --- | --- | --- |
| [01-partition-and-image.md](01-partition-and-image.md) | Flash/RAM 分区、升级包格式、向量表与 VTOR 约束 | 改分区、改升级包、加 A/B 槽、排查"跳过去就 HardFault" |
| [02-boot-sequence.md](02-boot-sequence.md) | 上电到 runtime 接管的完整时序、失败分支、灯/蜂鸣语义 | 改 boot 流程、加升级通道、对灯语 |
| [03-layer-model.md](03-layer-model.md) | 分层与依赖方向、命名前缀、跨层接口、两套栈的差异 | 新增文件放哪层、能不能 include、评审 |
| [04-runtime-os.md](04-runtime-os.md) | `osl` 层的 FreeRTOS 移植：配置取舍、任务/临界区/panic、ABI 约束 | 写任务、调优先级、进 HardFault、升级内核 |

## 一页纸总览

系统是**双镜像**结构：一颗 STM32F429IGT6（1 MB Flash / 128 KB SRAM）上同时放 bootloader 和一份应用，
bootloader 永远在 `0x08000000` 原地执行（v1.5 起支持"先收包到 S4、下次启动搬进 S0-S3"的自身升级，
执行地址不变、镜像可换）；应用有两个槽（A `0x08020080` / B `0x08080080`），谁生效由 EEPROM 里的元数据决定，槽内前 128 字节是镜像头。

| 维度 | boot 镜像 | runtime 镜像 |
| --- | --- | --- |
| 运行地址 | `0x08000000`（64 KB 运行区 S0-S3 + 64 KB 暂存区 S4） | A 槽 `0x08020080`（384 KB）/ B 槽 `0x08080080`（512 KB） |
| 时钟 | HSI 16 MHz，不切 SYSCLK；SD 通道另开 PLL 只为 SDIO 出 48 MHz（`bsl_board_pll48_init()`，不依赖晶振） | `SystemCoreClock`（`SystemInit` 配置，FreeRTOS 按它算 tick） |
| 底层依赖 | 自写寄存器头 `stm32f4_regs.h`，不用 ST HAL | ST HAL + CMSIS（`hal/`）+ FreeRTOS 内核（`osl/vendor`） |
| 分层 | `apl → fml → bsl`（无 `osl`） | `apl → fml → bsl`；`osl`、`hal` 是**公共底座**，任何层都可调用 |
| 职责 | 选槽/校验/接收/跳转，不带业务 | 业务主体 + 调度器；启动成功后清 `btry` |
| 出问题时的表现 | 两槽皆坏 → 红灯 1 Hz 闪 + 同频蜂鸣（恢复模式） | 黄灯（R+G）1 Hz 闪 + 同频蜂鸣 |

四条贯穿全系统的硬约束：

1. **向量表对齐**：`SCB->VTOR` 要求低 7 位为 0，所以 app 区前 128 B 让给镜像头，payload 从 `0x08020080` 开始，天然对齐。
2. **浮点 ABI 一致**：runtime 用 CM4F 端口，全工程必须 `-mfpu=fpv4-sp-d16 -mfloat-abi=hard`；与软浮点目标混链会在第一次任务切换进 UsageFault。
3. **竖梯只向下依赖**：`apl → fml → bsl` 逐级向下，`hal` 不 include 任何自研层。
   例外是 `osl` 与 `hal` 这两个**公共底座**：它们不在栈里占格子，`apl`/`fml`/`bsl` 任何一层都可以直接调
   （延时、任务、临界区、日志、panic 属于 OS 能力，不是"下层功能"），底座自身不反向依赖业务层。
4. **命名**：公开符号的层前缀只出现一次（`bsl_led_set`，不是 `bsl_board_led_set`）。
5. **boot 自更新的搬运代码必须住 SRAM**：擦 S0 时 CPU 正在从 S0 取指，所以搬运器放在 `.ramfunc`（`>RAM AT> FLASH`，启动时拷入），且不调用任何 Flash 里的函数；`.data` 放函数会编译失败，已验证。

## 代码在哪

| 路径 | 作用 |
| --- | --- |
| `boot/` | bootloader（`apl/boot_main.c` 是唯一主流程） |
| `runtime/` | 应用镜像（`apl/main/app_main.c` 是入口） |
| `docs/` | 共享文档：本目录（架构）；需求在 `boot/docs/reqs/` |
| `scripts/` | 工作区级构建/烧录脚本（产物按 `out/<时间戳>/` 归档） |
| `tools/` | 预置工具链与 OpenOCD（`tools/build/`、`tools/flash/`） |
| `workspace/` | 工作区辅助脚本 |
| `out/` | 构建产物归档；`out/tmp/` 放临时调试产物（未跟踪） |

仓库用 `repo` 管理，7 个子仓库各自独立提交，每个都配 `github`（SSH）与 `server`（本地 bare）双远端，推送两边保持同步。

## 现状与差距

文档描述的是**目标架构**，与代码现状的差异集中在这里，改动时以这张表为准：

| 项 | 目标 | 现状 |
| --- | --- | --- |
| runtime 调度 | 业务跑在 `osl` 提供的 FreeRTOS 任务上 | 已实现：`osl_init()` → `bsl_ota_mark_boot_ok()` → 建 `led`/`hb` 两个任务 → `osl_start()`；`FLASH 24416 B`（A 槽 5.32% / B 槽 4.66%） |
| runtime 底层 | 走 `hal/` 的 ST HAL 封装 | 已实现：`bsl_board_init()` + `bsl_led`/`bsl_uart`/`bsl_i2c`/`bsl_ota`/`bsl_panic`，不再引用 `hal_time.h` / `hal_uart.h` |
| 构建框架 | `make` + Kconfig（`scripts/build/build.py update` 生成各层 Kconfig/Makefile） | 已实现：`toolchain.make`、`scripts/build/build.py`、根 `Kconfig`/`Makefile` 齐备；A/B 槽用 `-Slot a\|b` 切换 |
| 红灯 / 黄灯 / 蜂鸣 | boot 异常红灯 1 Hz 闪 + 同频蜂鸣；runtime 异常黄灯（R+G）1 Hz 闪 + 同频蜂鸣 | 已实现（`led-indicator.md` v1.7，上板采样通过）：`boot/apl/boot_ind.c`、`runtime/apl/main/app_main.c`、RGB 三通道宏（PH10/11/12）、`BSL_BUZZER_ON_MS` 10% 占空比 |
| boot 掉电 / 崩溃现场 | 擦写中低压中止；崩溃现场跨复位可查 | 已实现（boot v1.4）：`bsl_pvd`（2.7 V 闸门，`-3` 中止）、`fml_panic` + `runtime/bsl/bsl_panic`（EEPROM 0xE0，32 B），`boot/tools/check_parity.py` 守两侧布局 |
| boot 现场交互 | 恢复模式下可查询与干预 | 已实现：`apl/boot_cli.c` 命令行（`info`/`slot`/`floor`/`sig`/`bootup`/`bootinfo`/`clear`/`panic`/`sd`/`sdupdate`/`upgrade`/`reboot`） |
| 防降级 / 签名 / boot 自更新 | 旧版不许跑；镜像必须验签；boot 能串口升级 | 已实现（boot v1.5）：`fml_floor`（EEPROM 0xC0）、`fml_sign` + `fml_sha256`（HMAC-SHA256，hdr v2）、`fml_bootota`（S4 暂存 + `.ramfunc` RAM 搬运）；均**未上板** |
| 离线升级（SD 卡） | 不接电脑也能升级：卡上放包，按键或敲命令刷 | 已实现（boot v1.6/v1.7）：`bsl_sd`（SDIO 1 位，CMD17 单块）+ `fml_fat32`（只读根目录 8.3 名）+ `fml_sdupdate`（文件优先、裸块回退）；`sdupdate a\|b\|boot`、上电按住 KEY1；启动链已上板，插卡实测未做 |
| 上板验证 | 全部验收标准实测 | **未做**：探针未连（`unable to find a matching CMSIS-DAP device`），所有 AC 停在"代码就绪" |

## 维护约定

- 图源是 `assets/arch-overview.svg`，PNG 由 Edge headless 渲染（深色底 `#0d1117`），改图先改 SVG 再导出，别直接改 PNG。
- 分区地址、时序常量的**唯一真相**在代码里（`boot/fml/fml_image.h`、`boot/hal/stm32f429.ld`、`runtime/hal/chip/linker/stm32f429igx_flash.ld`（槽基址由 `make SLOT=` 经 `--defsym` 传）、各 `*_MS` 宏）；文档与代码冲突时以代码为准，并回来改文档。
- 需求编号（`R-LED-xx`、`AC-xx`）只引用不复制，避免两处漂移。
