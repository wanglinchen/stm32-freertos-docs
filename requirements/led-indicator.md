# 指示灯（LED）行为需求

| 项 | 内容 |
| --- | --- |
| 文档编号 | REQ-LED-001 |
| 版本 | v1.3 |
| 日期 | 2026-12-16 |
| 适用对象 | `boot`（bootloader）、`runtime`（应用镜像） |
| 状态 | 待评审（v1.3 的红灯灯语**仅入需求，代码尚未实现**） |
| 相关实现 | `boot/apl/boot_main.c`、`boot/bsl/bsl_led.c`、`runtime/apl/app_main.c`、`boot/bsl/bsl_board.h` |

## 1. 背景与目标

板上有一组指示灯（蓝、绿、红），是现场唯一不依赖串口的可见状态通道。本需求规定 bootloader 与 runtime 在各运行阶段的亮灯行为，使维护人员仅凭肉眼即可判断：

1. bootloader 是否正常运行；
2. 是否即将开始加载 runtime（有升级包待安装）；
3. 加载是否成功完成、runtime 是否接管；
4. 加载失败时能立即发现；
5. boot 阶段与 runtime 阶段各自出现异常时，能立刻与“正常运行”区分开。

串口日志（USART1，115200）是辅助手段，不作为本需求的验收依据。

> v1.2 变更：boot 常态由“蓝灯常亮”改为“**蓝灯 1 Hz 闪烁**”；加载前新增“**蓝灯常亮 3 s**”提示窗口；runtime 由“绿灯常亮 2 s 后 2 Hz 闪”改为“**绿灯 1 Hz 闪烁**”。详见第 10 节。
>
> v1.3 变更：引入**红灯**专用于异常——boot 阶段异常为**红灯常亮**（取代原“蓝灯 5 Hz 闪烁”），runtime 阶段异常为**红灯 1 Hz 闪烁**。详见第 10 节。

## 2. 术语

| 术语 | 含义 |
| --- | --- |
| boot | 位于 Flash `0x08000000`（64 KB）的 bootloader |
| runtime | 位于 app 区 `0x08010000 + 0x80` 的应用镜像 |
| 加载（升级） | boot 校验 staging 区升级包后，擦除 app 区并搬运 payload 的过程 |
| 跳转 | boot 放弃控制权、把 MSP 与 PC 交给 runtime 的过程 |
| 常亮 / 灭 | 稳定输出，不做周期性变化 |
| N Hz 闪烁 | 每 1/N 秒翻转一次状态，即亮暗周期为 1/N 秒 |
| 异常（boot 视角） | 升级包无效、擦写失败、app 回读校验失败、app 镜像无效等导致无法跳转的故障 |
| 异常（runtime 视角） | runtime 业务自判的故障（具体判据见 Q5），表现为红灯闪而非绿灯闪 |

## 3. 硬件前提

| 编号 | 要求 |
| --- | --- |
| R-HW-1 | 系统具备蓝、绿、红三颗可控 LED，各由一个 GPIO 推挽输出驱动 |
| R-HW-2 | 引脚编号与有效电平必须集中在一处配置（当前为 `bsl/bsl_board.h` 的 `BSL_LED_BLUE_PORT/PIN`、`BSL_LED_GREEN_PORT/PIN`、`BSL_LED_RED_PORT/PIN`、`BSL_LED_ACTIVE_HIGH`），改动不得涉及业务代码 |
| R-HW-3 | 上电复位后、软件初始化前，三灯均不得出现长亮（避免误判为“正在运行”或“已异常”） |
| R-HW-4 | 红灯**只用于异常**：任何正常流程（boot 运行、加载提示、加载中、跳转前、runtime 运行）都不得点亮红灯 |

> 当前配置为占位值：蓝 = PB0、绿 = PB1、红 = PB2（v1.3 新增，代码尚未加入）、高电平点亮。实际引脚与极性待按原理图确认（见第 8 节）。

## 4. 功能需求

### 4.1 bootloader 阶段

