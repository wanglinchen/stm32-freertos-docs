# 02 · 启动与升级时序

从按下 RESET 到 runtime 接管，boot 做九件事：**初始化 → 报现场（复位源 / 电压 / 上次崩溃）→ boot 自更新闸门 → （可选）按住 KEY1 走 SD 升级 → （可选）等 `Y`/`B` 进串口升级 → 读元数据与防降级下限 → 校验两槽（含验签、floor）→ 选槽并记录尝试 → 跳转 / 回滚 / 恢复**
（A/B 双槽，REQ-OTA-001 v1.3；v1.4 加 PVD 闸门、panic 记录与恢复模式命令行；v1.5 加防降级、签名验签与 boot 自更新；v1.6 加 SD 卡升级通道）。本文按执行顺序展开，末尾给失败分支与常量表；
灯语的目标语义以 `boot/docs/reqs/led-indicator.md`（REQ-LED-001 v1.6）为准。

## 1. 主流程

| 步 | 动作 | 串口输出 | 灯 |
| --- | --- | --- | --- |
| 1 | `bsl_board_init()`：HSI 16 MHz、APB 不分频、GPIO/USART 时钟、SysTick 1 ms、LED 全灭、EEPROM 初始化、USART 115200（USART1 或 USART3，编译期定）；随后 `bsl_pvd_init()` 开 2.7 V 欠压检测 | `===== stm32f429 bootloader v1.6 =====` | 全灭 |
| 1.1 | 读 `RCC_CSR` 复位标志 → 打印 → 写 `RMVF` 清除；读 `PWR_CSR.PVDO` 报当前电压判据；读 OPTCR 报 boot 区写保护状态 | `[boot] reset cause: por`、`[boot] pvd: 3300 mV, ok`、`[boot] warn: boot sectors S0-S4 not fully write-protected` | 全灭 |
| 1.2 | 若 EEPROM 0xE0 有 CRC 正确的 panic 记录 → 打印一条 | `[boot] last panic: kind=HardFault count=2 slot=A pc=.. lr=.. cfsr=.. hfsr=..` | 全灭 |
| **1.3** | **`fml_bootota_boot_guard()`：boot 自更新闸门**。有 pending 记录且暂存区包有效 → 关中断、调 RAM 拷贝器搬 S4 → S0-S3 → 跳新 boot（**不返回**）；否则正常往下走 | `[boot] boot-ota: pending v5` → `copying 18860 bytes from stage to run area ...` / `stage invalid (<原因>), drop it` | 全灭 |
| 2 | 进入运行态：蓝灯 1 Hz 翻转，保持 `FML_BOOT_BLINK_MS`(1000 ms) 展示窗口 | `[boot] run` | 蓝 1 Hz 闪 |
| 2.1 | 展示窗口后 `FML_OTA_TRIGGER_MS`(400 ms) 内等 `Y`（app 升级）或 `B`（boot 升级） | — | — |
| **2.2** | **KEY1 按住 → SD 卡升级（v1.6）**：`bsl_board_pll48_init()` 开 SDIO 时钟 → 认卡 → 取包（FAT32 根目录 `RUNTIME.BIN`，无则回落 LBA 2048 裸块）→ 核包头与 Reset 落点 → 写"非生效槽"（生效槽可跑就写另一个，坏了原地刷）→ 写元数据 → 复位。不按键**不触发**（刻意不做"插卡就刷"） | `[boot] KEY1 held: sd card upgrade` → `[sd] target slot B ...` → `[sd] 16384/25024 B` | 蓝 1 Hz 继续 |
| 3 | `fml_meta_load()`：读 AT24C02 双副本，按 `seq` 选较新且 CRC 正确的一份 | `[boot] meta: slot=A btry=0 seq=7` / `[boot] meta: none ...` | 蓝 1 Hz 继续 |
| 3.1 | `fml_floor_load()`：读防降级下限（EEPROM 0xC0） | `[boot] floor: v2 (anti-rollback)` / `(unset)` | — |
| 4 | 两槽各 `fml_image_check()`（含 CRC32 + 验签），通过的打一行版本信息，不通过的打 `invalid` | `[boot] slot A: v3 build=.. size=.. crc=.. sig=ok` / `slot B: invalid` | — |
| 4.1 | 校验通过但 `img_ver < floor` 的槽置为无效 | `[boot] slot B: v1 below floor v2, rejected` | — |
| 5 | 选槽：生效槽可用且 `btry < 3` → 用它；`btry ≥ 3` → 换另一槽（回滚）；生效槽坏 → 换另一槽；两槽都不可用 → 恢复模式 | `[boot] switch: slot ...` / `[boot] rollback: slot ...` | — |
| 5.1 | `btry+1` **先落盘**（写较旧的 EEPROM 副本并回读校验），再跳转 | `[boot] boot slot A attempt 1/3` | — |
| 6 | `bsl_led_all_off()` → 绿灯亮 `FML_GREEN_SHOW_MS`(300 ms)（先全灭是为了盖掉前面失败的升级留下的红灯） | `[boot] jumping to slot A` | 绿常亮 300 ms |
| 6.1 | `release_before_jump()`：`bsl_sd_deinit()`（停 SDIO 时钟）+ `bsl_board_pll48_off()`（关 PLL48），把 boot 为 SD 卡打开的东西收回复位默认状态 | — | — |
| 7 | `fml_jump_to_image(槽基址)`：关中断 → 停 SysTick → 清 NVIC 全部使能/挂起 → 设 VTOR → `msr msp` + `bx Reset_Handler` | — | 交给 runtime |
| 7.1 | runtime 在 `osl_init()` 通过后调 `bsl_ota_mark_boot_ok()` 清 `btry` | `ota meta: boot ok, attempt counter cleared` | 绿 1 Hz 闪 |

