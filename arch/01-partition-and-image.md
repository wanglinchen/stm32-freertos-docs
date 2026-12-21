# 01 · 分区与镜像格式

STM32F429IGT6：**1 MB Flash**（`0x08000000`–`0x080FFFFF`，12 个扇区）+ **128 KB SRAM**（`0x20000000`–`0x2001FFFF`，SRAM1 112 KB + SRAM2 16 KB）。
CCM 64 KB 不用：它挂在 D 总线上，DMA 访问不到，当前没有需要它的场景。

> **这是当前实现（v1.12）**：跳板 16 KB + boot 副本 A 48 KB + boot 副本 B 64 KB，两份副本都原地执行，
> boot 自身升级也做到掉电自恢复。设计推导见 `boot/docs/design/boot-recovery.md`；
> **板上固件可能仍是 v1.11**（旧布局），迁移命令 `boot/scripts/flash.ps1 -Mode migrate`。

## 1. Flash 分区

| 区域 | 起始 | 结束 | 大小 | 扇区 | 写法 |
| --- | --- | --- | --- | --- | --- |
| 跳板 | `0x08000000` | `0x08003FFF` | 16 KB | 0（16 KB） | `boot/jumper` 的镜像；**永远不擦**，量产用 `protect.ps1 -Action jumper` 锁死 |
| boot 副本 A | `0x08004000` | `0x0800FFFF` | 48 KB | 1–3（3×16 KB） | 前 128 B 是镜像头，payload 从 `0x08004080` 起 |
| boot 副本 B | `0x08010000` | `0x0801FFFF` | 64 KB | 4（64 KB） | 前 128 B 是镜像头，payload 从 `0x08010080` 起 |
| Slot A | `0x08020000` | `0x0807FFFF` | 384 KB | 5–7（3×128 KB） | 前 128 B 是镜像头，payload 从 `0x08020080` 起 |
| Slot B | `0x08080000` | `0x080FFFFF` | 512 KB | 8–11（4×128 KB） | 前 128 B 是镜像头，payload 从 `0x08080080` 起 |

**为什么需要跳板**：擦 S1 时 CPU 正在从 S1 取指，所以"擦掉自己"这一步必须由**不在被擦区间里**的代码来做。
跳板就是这 16 KB：复位后读 EEPROM 的 boot 槽记录，选一份可跑的副本跳过去，全程不写 Flash（除了 `btry` +1）。
副本 A/B **原地执行、互不搬运**——一次升级只擦另一份，写到一半掉电，正在跑的这份字节都没动。

**为什么是 48 + 64 而不是 32 + 80**：S0–S3 是四个 16 KB 扇区、S4 是单个 64 KB 扇区，
128 KB 总量只能切出"16 / 48 / 64"这一种组合。S3 紧邻 A 槽，副本 A 只能占 3 个 16 KB 扇区。

两个槽非对称是历史上"S4 让给 boot 区"造成的（A 只剩 3 个 128 KB 扇区，B 有 4 个），本版沿用。
**app 升级不需要额外暂存区**：接收时直接写非生效槽，写坏也不影响正在跑的镜像。
五段首尾相接（jumper+16K==bootA、bootA+48K==bootB、bootB+64K==A、A+a_sz==B），
由 `boot/tools/check_parity.py` 断言。
两槽之间**没有 padding**，唯一的"错位"是各槽 / 各副本开头那 128 B 头。**扇区边界是擦除的物理单位**。

单一真相：`boot/fml/fml_image.h` 的 `FML_JUMPER_*` / `FML_BOOT_A_*` / `FML_BOOT_B_*` / `FML_SLOT_*`
与 `fml_boot_copy_get()`（副本表）、`fml_slot_t` 槽表（含扇区区间）；链接脚本的 `ORIGIN(FLASH)` 必须与之对齐，
`check_parity.py` 会把两侧都解析出来比对：