| 编号 | 需求 | 优先级 |
| --- | --- | --- |
| R-LED-01 | bootloader 正常运行时，**蓝灯以 1 Hz 闪烁**（绿灯灭） | 必须 |
| R-LED-11 | 检测到 staging 区有效升级包后，**蓝灯转为常亮并保持 3 s**，作为“即将擦写 Flash”的前置提示；该 3 s 内不进行任何擦写 | 必须 |
| R-LED-12 | 3 s 提示结束后开始擦除 app 区并搬运 payload，**擦写搬运全程蓝灯保持常亮、不闪烁**，绿灯保持灭 | 必须 |
| R-LED-03 | 加载**成功完成**时，**绿灯常亮**，蓝灯灭 | 必须 |
| R-LED-04 | 绿灯常亮后延时（当前 300 ms）即跳转 runtime，跳转前不得熄灭绿灯 | 必须 |
| R-LED-05 | boot 运行期出现**异常**（staging 升级包无效、擦除/写入失败、app 回读校验失败、app 镜像无效）时，**红灯常亮**、蓝灯灭、绿灯灭，并驻留（不跳转）；红灯常亮即 R-LED-05 要求的“与正常运行可区分”的提示方式 | 必须 |
| R-LED-06 | 闪烁节奏由软件时基产生，不依赖外部中断或串口输入；串口无输出时灯行为不变 | 必须 |
| R-LED-02 | ~~加载时蓝灯 1 Hz 闪烁~~（v1.1 取消，v1.2 明确由 R-LED-12 取代） | 作废 |

补充约定：

- R-LED-01 的 1 Hz 闪烁需要一个最小展示窗口（`FML_BOOT_BLINK_MS`，当前 1000 ms，即至少一个完整亮灭周期）；窗口结束后 boot 才继续判断升级包与跳转。把该常量设为 0 可恢复“最快跳转”，但此时 1 Hz 闪烁肉眼不可见。
- 无升级包时，boot 走完展示窗口后直接校验并跳转已有 app，蓝灯在跳转前保持闪烁状态；跳转前同样执行 R-LED-03/04 的绿灯 300 ms 提示。
- 异常灯语（R-LED-05）自 v1.3 起统一由红灯承担：**红灯常亮 + 蓝、绿灯全灭 + 驻留**。原“蓝灯 5 Hz 闪烁”的实现已被取代，`FML_ERROR_HALF_MS` 随之删除。
- 异常驻留期间不做自动恢复/重试；清除异常的唯一方式是复位或重新写入有效镜像。

### 4.2 runtime 阶段

| 编号 | 需求 | 优先级 |
| --- | --- | --- |
| R-LED-08 | runtime 接管后**立即以 1 Hz 闪烁绿灯**，表示应用主循环正在运行 | 必须 |
| R-LED-09 | runtime 运行期间蓝灯保持灭 | 必须 |
| R-LED-14 | runtime 运行期出现**异常**（应用自检失败、关键任务/外设故障等由 runtime 业务定义的故障）时，**红灯以 1 Hz 闪烁**，绿灯灭、蓝灯灭；故障恢复且业务自判正常后可切回绿灯 1 Hz 闪烁 | 必须 |
| R-LED-07 | ~~接管后绿灯常亮 2 s 再转为闪烁~~（v1.2 取消，“跳转成功”改由 boot 侧 300 ms 绿灯 + runtime 立即 1 Hz 闪衔接体现） | 作废 |
| R-LED-10 | 跳转完成后若 runtime 未能启动（绿灯不再变化、无心跳日志），应能由现场判为“跳转失败”，即 boot 不得在跳转后继续驱动指示灯 | 必须 |

补充约定：

- runtime 的“异常”判据不在本需求内定义（属 runtime 业务），本需求只规定**表现**：红灯 1 Hz 闪、绿灯灭。runtime 需暴露统一的故障置位/清除接口（如 `app_led_fault_set()` / `app_led_fault_clear()`），由业务调用。
- 红灯 1 Hz 闪表示“还活着但故障”；若 runtime 彻底死掉（红灯也不动、无心跳日志），现场应判为“挂死”，与 R-LED-10 的跳转失败区分开。

### 4.3 状态总览