**展示窗口是刻意加的时间成本**：`FML_BOOT_BLINK_MS = 1000 ms` 保证 1 Hz 闪烁至少有一个完整亮灭周期可见，
同时它的尾部就是 `Y` 触发窗口——脚本连发 3 s 的 `Y` 一定能撞上。

**`btry` 必须"先落盘再跳"**：跳进一个坏镜像后 CPU 不再受 boot 控制，这次尝试只能靠跳之前写下去的那一笔。

## 2. 跳转前的清理清单

这八步少一步，runtime 都会在启动早期莫名其妙地 HardFault —— 因为旧的中断还挂在 boot 的向量上、旧的 SysTick 还在打断新镜像：

0. `release_before_jump()`：SD 通道用过就把 SDIO 时钟停掉、PLL48 关掉（直接跳转不经过复位，app 会继承 PLL 已在跑的状态）；
1. `__disable_irq()`；
2. 关 SysTick（`SysTick->CTRL = 0`、清 `COUNTFLAG`）；
3. 逐组写 `NVIC_ICER`（0–7 组全清使能）；
4. 逐组写 `NVIC_ICPR`（清挂起）；
5. `SCB->VTOR = payload`（A `0x08020080` / B `0x08080080`）；
6. `msr msp, <payload[0]>`；
7. `bx <payload[1]>`。

不回到 `main`、不复位、不清 RAM：runtime 的启动文件自己搬 `.data`、清 `.bss`。

**另有三件"不许做"的事**：

- **正常运行不碰 IWDG**：IWDG 一旦由软件启动就无法关闭，boot 若在正常路径开它，跳转后 app 没在溢出时间内接手喂狗就是复位循环，表现像"新镜像坏了"。约定 IWDG 归 app（REQ-SAFE-001 R-SAFE-4）。**唯一例外**：boot 停在故障驻留环（两槽都坏、且无人接管串口）时，用 `bsl_wdt_start_fault()` 启动 6 s 的 IWDG 并且不喂，让看门狗复位来结束蜂鸣告警（v1.10）。
- 不改选项字节（WRP/RDP）：写错就把自己锁死，加固只由 `boot/scripts/protect.ps1` 经调试口做。
- 不清 RAM：跨复位的信息一律走 EEPROM 元数据，不靠"RAM 碰巧没掉电"。

