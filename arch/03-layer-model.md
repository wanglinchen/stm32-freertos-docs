# 03 · 分层模型

两个镜像的层数不一样：boot 要小、要早、不能依赖 HAL，所以只有三层（`apl → fml → bsl`）；
runtime 是三层业务竖梯（`apl → fml → bsl`）**加两个公共底座**（`osl`、`hal`）——底座不在竖梯上，任何一层都能直接调。
但**切分原则完全相同**，每层只回答自己那一个问题。

## 1. 分层原则

| 层 | 只回答 | 典型问题 | 不该出现的东西 |
| --- | --- | --- | --- |
| `apl` | 这个镜像要干什么 | 什么顺序调用、什么时候跳转、进入哪个状态 | 寄存器地址、引脚号 |
| `fml` | 这类功能怎么实现 | 镜像怎么校验、怎么搬、怎么跳 | 具体引脚、业务决策 |
| `bsl` | 这块板子怎么接的 | PH10 是红灯还是蓝灯、共阳低电平还是高电平点亮 | 芯片寄存器位定义、业务逻辑 |
| `osl` | 任务怎么调度、出错怎么办 | 优先级、延时、临界区、panic 出口 | 板级引脚、镜像格式 |
| `hal` | 这颗芯片这个外设怎么操作 | 寄存器映射、ST 官方封装调用顺序、启动文件 | 引脚分配、"灯亮代表什么" |

一句话边界：`hal` 知道"有个 GPIOB 的第 0 位"，`bsl` 知道"它接了蓝灯且高电平亮"，`fml` 知道"什么时候该亮"，
`apl` 决定"现在是不是该亮"。

注意区分**职责**与**位置**：`osl` 和 `hal` 有明确职责，但**不在 `apl → fml → bsl` 的竖梯上**——
它们是公共底座，任何一层都能直接调用（见第 4 节）。

## 2. boot 镜像：三层

```
boot/
├── apl/
│   ├── boot_main.c            主流程：初始化 → 报现场 → boot 自更新闸门 → 等 Y/B → 读元数据+floor → 选槽/回滚 → 跳转
│   ├── boot_ind.c/h           灯语：蓝 1 Hz / 蓝常亮 / 绿闪 / 红常亮（颜色与节奏只在此定义）
│   ├── boot_log.c/h           启动日志格式：槽摘要 / panic 现场 / 升级进度
│   ├── boot_update.c/h        四条升级通道驻留段（串口 / USB / SD / boot 自更新）+ 失败回退 + 自动选槽
│   ├── boot_recovery.c/h      恢复模式：CLI 动作派发、故障蜂鸣、IWDG 收尾
│   ├── boot_version.h         版本号唯一出处
│   └── boot_cli.c/h           恢复模式命令行（help/info/slot/clear/floor/sig/bootup/bootinfo/bootclear/panic/pclear/upgrade/reboot）
├── bsl/                       板级：寄存器直写，不依赖 ST HAL
│   ├── bsl_board.c/h          HSI 16 MHz、APB 不分频、GPIO/USART 时钟、SysTick 1 ms；PLL48（只给 SDIO）、KEY1 读取
│   ├── bsl_led.c/h            蓝/绿/红三灯
│   ├── bsl_buzzer.c/h         PI11 + Q2 三极管（有源蜂鸣器）；故障态与灯同相，只在灯亮开头 100 ms 响（10% 占空比）
│   ├── bsl_time.c/h           SysTick 延时与毫秒时基
│   ├── bsl_uart.c/h           USART1 PA9/PA10 或 USART3 PC10/PC11（`BSL_LOG_UART` 切换），115200 8N1
│   ├── bsl_flash.c/h          扇区擦除/字编程/回读，擦写前后查 PVD（-3 = 电压不足）；WRP 状态查询（S0-S3 / S0-S3 / S4）
│   ├── bsl_pvd.c/h            PVD 欠压闸门：2.7 V 阈值、电压查询、mv 换算
│   ├── bsl_eeprom.c/h         AT24C02 位操作 I2C（SCL/PB6、SDA/PB7），元数据 / floor / pending / panic 的载体
│   ├── bsl_sd.c/h             SDIO 1 位卡驱动：CMD0/8/55/41/2/3/9/7(+16) 认卡、CMD17 单块读；错误码与"有没有卡"分开报
│   ├── bsl_reset.c/h          复位源识别（RCC_CSR）+ 软复位（AIRCR）
│   └── stm32f4_regs.h         自写最小寄存器头（只含用到的外设）
├── fml/                       功能：镜像语义
│   ├── fml_image.c/h          boot/A/B 区域表、128 B 头（hdr v2）、八项校验（含验签）、流式 CRC32、失败原因翻译
│   ├── fml_meta.c/h           元数据双副本（magic/seq/slot/btry + CRC16），含 clear
│   ├── fml_ymodem.c/h         YMODEM 传输层 + 块层：链路选择（串口/USB）、带超时读写、flush、CRC16、块收发与抗错位
│   ├── fml_ota.c/h            YMODEM 会话层：块 0 解析 → 擦目标 → 逐块写 → EOT → 整体校验（槽或暂存区）
│   ├── fml_sdupdate.c/h       SD 卡通道：文件（FAT32 8.3 名）或 LBA 2048 裸块 → 槽 / 暂存区；先擦后写，校验复用 `fml_image_check_vec`
│   ├── fml_floor.c/h          防降级下限（EEPROM 0xC0，12 B）
│   ├── fml_bootota.c/h        boot 自更新：pending 记录（0xD0）、暂存区校验、启动闸门、RAM 拷贝器
│   ├── fml_sha256.c/h         SHA-256 + HMAC（流式，无外部依赖）
│   ├── fml_sign.c/h           验签/签名（HMAC-SHA256，覆盖头 + payload）
│   ├── fml_sign_key.h         密钥唯一来源 `k_fml_sign_key[32]`（打包脚本也读它）
│   ├── fml_panic.c/h          EEPROM 0xE0 的 32 B 崩溃记录（kind/pc/lr/cfsr/hfsr + CRC16）
│   └── fml_jump.c/h           关中断/停 SysTick/清 NVIC/设 VTOR/msr msp+bx
├── hal/                       链接脚本 stm32f429.ld（副本 A/B 与 S0 共用，地址由 --defsym 传）+ 启动文件
└── project/                   boot_defconfig（功能宏配置，build.ps1 读它转 -D）
```

