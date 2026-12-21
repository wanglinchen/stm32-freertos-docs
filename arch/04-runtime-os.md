# 04 · runtime 的 OS 层（`osl`）

`osl` 是 runtime 的**公共底座**，不在 `apl → fml → bsl` 的竖梯上：任何一层都可以直接调它的延时、任务、临界区、
日志与 panic，不必经过转发封装。它自己只向下够 `hal`（`hal_log.h` 的等级常量 + CMSIS 内核头），从不反向依赖业务。

它也是唯一允许 include FreeRTOS 头文件的地方。除它以外，`apl` / `fml` / `bsl` 只认 `osl_kernel.h` 这一份接口，
不认 `task.h`、不认 `TaskHandle_t`。目的很实际：**内核换代（V11 → V12，或换 Zephyr/ThreadX）时改一层就够，
且内核符号不会漏到业务里，变成"顺手调个 xQueueSend"的隐性依赖。**

## 1. 内核与版本

| 项 | 值 |
| --- | --- |
| 上游 | FreeRTOS-Kernel **V11.1.0**（`vendor/freertos/` 原样，只改配置） |
| 端口 | `portable/GCC/ARM_CM4F`（硬件浮点，任务切换时保存 S16–S31） |
| 内存 | `heap_4.c`，32 KB 池，首次适配 + 相邻块合并 |
| 许可 | MIT（`vendor/freertos/LICENSE.md` 随源码保留） |

源码在仓库里是摊平的（`src/port.c`、`src/heap_4.c` 不再有 `portable/` 前缀），升级时的路径对照表见 `runtime/osl/README.md` 第 1 节。

## 2. 关键配置

| 配置 | 值 | 取舍 |
| --- | --- | --- |
| `configCPU_CLOCK_HZ` | `SystemCoreClock` | 跟随 `system_stm32f4xx.c`，改主频不用改这里 |
| `configTICK_RATE_HZ` | 1000 | 1 tick = 1 ms，`osl_delay_ms` 精度即 1 ms，代价是每秒 1000 次 SysTick |
| `configMAX_PRIORITIES` | 8 | 内核 8 档，业务只用 4 档（见下） |
| `configMINIMAL_STACK_SIZE` | 256 字（1 KB） | 空闲任务栈，也是 `osl_task_create` 的下限 |
| `configTOTAL_HEAP_SIZE` | 32 KB | 实测 `.bss` 里 `ucHeap` 占 `0x8000` |
| `configCHECK_FOR_STACK_OVERFLOW` | 2 | 用魔术字 + 边界双检，溢出走 panic |
| `configUSE_MALLOC_FAILED_HOOK` | 1 | 堆耗尽走 panic，不静默返回 `NULL` |
| `configSUPPORT_STATIC_ALLOCATION` | 0 | 只用动态分配，省掉两个静态分配钩子 |
| `configUSE_TIMERS` | 1 | 定时器任务 7 优先级、队列 8、栈 512 字 |
| `configMAX_SYSCALL_INTERRUPT_PRIORITY` | `5 << 4` | 能调 `FromISR` 的中断，NVIC 数值必须 ≥ 5 |

优先级梯度（业务只用这四个别名）：

| 别名 | 值 | 场景 |
| --- | --- | --- |
| `OSL_PRIO_LOW` | 1 | 日志、非实时后台任务 |
| `OSL_PRIO_NORMAL` | 2 | 一般业务、灯语 |
| `OSL_PRIO_HIGH` | 3 | 有截止时间的控制环 |
| `OSL_PRIO_REALTIME` | 4 | 极短、必须立即响应的处理 |

8 档内核里 7 留给定时器任务、0 给空闲任务，业务不要碰这两档。

## 3. 接口与语义

| 接口 | 语义 | 注意 |
| --- | --- | --- |
| `osl_init()` | 初始化内核对象，打印 tick/heap 配置 | 必须在建任务前调用一次 |
| `osl_task_create(name, fn, arg, prio, stack_words, &out)` | 建任务并从堆上分配上下文 | 栈单位是**字**（1 字 = 4 B） |
| `osl_start()` | 启动调度器 | 不返回 |
| `osl_delay_ms(ms)` | 相对延时 | 小于 1 tick 时按 1 tick 处理；只能在任务里调 |
| `osl_uptime_ms()` | 开机毫秒数 | 由 tick 计数换算 |
| `osl_enter_critical()` / `osl_exit_critical()` | 临界区 | 保存/恢复 BASEPRI，**可嵌套**；区内禁止阻塞调用 |
| `osl_status_str(rc)` | 返回码转字符串 | 打日志用 |

任务入口**不允许 return**：`osl_task_trampoline` 会把"入口返回"当成编程错误并 panic，
因为 FreeRTOS 里任务退出必须显式 `vTaskDelete(NULL)`，隐式返回会留在已释放的栈上跑。

## 4. 栈与中断