| 链接脚本 | ORIGIN | LENGTH |
| --- | --- | --- |
| `boot/hal/stm32f429.ld`（`-Slot s0`，跳板） | `0x08000000` | `16K` |
| `boot/hal/stm32f429.ld`（副本 A） | `0x08004080` | `48K - 128` |
| `boot/hal/stm32f429.ld`（副本 B） | `0x08010080` | `64K - 128` |
| `runtime/hal/chip/linker/stm32f429igx_flash.ld`（`make SLOT=a`） | `0x08020080` | `0x5FF80`（384 KB − 128 B） |
| `runtime/hal/chip/linker/stm32f429igx_flash.ld`（`make SLOT=b`） | `0x08080080` | `0x7FF80`（512 KB − 128 B） |

runtime 只有这一份链接脚本：ROM 基址/长度不用 `ORIGIN()` 写死，由 Makefile 按槽位以
`--defsym=__slot_origin/__slot_len` 传入（ld 里 `DEFINED()` 兜底 `a` 槽），改分区只改一处。

**两份 boot 镜像的内容不同**：向量表、字面池、函数指针全是绝对地址，
链接基址差 `0xC000` 就不可能共用一份 bin。`build.ps1` 默认把源码按两个基址各链一遍，
产出 `boot-a.bin` / `boot-b.bin`（当前各 29156 B，与 v1.11 的 28920 B 相比只多 236 B）。

boot 的 ld 里 `.ramfunc`（`>RAM AT> FLASH`）段仍保留，但 **v1.12 起没有函数住在这里**——
搬运器不存在了，空段不影响链接与产物。**不要用 `section(".data")`** 代替它：实测会触发
`dwarf line number information for .data ignored` + `.LVU* undefined symbol` 编译失败。

runtime 的 `ld` 用 `--defsym=__slot_origin/__slot_len` 传参，未传时退回 A 槽；代码里不再写死
`BSL_VTOR_BASE`，而是取链接脚本的 `__rom_start`，所以同一份源码换槽构建不改代码。

## 2. RAM 分配

两个镜像都用 SRAM1+SRAM2 的 128 KB，向量表里 `_estack` 都指向 `0x20020000`（满递减，各自从顶部往下长）。
`_Min_Heap_Size = 0x200`、`_Min_Stack_Size = 0x800` 在两份 `ld` 里都留了这块"最低水位"，防止 `.bss` 一路长到栈顶。

runtime 侧多一笔固定开销：`heap_4` 的池是 `.bss` 里的 `ucHeap[32 KB]`（实测 `0x2000002c` 起 `0x8000` 字节），
任务栈、队列、TCB 全从这里分配；用完触发 `vApplicationMallocFailedHook` → panic，不会静默返回 `NULL`。

| 区段 | runtime 实测（链接验证） |
| --- | --- |
| `.text` | 12 068 B |
| `.data` | 12 B |
| `.bss` | 35 748 B（含 32 KB `ucHeap`） |
| 剩余 RAM | ≈ 92 KB 留给运行期栈峰值与后续任务 |

## 3. 镜像格式

一个镜像 = **128 B 小端头 + payload**，payload 的第一个字就是向量表的 MSP 初值。

| 偏移 | 字段 | 类型 | 说明 |
| --- | --- | --- | --- |
| `0x00` | magic | u32 | `0x544F4F42`（ASCII `BOOT`） |
| `0x04` | hdr_ver | u16 | **当前 2**；v1 包一律拒绝（改结构必须 +1） |
| `0x06` | img_ver | u16 | 镜像版本，**同时是防降级的比较对象** |
| `0x08` | size | u32 | payload 字节数（不含头） |
| `0x0C` | crc32 | u32 | payload 的 CRC32，zlib 多项式 `0xEDB88320` |
| `0x10` | entry_off | u32 | 入口相对 payload 起点的偏移，正常 0 |
| `0x14` | build_id | u32 | 构建序号/时间戳，仅追溯 |
| `0x18` | sig_alg | u32 | 0 = 未签名，1 = HMAC-SHA256 |
| `0x1C` | sig_len | u32 | 签名长度（HMAC-SHA256 固定 32） |
| `0x20` | sig | 32 B | 签名值 |
| `0x40` | reserved | 64 B | 置 0 |