boot 刻意不用 ST HAL、不配 PLL：它必须在任何东西出问题时都能跑起来，依赖越少越好。
代价是所有外设操作都是裸寄存器，`stm32f4_regs.h` 只写当前用到的位。

**新增的四个 fml 模块都属"功能语义"，不是板级知识**：floor 的语义（低于下限不许跑）、
签名的覆盖范围、boot 自更新的状态机，换一块板子也一样成立；唯一与板子相关的是它们存在 EEPROM 的哪个地址，
那部分常量集中在各自头文件顶部，由 `tools/check_parity.py` 与 runtime 侧对齐。

## 3. runtime 镜像：竖梯三层 + 两个底座

```
runtime/
├── apl/main/                   入口与业务状态机
│   ├── app_main.c              入口：板级/LED/串口初始化 → 注册故障接口 → osl_init → 清 btry → 建任务
│   ├── app_fault.c/h           故障注入/灯语故障分支
│   └── app_panic.c/h           osl_panic_hook 的强实现：写 EEPROM 现场 → 软复位
├── fml/                       预留：镜像自校验、与 boot 的协议（comm/lib 空目录占位）
├── bsl/                       板级：board 初始化、三灯（红待加）、EEPROM 通路
│   ├── bsl_i2c.c/h            AT24C02 位操作 I2C（忙等计时，不依赖 tick，panic 安全）
│   ├── bsl_ota.c/h            元数据读写 + bsl_ota_mark_boot_ok()（启动成功清 btry）
│   └── bsl_panic.c/h          panic 记录写入/读取/清除（0xE0，两步提交防半条记录）
├── osl/                     ▼ 公共底座：OS 能力，任何层可调
│   ├── core/                  osl_kernel.h/.c、osl_log.h（任务/延时/临界区/时基）
│   ├── panic/                 osl_panic.h/.c（断言、四个 Fault、未接线中断、内核钩子、osl_panic_hook 弱定义）
│   └── vendor/freertos/       内核 V11.1.0 原样源码（只改 FreeRTOSConfig.h）
├── hal/                     ▼ 公共底座：芯片能力（osl 也只借其 hal_log.h）
│   ├── arch/inc               core_cm4.h、cmsis_gcc.h…
│   ├── chip/                  寄存器头 + 启动文件 + system_stm32f4xx.c
│   └── periph/                ST HAL 驱动（按外设开关）+ hal_log 单一日志阈值
└── project/                   链接脚本、启动文件副本、手工 Makefile
```

`osl` 不知道 panic 记录存在：`osl_panic.c` 只提供**弱定义**的 `osl_panic_hook()` 空实现，
由 `apl/main/app_panic.c` 覆盖成"写 EEPROM + 软复位"。这是"底座不反向依赖业务"的落地方式——
钩子由下层声明、上层实现，链接期决定行为。

## 4. 依赖方向

```
   apl ──┬──────────────┐
    │    │              │
   fml ──┼──────────┐   │
    │    │          │   │
   bsl ──┼──────┐   │   │
         ▼      ▼   ▼   ▼
 ┌─────────────────────────────────────┐
 │ 公共底座（不占栈里一格，谁都能调）  │
 │   osl：OS 能力   hal：芯片能力      │
 └─────────────────────────────────────┘
```