## 3. 失败分支

| 失败点 | 判据 | 行为 | 可恢复性 |
| --- | --- | --- | --- |
| 某个槽镜像无效 | magic/hdr_ver/长度/MSP/Thumb/Reset 范围/CRC32/签名 任一不过 | 打 `slot X: invalid` + 具体原因（`fml_image_strerror`），换另一槽（**不消耗 btry**） | 自动 |
| 镜像低于防降级下限 | `img_ver < floor`（格式合法但版本过旧） | 打 `slot X: vN below floor vM, rejected`，按无效处理 | 装 ≥ floor 的版本，或恢复模式 `floor 0` |
| 新镜像起不来 | 连续三次启动后 `btry` 仍未被 app 清零 | `btry ≥ 3` → 回滚到另一槽 | 自动 |
| 元数据写失败 | EEPROM 无应答/回读不符 | 打 `warn: meta commit failed`，**仍然启动**（只是失去回滚能力） | 降级运行 |
| 两槽都不可用 | 两次校验都非 0（含被 floor 拒） | 进恢复模式：红常亮 + 蜂鸣 1 声/秒，同一条串口跑命令行（`info`/`floor`/`sig`/`slot`/`clear`/`bootup`/`upgrade`/`reboot`），`Y`/`B` 快捷仍有效 | 串口整包升级 / 命令行救回 |
| 升级中断/写失败 | 传输超时、Flash 写失败、整体校验失败（含验签） | 原槽镜像仍在就跳回原槽；两槽都坏才留在恢复模式 | 重传即可 |
| **SD 包不合法 / 低版本** | magic、hdr_ver、size 越界、`img_ver < floor`、目标被 WRP | 打原因后**不动 Flash**，回到正常启动 | 换卡上的包，或 `floor 0` |
| **SD 读卡失败** | `bsl_sd_init()` 非 0（无卡/总线错/数据 CRC 错） | `sdupdate` 直接返回错误码；KEY1 路径只打一行 `no sd card` 继续启动 | 检查卡与卡座 |
| 擦写中电压跌破 2.7 V | `PWR_CSR.PVDO == 1`（`bsl_flash` 返回 `-3`） | 立即放弃整段升级，打 `abort: VDD below PVD threshold`；不写元数据、不切槽 | 电压恢复后重传 |
| **boot 包暂存区无效** | `fml_bootota_stage_check()` 非 0 | 清 pending 记录、告警、**继续正常启动**（坏包不能把板子拖住） | 重新推包 |
| **boot 自更新时运行区被保护** | `bsl_flash_wrp_run_area() == 1` | 保留 pending 记录，打印"先 `protect.ps1 -Action disable`"，然后继续正常启动 | 解除保护后重启即搬运 |
| **boot 自更新搬运失败** | RAM 拷贝器返回 `0xE1`–`0xE4` | 打印失败码 + `run area may be damaged, SWD recovery required` | 需 SWD |
| **boot 自更新掉电** | 擦 S0 后、写满前断电 | 运行区半成品，板子不再启动 | **只能 SWD**（复位向量恒在 bank1 的 S0，`DB1M` 双 bank 只给跨 bank 读写并行，不提供 bank swap，已知代价） |
| runtime 崩溃 | runtime 的 `osl_panic_hook()` 写下 panic 记录并软复位 | 下次启动打印 `last panic`，`btry+1`；累计 3 次触发回滚 | 自动 |

设计取向：**"校验不过" 不算要停机的事故**，只要另一槽可用就继续跑；只有"两槽都不可用"才是真故障。

## 4. 灯与蜂鸣语义