| 状态 | 蓝灯 | 绿灯 | 红灯 |
| --- | --- | --- | --- |
| 上电、boot 初始化中 | 灭（初始化完成后转 1 Hz 闪烁） | 灭 | 灭 |
| boot 正常运行（运行态，含无升级包直接跳转前） | 1 Hz 闪烁 | 灭 | 灭 |
| 检测到升级包、加载前提示（3 s） | 常亮 | 灭 | 灭 |
| 正在擦除 app 区 / 搬运 payload | 常亮（全程不闪） | 灭 | 灭 |
| 加载完成、即将跳转 | 灭 | 常亮（300 ms） | 灭 |
| boot 阶段异常 | 灭 | 灭 | **常亮（驻留）** |
| runtime 正常运行 | 灭 | 1 Hz 闪烁 | 灭 |
| runtime 阶段异常 | 灭 | 灭 | **1 Hz 闪烁** |

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'background':'#0d1117','primaryColor':'#1f2937','primaryTextColor':'#e6edf3','lineColor':'#8b949e'}}}%%
stateDiagram-v2
    [*] --> BootBlink: 上电复位（蓝 1 Hz 闪）
    BootBlink --> PreloadHold: staging 区升级包校验通过（蓝常亮 3 s）
    BootBlink --> Handoff: 无升级包且 app 有效
    PreloadHold --> Loading: 3 s 提示结束（蓝保持常亮）
    Loading --> Handoff: 搬运完成且回读校验通过
    Loading --> BootFault: 擦写失败 / 校验失败
    BootBlink --> BootFault: app 镜像无效
    BootFault --> BootFault: 红灯常亮驻留
    Handoff --> Runtime: 跳转（绿灯常亮 300 ms）
    Runtime --> Runtime: 绿灯 1 Hz 闪烁 + 串口心跳
    Runtime --> RuntimeFault: 业务报异常
    RuntimeFault --> Runtime: 故障清除
    RuntimeFault --> RuntimeFault: 红灯 1 Hz 闪烁
