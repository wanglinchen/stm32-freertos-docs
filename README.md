# stm32-freertos-docs

STM32F429 + FreeRTOS 双镜像工程的**共享文档**仓库：boot 与 runtime 都要看的资料放这里。

固件源码不在本仓库，见同工作区的 `boot/` 与 `runtime/`。

## 建议目录

| 目录 | 放什么 |
| --- | --- |
| `architecture/` | 双镜像划分、启动流程、内存/Flash 分区图 |
| `protocol/` | boot 与 runtime 之间的通信协议、升级包格式 |
| `hardware/` | 原理图说明、引脚分配、外设接线（datasheet 见 `boot/docs/datasheet/`） |
| `requirements/` | 需求文档（编号、验收标准、待确认项） |
| `reviews/` | 设计评审、问题记录、测试报告 |

现有文档：

- `requirements/led-indicator.md` — REQ-LED-001 指示灯行为需求

目录按需新建，空目录记得放 `.gitkeep`。

## 工作区拉取

```bash
repo init -u git@github.com:wanglinchen/stm32-freertos-manifests.git -b main
repo sync -j4
```