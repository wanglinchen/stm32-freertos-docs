# stm32-freertos-docs

STM32F429 + FreeRTOS 双镜像工程的**共享文档**仓库：boot 与 runtime 都要看的资料放这里。

固件源码不在本仓库，见同工作区的 `boot/` 与 `runtime/`。

## 目录

| 目录 | 放什么 |
| --- | --- |
| `arch/` | 本目录：双镜像划分、启动流程、分层模型、runtime 的 OS 接入（原计划的 `architecture/`） |
| `tmp/` | 临时草稿与待整理的记录 |

不属于本仓库的：
- 需求文档在 `boot/docs/reqs/`（bootloader 的灯语、启动安全、A/B 升级），runtime 侧需求放 `runtime/docs/`；
- 原理图、datasheet、pinmap 在 `runtime/docs/hardware/`；
- bootloader 的实现说明在 `boot/docs/bootloader/`，能力矩阵在 `boot/docs/roadmap/`。

## 现有文档

- `arch/README.md` — 架构总览与阅读顺序
- `arch/01-partition-and-image.md` — Flash 分区与镜像格式
- `arch/02-boot-sequence.md` — 启动时序、跳转清理、失败分支
- `arch/03-layer-model.md` — 分层模型（osl 是所有层共用的底座）
- `arch/04-runtime-os.md` — FreeRTOS 接入与任务划分

需求（"应该怎样"）在 `boot/docs/reqs/`：

- `led-indicator.md` — REQ-LED-001 指示灯与蜂鸣提示行为
- `boot-safety.md` — REQ-SAFE-001 启动安全与可靠性
- `ota-upgrade.md` — REQ-OTA-001 A/B 双槽与串口升级

## 工作区拉取

```bash
repo init -u git@github.com:wanglinchen/stm32-freertos-manifests.git -b main
repo sync -j4
```