```

![指示灯状态机 v1.3（深色底）](assets/led-states-v1.3.svg)

## 5. 参数要求

| 参数 | 符号（实现中） | 取值 | 允许偏差 |
| --- | --- | --- | --- |
| boot 运行态闪烁频率 | `FML_BLINK_HALF_MS` | 1 Hz（半周期 500 ms） | ±10% |
| boot 运行态最小展示窗口 | `FML_BOOT_BLINK_MS` | 1000 ms | ≥500 ms（至少一个完整亮灭周期） |
| 加载前常亮提示 | `FML_PRELOAD_HOLD_MS` | 3 s | ±5% |
| 加载完成绿灯保持 | `FML_GREEN_SHOW_MS` | 300 ms | ≥200 ms 且 ≤1 s |
| boot 异常红灯 | 无（常亮，无翻转周期） | — | — |
| runtime 绿灯闪烁频率 | `APP_BLINK_HALF_MS` | 1 Hz（半周期 500 ms） | ±10% |
| runtime 异常红灯闪烁频率 | `APP_FAULT_BLINK_HALF_MS`（v1.3 新增，待实现） | 1 Hz（半周期 500 ms） | ±10% |

> `FML_ERROR_HALF_MS`（原 boot 出错 5 Hz）在 v1.3 中删除：boot 异常改由红灯常亮表达，不再需要闪烁参数。

所有时长由 1 ms SysTick 时基计算，不得使用空循环计数（擦写耗时会随芯片状态变化）。

## 6. 验收标准

| 编号 | 验证方法 | 通过判据 |
| --- | --- | --- |
| AC-1 | 烧写 boot，staging 区为空白，上电 | 蓝灯 1 Hz 闪烁 ≥1 个亮灭周期后，绿灯亮 300 ms 并跳转；串口有 boot banner |
| AC-2 | staging 区放入有效升级包，上电 | 蓝灯先 1 Hz 闪（约 1 s），随后**转为常亮并持续约 3 s**，期间不闪烁；3 s 后才出现 `[boot] loading into app...` 日志 |
| AC-3 | 接 AC-2，等待加载结束 | 蓝灯灭、绿灯亮起并保持 ≥200 ms，随后跳转；runtime 接管后绿灯转为 1 Hz 闪烁 |
| AC-4 | 用被截断的升级包（CRC 错误）上电 | **红灯常亮**并驻留，蓝灯、绿灯全灭，不跳转；串口打印对应错误 |
| AC-5 | 拔掉串口（无日志输出）重复 AC-2 | 灯行为与有串口时完全一致 |
| AC-6 | 连续上电 20 次 | 每次灯序列一致，无“卡在某灯常亮”的异常态（正常流程中红灯一次都不亮） |
| AC-7 | runtime 正常运行 10 s | 绿灯稳定 1 Hz 闪烁（10 s 内亮灭各约 10 次），蓝灯、红灯始终灭 |
| AC-8 | 人为触发 runtime 故障条件（按 runtime 业务定义，如自检失败置位） | 绿灯灭、**红灯 1 Hz 闪烁**，串口有故障日志；故障清除后恢复绿灯 1 Hz 闪 |
| AC-9 | 仅擦除 app 区（镜像无效）上电 | boot 不跳转，**红灯常亮**，蓝、绿灯灭 |

验收时需同时记录：观感（肉眼判断 1 Hz 闪与 3 s 常亮）、串口日志时间戳（交叉核对 3 s 提示窗口与加载耗时）。硬件测量条件不具备时，至少完成 AC-1、AC-4、AC-6、AC-9。

## 7. 非目标

- 不规定用 LED 表示具体错误码（如闪烁 N 次的编码），异常原因仍靠串口日志区分；
- 不规定 RGB 混色、呼吸灯、亮度调节等效果；
- 不规定运行期业务状态（如通信连接、告警等级）的细分灯光编码，本需求只区分“正常 / 异常”两种；
- 不规定 runtime 的具体故障判据，该判据由 runtime 业务需求给出。

## 8. 待确认项

| 编号 | 问题 | 影响 | 当前假设 |
| --- | --- | --- | --- |
| Q1 | 蓝、绿、红 LED 的实际 GPIO 与有效电平 | 引脚错则全部灯语失效 | 蓝 PB0、绿 PB1、红 PB2、高电平点亮 |
| Q2 | 红灯方案确认：v1.3 用“红灯常亮 / 1 Hz 闪”取代原“蓝灯 5 Hz 闪”，是否接受（若板上无红灯则须回退为闪烁编码） | 决定 R-LED-05/R-LED-14 是否可实现 | 接受，按三灯实现 |
| Q3 | `FML_BOOT_BLINK_MS`（1 Hz 展示窗口）取 1000 ms 是否合适，是否接受启动多 1 s | 影响启动时间与灯语可见性 | 取 1000 ms |
| Q4 | 是否需要在 boot 启动早期做一次“三灯同亮 100 ms”的自检灯语，证明 LED 通路正常 | 影响 R-HW-3 的验证方式，也能避免“异常是因为红灯坏了而看不出来” | 暂不做 |
| Q5 | runtime “异常”的判定条件（自检哪几项、是否可自动恢复） | 决定 R-LED-14 的触发点 | 先留接口占位，由 runtime 业务补充 |

## 9. 追溯

| 需求 | 实现位置 |
| --- | --- |
| R-HW-2 / R-HW-4 | `boot/bsl/bsl_board.h`、`runtime/bsl/bsl_board.h`（红灯宏待加） |
| R-LED-01 | `boot/apl/boot_main.c`（`blink_window` / `blink_poll`）、`boot/bsl/bsl_time.c` |
| R-LED-11/12 | `boot/apl/boot_main.c`（`FML_PRELOAD_HOLD_MS` 提示 + `fml_loader_apply`）、`boot/fml/fml_loader.c` |
| R-LED-03/04 | `boot/apl/boot_main.c`、`boot/bsl/bsl_led.c`、`boot/fml/fml_jump.c` |
| R-LED-05 | `boot/apl/boot_main.c`（`error_hold()`，v1.3 待从蓝 5 Hz 改为红灯常亮）、`boot/bsl/bsl_led.c` |
| R-LED-08/09 | `runtime/apl/app_main.c`（`APP_BLINK_HALF_MS`） |
| R-LED-10 | `boot/fml/fml_jump.c` |
| R-LED-14 | `runtime/apl/app_main.c`（待实现）、`runtime/bsl/bsl_led.c` |
| 闪烁时基 | `boot/bsl/bsl_time.c`、`runtime/hal/hal_time.c` |

## 10. 变更记录

| 版本 | 日期 | 变更内容 |
| --- | --- | --- |
| v1.0 | 2026-12-16 | 首版：boot 蓝常亮 / 加载蓝 1 Hz 闪 / 完成绿常亮，含 runtime 衔接灯语与验收标准 |
| v1.1 | 2026-12-16 | 取消加载期间蓝灯 1 Hz 闪烁（R-LED-02 作废），新增 R-LED-11 要求加载全程蓝灯常亮 |
| v1.2 | 2026-12-16 | boot 常态改为蓝灯 1 Hz 闪烁（R-LED-01，新增 `FML_BOOT_BLINK_MS` 展示窗口）；新增加载前蓝灯常亮 3 s（R-LED-11）与擦写全程常亮（R-LED-12）；runtime 改为绿灯 1 Hz 闪烁（R-LED-08），R-LED-07 的 2 s 常亮作废 |
| v1.3 | 2026-12-16 | 引入红灯专用于异常：boot 异常改红灯常亮（重写 R-LED-05，删除 `FML_ERROR_HALF_MS`，原蓝 5 Hz 闪被取代），runtime 新增 R-LED-14 红灯 1 Hz 闪；硬件前提扩为三灯（R-HW-1/R-HW-2 加红灯、新增 R-HW-4“红灯只用于异常”）；状态表加红灯列、状态图加两条故障路径；新增 AC-8/AC-9、Q5。**本版仅入需求，代码未改** |