**签名覆盖范围**：`sig[32]` 清零后的 128 B 头 + payload。`img_ver`/`crc32`/`build_id`/`size`
都在签名里，改任何字段都会验签失败——否则改版本号就能绕过防降级、改 CRC 就能让坏包通过。
密钥唯一来源 `boot/fml/fml_sign_key.h` 的 `k_fml_sign_key[32]`，打包脚本 `mkupdate.py`
直接解析该头文件的字节，避免两端密钥错配。`FML_SIGN_REQUIRE=1` 时未签名镜像直接拒绝。

为什么是 128 B 而不是 32 B：`SCB->VTOR` 要求向量表地址低 7 位为 0，把 128 对齐的整数倍让给头，
payload 就天生对齐，boot 搬完直接 `SCB_VTOR = payload` 即可，不需要搬移或重排向量表。

CRC 实现两侧必须一致：`boot/tools/mkupdate.py` 用 Python `zlib.crc32`，boot 内部是查表实现，注释里写明两者结果相同。
**改任何一侧都要双侧对拍**，否则表现为"升级包永远校验失败"。

同一个整包走三条投递路径，落到 Flash 里都是同一种字节序列（`pack.ps1` 打一次，三处通用）：

| 投递 | 落点 | 谁负责写 |
| --- | --- | --- |
| 串口 YMODEM | 目标槽 / 非活动副本起始（整包，含 128 B 头） | boot 的 `fml_ota.c`（收一块写一块）；**仅调试/救急** |
| SD 卡 | 卡根目录 `RUNTIME.BIN`/`BOOT.BIN`（FAT32）或 LBA 1024 起 → 目标槽 / 非活动副本 | 文件模式直接拷包；裸块模式用 `boot/scripts/sdcard.ps1` 写卡；`fml_sdupdate.c` 统一落盘 |
| USB CDC | 目标槽 / 非活动副本 | `fml_bootota.c` / `fml_ota.c` 复用同一套 YMODEM 与校验 |
| 调试口 | 目标槽 / 副本整包起始 | `flash.ps1`（OpenOCD `program`） |

产品交付只走 **USB + SD**；串口升级保留为调试通道（数据口 USART3，日志口 USART1）。

SD 路径只在 v1.7 起做"只读 FAT32 根目录 8.3 名"（`fml/fml_fat32.c`，不写、不认 LFN/exFAT/子目录），
找不到文件就回落裸块：包在卡上的位置由 `FML_SD_PKG_LBA`（**1024**，即 512 KB 偏移）定，与卡格式无关。
boot 包在卡上只有一个名字 `BOOT.BIN`：`fml_sd_update_boot()` 先读包头，按 Reset 落在哪个副本决定写哪一份；
若正好是当前运行的副本，返回 `package targets the running copy`（`FML_SD_ERR_ACTIVE`）。

## 4. 向量表完整性检查

boot 在跳转前对目标镜像做七项检查（`fml_image_check()` / `fml_image_check_vec()`），任何一项不过都不会跳：

| 检查 | 判据 | 失败含义 |
| --- | --- | --- |
| magic / hdr_ver | `0x544F4F42`、hdr_ver == 2 | 不是合法镜像 / 旧包 |
| size 边界 | `0 < size ≤ 区域容量 − 128` | 越界写入 |
| MSP 合法 | 落在 `0x20000000..0x20020000` | 镜像不是给这颗芯片编的 / 头损坏 |
| Reset Thumb 位 | 向量表第 2 个字 bit0 = 1 | 跳过去立刻 HardFault |
| Reset 落点 | 显式范围：app 为本槽 payload 区间；boot 包为**目标副本自己的** payload 区间 | 跳飞 / 损坏的头让 app 跳回 boot（无限自重启）；boot 包串槽（两份镜像地址不同，串了必挂） |
| CRC32 | payload 整段一致 | 传输/存储误码 |
| 签名 | `sig_alg=1` 且 HMAC 校验通过 | 未签名（-8）/ 被篡改（-9） |

`fml_image_strerror()` 把上表的失败码翻成人话，日志与恢复模式 `info`/`sig` 共用同一套文案。