- 栈单位是字，`osl_task_create(..., 512, ...)` = 2 KB；
- 浮点任务的额外开销是 **132 B**（S16–S31 + FPSCR + 对齐），涉及浮点或 `printf` 的任务建议 ≥ 2 KB；
- 用 `uxTaskGetStackHighWaterMark()`（已随 API 裁剪打开）量峰值，别靠猜；
- 中断里不调 `osl_delay_ms`，要唤醒任务用 `xTaskNotifyFromISR` / `xQueueSendFromISR`，
  并且该中断的 NVIC 优先级数值 **≥ 5**（数值越小优先级越高，写成 0–4 会在临界区里打断内核）。

`osl` 的临界区实现是内联汇编读写 `BASEPRI`：进入时写 `configMAX_SYSCALL_INTERRUPT_PRIORITY`，退出时恢复保存值。
用 BASEPRI 而不是 `PRIMASK` 的原因：它只屏蔽"允许调内核 API"的那批中断，高优先级硬实时中断（0–4）依旧能响应。

## 5. panic 出口

`osl/panic` 接手所有"跑不下去"的场合，统一行为是：打印一行 → 调 `osl_panic_hook(kind, pc, lr, sp)` → `__disable_irq()` → 死循环。

| 触发 | 入口 | 打印内容 |
| --- | --- | --- |
| `configASSERT` 失败 | `osl_panic_assert()` | 表达式、文件、行号 |
| `osl_init` / 建任务失败等显式错误 | `osl_panic()` | 原因串 |
| HardFault / MemManage / BusFault / UsageFault | 四个 naked 入口 → `osl_panic_fault()` | `CFSR`/`HFSR`/`MMFAR`/`BFAR` + 压栈帧 R0–R3/R12/LR/PC/xPSR |
| 栈溢出 | `vApplicationStackOverflowHook` | 任务名 |
| 堆耗尽 | `vApplicationMallocFailedHook` | 固定串 |
| 未接线的中断 | `UnhandledIRQ_Handler` | IPSR（异常号 = 16 + IRQn） |

现场还原：`arm-none-eabi-addr2line -e build/runtime.elf -f -C <PC>`。`osl_panic_hook` 在 `osl` 里只是**弱定义的空实现**，
runtime 的 `apl/main/app_panic.c` 覆盖它：读 `SCB->CFSR/HFSR` → 写 EEPROM 0xE0 的 32 B panic 记录 → `APP_PANIC_REBOOT=1` 时软复位。
复位后 boot 打印 `last panic:` 并把 `btry+1`，三次后自动回滚到另一槽——**现场不再因为自动重启而丢失，而是先落盘再重启**。
置 `APP_PANIC_REBOOT=0` 可退回"停住看红灯 + 串口"的调试形态。

注意 `osl` 不允许反向依赖 `bsl`，所以钩子的参数只有 `kind/pc/lr/sp` 四个整数，记录怎么落盘由 `apl` 决定。

## 6. 硬浮点 ABI（最容易踩的坑）

CM4F 端口在上下文切换时按 FPU 状态出栈，所以**整个镜像**必须用硬浮点编译：

```
-mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard
```

`toolchain.make` / 构建脚本里 CPU 开关要三项一起设。若 runtime 里混入了 `-mfloat-abi=soft` 编出来的目标，
症状固定且迷惑：**编译链接全过，第一次任务切换直接 UsageFault**（`CFSR.UFSR.UNDEFINSTR` 或 FPU 相关位）。

## 7. 现状与验证

已完成的验证（2026-12-17，直编绕开框架）：

| 项 | 结果 |
| --- | --- |
| 逐文件编译（`osl` 2 个 + 内核 8 个 + `hal_log.c`） | 0 error / 0 warning |
| 链接（启动文件 + `system_stm32f4xx.c` + `hal/chip/linker/stm32f429igx_flash.ld`） | 成功 |
| 尺寸 | `.text` 12 068 B / `.data` 12 B / `.bss` 35 748 B |
| 向量表 | `g_pfnVectors` = `__rom_start` = `0x08020080` |

验证期修掉的四个集成缺陷（已入库）：缺 `INCLUDE_vTaskDelay`（`osl_delay_ms` 链不上）、
`configSUPPORT_STATIC_ALLOCATION=1` 但没实现两个静态分配钩子、启动文件要的 `UnhandledIRQ_Handler` 没人定义、
`system_stm32f4xx.c` 要的 `__rom_start` 链接脚本没定义。

未完成：

1. `toolchain.make`、`scripts/build/build.py`、根 `Kconfig`/`Makefile` 还没就位，`make` 跑不了；
2. `apl/main/app_main.c` 仍是裸 `main` + 已删除的 `hal_time.h`/`hal_uart.h`，**runtime 整体还没接通**；
3. 上板未验证：第一次烧 runtime 时必须确认绿灯 1 Hz 闪烁（v1.2 语义）与串口心跳，
   若出现停滞/HardFault，优先查浮点 ABI 与中断优先级。
