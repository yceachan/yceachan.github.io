# 原始研究材料

目录标明本地原件的研究状态。本页连接原件、研究问题和笔记，另列仅有外部链接的来源。

## 研究中 · In-Practice

[STM32F4 实操备忘](In-Practice/Gemini_STM32F4-嵌软实操备忘_20261219-0204.md)把三次讨论带到同一块板上。[001](../.issues/open/001-feat-freertos-hil/issue.md)记录工程方案。每条问题独立判断何时形成稳定笔记。

| 原始讨论 | 要解释的关键判断 | 已有依据与待深化处 |
|---|---|---|
| [高级语言与 Rust HIL](In-Practice/Gemini_高级语言在嵌软的应用生态与HIL_20261219-0159.md) | 日志改变时序时，如何从板外观察故障？ | [调试与转储](../codebase/freertos-bsp-stm32/docs/hil-design.md)覆盖受控测试。要分清在线读取、停核取证与保留既有故障现场所需的连接条件。 |
| [RTOS Ringbuf](In-Practice/Gemini_RTOS-Ringbuf-设计指南_20261219-0200.md) | 从单写单读到抢占与 DMA，数据何时对消费者可见？ | [事件包设计](../codebase/freertos-bsp-stm32/docs/arch.md#定界事件包)给出了预留顺序。还要解释反序提交、覆盖与借出保护怎样相互制约。 |
| [Event Bus](In-Practice/Gemini_Zephyr嵌入式事件总线设计_20261219-0200.md) | 从裸机同步回调到 RTOS，怎样选择交付语义？ | 从[订阅者上下文](../codebase/freertos-bsp-stm32/docs/arch.md#订阅者的执行上下文)追踪一次短按。重点在于谁承担慢回调的耗时和队列满载的代价。 |
| [Vibe Coding 协作复盘](In-Practice/Astra_一次VibeCoding中模型不对齐行为的沉淀复盘与谈心.md) | 如何在 Agent 连续实施时保留对技术方向的判断？ | [认知笔记初稿](../notes/Harness/洞悉底软的工程师与Hacker的vibe心经.md)以 README 定位偏移和 Ringbuf 取消预留为例。 |

## 已闭环 · exhausted

- [无线音频原始漫谈](exhausted/Gemini_Bluetooth-7.0-HDT_20261219-0656.md)（[分享链接](https://share.gemini.google/KJvbETkBHiil)） → [无线音频的嵌入式生态漫谈](../notes/RF/无线音频的嵌入式生态漫谈.md)。从开麦音质追到协议选择和接收器分工。后续特定产品的兼容性问题按版本另查。
- [just 手册](https://just.systems/man/zh/)与 [BazaarPlusPlus 工程实例](https://github.com/yceachan/BazaarPlusPlus/tree/0048109e10a56d2be840cfe8c17c858c6e77ab0e)（外部来源） → [just 命令运行器](../notes/Toolchains/just-rust实现的新兴命令行工具.md)。多语言子项目如何组织统一的开发和 CI 入口。

## Reference

- [ARM Cortex-M3 与 Cortex-M4 权威指南，第三版](Reference/ARM%20Cortex-M3与Cortex-M4权威指南%20第三版.pdf) · 内核、异常、调试机制。
- [STM32F4xx 中文参考手册](Reference/STM32F4xx中文参考手册.pdf) · 外设与寄存器，查阅时核对芯片型号及手册修订版。