| 阶段 | 蓝（PH12） | 绿（PH11） | 红（PH10） | 蜂鸣器（PI11） |
| --- | --- | --- | --- | --- |
| boot 运行态 | 1 Hz 闪 | 灭 | 灭 | 静音 |
| 串口 / SD 升级中 | 常亮 | 灭 | 灭 | 静音 |
| 即将跳转 | 灭 | 常亮 300 ms | 灭 | 静音 |
| 恢复模式（两槽皆坏） | 灭 | 灭 | **1 Hz 闪** | 有源蜂鸣器，与红闪同相：每周期只在灯亮开头响 100 ms（占空比 10%） |
| runtime 正常 | 灭 | 1 Hz 闪 | 灭 | 静音 |
| runtime 异常 | 灭 | **与红同亮灭（合成黄）** | **与绿同亮灭（合成黄）** | 与黄闪同相：每周期只在灯亮开头响 100 ms |

引脚与极性全部集中在各自的 `bsl/bsl_board.h`（`BSL_LED_*_PORT/PIN`、`BSL_LED_ACTIVE_HIGH`、`BSL_BUZZER_*`），
引脚取自参考工程 `project/dts/fire_board.dtsi`：一颗 RGB 灯 R=PH10 / G=PH11 / B=PH12，**共阳、低电平点亮**；
蜂鸣器 PI11，经 Q2 三极管，高电平响（有源器件，只需开关，无载波、无占空比）。

## 5. 时序常量

| 常量 | 值 | 位置 | 含义 |
| --- | --- | --- | --- |
| `IND_BLINK_HALF_MS` | 500 | `boot/apl/boot_ind.c` | 半周期 → 1 Hz |
| `FML_BOOT_BLINK_MS` | 1000 | 同上 | 运行态最小展示窗口 |
| `FML_OTA_TRIGGER_MS` | 400 | 同上 | `Y`/`B` 触发窗口 |
| `FML_GREEN_SHOW_MS` | 300 | 同上 | 跳转前绿灯提示 |
| `FML_BOOT_RUN_SIZE` / `FML_BOOT_STAGE_SIZE` | 0x10000 / 0x10000 | `boot/fml/fml_image.h` | boot 运行区（S0-S3）/ 暂存区（S4）各 64 KB |
| `FML_FLOOR_ADDR` / `_REC_SIZE` | 0xC0 / 12 | `boot/fml/fml_floor.h` | 防降级下限记录 |
| `FML_BOOTOTA_PEND_ADDR` / `_SIZE` | 0xD0 / 8 | `boot/fml/fml_bootota.h` | boot 待应用记录 |
| `FML_IMG_HDR_VER` / `FML_SIGN_REQUIRE` | 2 / 1 | `boot/fml/fml_image.h` | 包格式版本 + 强制验签 |
| `FML_TRY_MAX` | 3 | `boot/fml/fml_meta.h` | `btry` 回滚阈值 |
| `IND_FAULT_PERIOD_MS` / `IND_FAULT_ON_MS` | 1000 / 500 | `boot/apl/boot_ind.c` | boot 故障红灯节拍（1 Hz、亮 500 ms） |
| `APP_FAULT_PERIOD_MS` / `APP_FAULT_ON_MS` | 1000 / 500 | `runtime/apl/main/app_main.c` | runtime 故障黄灯节拍 |
| `BSL_BUZZER_PERIOD_MS` / `_ON_MS` | 1000 / 100 | `boot/bsl/bsl_board.h` | 故障态蜂鸣开/关时长；与灯同相，只在灯亮开头 100 ms 响 |
| `PKT_BYTE_MS` / `PKT_START_MS` / `PKT_RETRY_MAX` | 3000 / 60000 / 10 | `boot/fml/fml_ota.c` | YMODEM 单字节超时 / 起始等待 / 重发上限 |
| `BSL_PVD_PLS_2V7` | 5 → 2.7 V | `boot/bsl/bsl_pvd.h` | 擦写闸门阈值（`bsl_pvd_mv()` = 2200 + 100×PLS） |
| `CLI_LINE_MAX` | 48 | `boot/apl/boot_cli.c` | 恢复模式命令行行长上限 |
| `FML_SD_PKG_LBA` | 2048 | `boot/fml/fml_sdupdate.h` | 裸块回退时整包的起始块号（1 MB 偏移），可宏覆盖；文件模式不用它 |
| `SD_INIT_DIV` / `SD_RUN_DIV` | 118 / 2 | `boot/bsl/bsl_sd.h` | 认卡 400 kHz / 数据 12 MHz（SDIO 时钟 48 MHz） |
| `BSL_SD_AF` | 12 | `boot/bsl/bsl_board.h` | PC12/PD2/PC8 的复用编号 |
| `FML_PANIC_ADDR` / `_SIZE` | 0xE0 / 32 | `boot/fml/fml_panic.h` | panic 记录在 EEPROM 的位置 |
| `APP_PANIC_REBOOT` | 1 | `runtime/apl/main/app_panic.c` | 写记录后软复位（0 = 关中断死循环） |
| `APP_BLINK_HALF_MS` | 500 | `runtime/apl/main/app_main.c` | runtime 绿/红 1 Hz 共用 |