**防降级是第八项检查，但它在 boot_main 里做**：`img_ver < floor` 的镜像"格式完全合法"，
只是"不允许运行"，所以不进 `fml_image_check`，而在两槽校验通过之后再置为无效。

## 5. VTOR 的两处写入

| 时刻 | 谁写 | 值 |
| --- | --- | --- |
| 跳转前 | `boot/fml/fml_jump.c` | `SCB_VTOR = payload`（A 槽 `0x08020080`，B 槽 `0x08080080`） |
| runtime 启动 | `hal/chip/startup/src/system_stm32f4xx.c` 的 `SystemInit` | `SCB->VTOR = __rom_start`，`__rom_start` 由 `runtime/hal/chip/linker/stm32f429igx_flash.ld` 定义为 `ORIGIN(FLASH)`（即 `--defsym` 传入的 `__slot_origin`） |

第二处是必需的：runtime 如果单独烧写（不经 boot 跳转）或被调试器直接复位到 app 区，复位值 `VTOR = 0x08000000`
会把中断导到 boot 的向量表；`SystemInit` 这一行让它自己纠正自己。
`runtime/bsl/bsl_board.c` 的 `bsl_board_set_vtor()` 也改成取 `&__rom_start` 并在启动时校验一次，
所以换槽构建不需要改任何源码。

## 6. 产物地址映射

| 产物 | 生成者 | 烧到哪 |
| --- | --- | --- |
| `jumper/build/jumper.bin` | `boot/jumper/build.ps1 -Real` | `0x08000000`（S0，跳板，首 8 字节是向量表） |
| `jumper/build/jumper-ram.bin` | `boot/jumper/build.ps1`（不带 `-Real`） | **不烧 Flash**：`proto.ps1` 灌进 SRAM 调试用 |
| `boot/build/boot-a.bin` / `boot-b.bin` | `boot/scripts/build.ps1`（`-Slot a\|b\|both`） | 不直接烧：它们是两份副本的 payload |
| `boot/build/boot_update_a.bin` / `_b.bin` | `boot/scripts/pack.ps1 -Target boot -Slot a\|b` | `0x08004000` / `0x08010000`（整包，含头），或走 `ota-send.ps1 -Target boot -Slot a\|b` |
| `runtime.bin` | `runtime/scripts/build.ps1`（`-Slot a`，链接在 `0x08020080`） | 作为 payload 打进 A 槽包 |
| `runtime-b.bin` | `runtime/scripts/build.ps1 -Slot b`（链接在 `0x08080080`） | 作为 payload 打进 B 槽包 |
| `update.bin` / `update-b.bin` | `boot/scripts/pack.ps1 -Slot a\|b` | `0x08020000` / `0x08080000`（烧进槽），或走 `ota-send.ps1` 串口推送 |

`pack.ps1 -Target boot -Slot a\|b` 会校验包内 Reset 落在**该副本自己的** payload 区间，
防止把 app 包当 boot 包打、或把副本 A 的包打进副本 B（两者都是"Reset 落在 Flash 内"，只有区间能区分）。

`flash.ps1 -Mode boot` 已废弃并会直接报错：`boot.bin` 现在链接在 `0x08004080`，
烧到 `0x08000000` 会整体错位 128 B。要烧副本用 `-Mode boota|bootb`（整包），
要换布局用 `-Mode migrate`（顺序 **副本 B → 跳板 → 副本 A**，**不 mass_erase、不动 app 槽**）。
这个顺序是为了让迁移本身掉电安全：S4 在旧布局里空闲，先写它无害；写跳板时 S4 里已有整份 B，
跳板必然选它；最后写 A，半途掉电还能退回 B。所以这一步要求 A、B 两份 boot 包都在。

**不要把 `runtime.bin` 直接烧到 `0x08020000`**：那里缺 128 B 头，boot 校验判为无效，且 payload 未 128 对齐。
也**不要把 A 槽镜像烧进 B 槽**（同理不要把副本 A 的包写进副本 B）：基址不同，绝对地址全错，跳过去立刻 HardFault。

手工验证的两条路：`pack.ps1 → flash.ps1 -Mode a|b`（调试口预置），或 `ota-send.ps1`（串口 YMODEM，走恢复/升级模式）。