规则：

1. **竖线只向下**：`apl → fml → bsl` 依次依赖，下层永不知道上层存在。
2. **`osl` / `hal` 是底座，不是某两格之间的一层**：`apl`、`fml`、`bsl` 任何一层都可以直接调
   `osl_delay_ms`、`osl_task_create`、`osl_enter_critical`、`osl_panic`、`hal_log_*`。
   理由很直接——延时、任务、临界区、日志、panic 是"任何代码都会用到的普适能力"，
   把它们钉在 `bsl` 下面，只会逼出 `bsl_delay_ms()`、`bsl_log()` 这类纯转发，白多一层。
3. **底座之间只有一条细边**：`osl` 从 `hal` 只借 `hal_log.h` 的等级枚举与阈值（外加 CMSIS 内核头），不碰任何外设；
   `hal` 完全不知道 `osl` 存在。日志阈值全工程只存一份，`apl`/`fml`/`bsl`/`osl` 的门面都查它。
4. **`osl` 不反向依赖业务**：`osl` 里出现 `bsl_*` / `fml_*` / `app_*` 就是缺陷——它必须能脱离业务单独编译，
   当前 `osl` 的编译/链接验证正是这么做的。
5. **习惯上 `apl` 不直接走 `hal`**：需要外设时经 `bsl`（引脚与极性是板级知识），但走 `osl` 完全正常。

**boot 镜像没有 `osl`**：它不跑内核，同类能力由 `bsl_time.c`（毫秒时基、延时）和 `bsl_uart.c`（日志口）承担。
所以"任何层都能调 osl"这句话只在 runtime 侧成立；boot 侧对应的是 bsl 自己的时基与串口，不上内核。

## 5. 命名前缀

每个公开符号带**一次**层前缀，然后直接是对象与动作，不再嵌套层名：

| 层 | 前缀 | 正例 | 反例 |
| --- | --- | --- | --- |
| apl | `app_` / `boot_` | `app_start()` | `app_apl_start()` |
| fml | `fml_` | `fml_image_check()` | `fml_boot_image_check()` |
| bsl | `bsl_` | `bsl_led_set()` | `bsl_board_led_set()` |
| osl | `osl_` | `osl_task_create()` | `osl_core_task_create()` |
| hal | `hal_` | `hal_log_write()` | `hal_periph_log_write()` |

内部实现一律 `static`；跨层的内部结构体用不透明句柄（例如 `osl_task_t`），不让上层碰内核类型。
`osl_` 前缀不随调用者变化：`apl` 调延时也叫 `osl_delay_ms()`，不包成 `app_delay_ms()`。

## 6. 错误与日志

| 通道 | 用途 | 实现 |
| --- | --- | --- |
| `hal_log` | 运行期诊断，分级门面 | 阈值只有一份（`hal/periph/inc/hal_log.h`），写口由 `bsl` 注册；未注册时静默 |
| 返回值 | 可恢复错误 | `fml_*` 返回 0/负值；`osl_*` 返回 `osl_status_t` 六种码 |
| `osl_panic` | 不可恢复错误 | 打印一行 → 调 `osl_panic_hook()`（弱定义，默认空）→ 关中断死循环；栈溢出、堆耗尽、断言、四个 Fault 全汇到这里。runtime 侧由 `app_panic.c` 覆盖钩子：写 EEPROM 现场后软复位，靠 boot 的 `btry` 计数完成回滚 |
| 灯/蜂鸣 | 无串口时的现场判据 | 见 `02-boot-sequence.md` 第 4 节 |

设计取向：**能返回就不 panic**。panic 只用于"继续跑会给出更坏结果"的场合（内核状态已坏、内存耗尽、栈溢出）。
boot 的 `recovery_hold()` 是同一思路的另一形态——它不重启、不尝试恢复，停在那里让灯和串口命令行说话。

## 7. 新代码放哪

| 你要加的东西 | 放这层 | 理由 |
| --- | --- | --- |
| 一个新外设的寄存器位定义 | `hal/chip/register` 或 ST HAL | 芯片事实 |
| 板子上新接的传感器/引脚 | `bsl` | 板级事实 |
| 升级包新字段、新校验方式 | `fml` | 功能语义 |
| 新的调度策略、任务/队列封装 | `osl`（任何层都可调） | OS 普适能力，属公共底座 |
| 业务流程、状态机 | `apl` | 业务决策 |

判断口诀：**换一块原理图不同的板子，只有 `bsl` 要改；换一颗同系列芯片，只有 `hal` 要改。**
如果你发现某次改动同时动了 `bsl` 和 `apl`，通常说明边界已经漏了。