## 6. 升级入口

四条路径，全部最终落到"某个区域里出现一个校验通过的镜像"：

1. **串口 YMODEM（app 包）**（`boot/scripts/ota-send.ps1`）：上电 400 ms 内或恢复模式下收到 `Y` → 擦目标槽 → 收**整包**（头 + payload）原样写入 → `fml_image_check_vec()` 整体校验（含验签）→ 元数据切槽 → 软复位。
2. **串口 YMODEM（boot 包）**：触发字符 `B`（或恢复模式 `bootup`）→ 擦暂存区 S4 → 收整包 → 校验（Reset 必须在运行区）→ 置 pending → 复位 → 下次启动由 `fml_bootota_boot_guard()` 搬运。
3. **SD 卡离线包**（`boot/scripts/sdcard.ps1` 写卡 + `sdupdate a|b|boot` 或上电按住 KEY1）：卡根目录放 `RUNTIME.BIN`（FAT32，只读 8.3 名）或用 `seek=2048` 写裸块；boot 用 SDIO 1 位读，校验与串口路径**完全同一套**（CRC32 + 验签 + floor + Reset 范围）。
4. **调试口预置**（`pack.ps1 -Slot a|b` + `flash.ps1 -Mode a|b`）：把"头 + payload"整包写到槽起始，用于产线与调试。boot 自身仍靠 SWD（`flash.ps1 -Mode boot`）。
5. **恢复模式救砖**：两槽都坏时无需拆机，一根 USB 转串口就能重刷；恢复模式里有命令行（`info` 看两槽校验/`btry`/floor、`floor n` 提下限、`sig` 看验签、`slot a|b` 手动指定、`clear` 清元数据、`sd` 看卡、`sdupdate` 写卡包、`upgrade`/`bootup` 进接收），不必依赖"上电 400 ms 窗口"。

镜像**必须在目标槽基址链接**：A 用 `runtime.bin`（`0x08020080`）、B 用 `runtime-b.bin`（`0x08080080`），不能互换。
**升级包必须是整包**（头 + payload），裸 bin 与 hdr v1 包都会被拒——签名只能由打包端算。
**SD 卡只读 FAT32 根目录**：`RUNTIME.BIN` / `BOOT.BIN` 拷进根目录即可（8.3 名、大小写不敏感）；FAT16 / exFAT / 长文件名 / 子目录都不认，这类卡要走 `seek=2048` 裸块写法。

## 7. 回滚与"两槽全坏"

- 回滚判据是 `btry`：boot 跳转前 +1，runtime 起来后清零。三次没清 = 这个槽跑不起来。
- 回滚只切槽，**不做 A↔B 字节搬运**：双基址下搬运等于重链接，不可行（参考工程已论证）。
- 两槽都坏时进恢复模式，不设超时、不自动复位，等操作员推包。
- 元数据本身有两份副本 + CRC16，写的时候只覆盖旧副本：写一半掉电最多丢一次 `btry+1`，不会两份全坏。
