# 嵌入式固件技能库（仓库规则）

本仓库包含面向嵌入式固件工程的可复用技能（Skills）。

所有技能直接存放在 `skills/` 下：

```text
skills/
├── embedded-architecture
├── embedded-cstyle
├── embedded-documentation
├── embedded-driver-design
├── embedded-isr-design
└── embedded-rtos-design
```

## 项目文件

- [CONTEXT.md](CONTEXT.md) —— 项目理念、技术栈、设计原则
- [AGENTS.md](AGENTS.md) —— 仓库规则与开发指南（通用 AI 助手约定文件名）
- 每个技能都有自己的 `SKILL.md`，内含详细规则与校验清单

## 技能职责

- `embedded-architecture`
  - 固件架构 —— 工程结构、分层隔离、依赖方向、平台隔离

- `embedded-cstyle`
  - C 编码规范 —— 命名、类型、函数、变量、宏、头文件、内存、错误处理

- `embedded-documentation`
  - 文档生成 —— 五级文档体系：项目、模块、接口、RTOS/ISR、控制

- `embedded-driver-design`
  - 驱动分层设计 —— 总线抽象、设备上下文、寄存器封装、Mock 测试

- `embedded-isr-design`
  - 中断设计 —— 快进快出、事件捕获、FromISR API、延迟处理

- `embedded-rtos-design`
  - RTOS 系统架构 —— 任务拆分、调度、优先级、任务间通信、看门狗

- `embedded-vitis-design`
  - Vitis 专属规则 —— Zynq UltraScale+（A53/R5）/ MicroBlaze：PS-PL 边界、缓存一致性与 DMA、GIC/AXI INTC、AMP 与 BOOT.BIN、BSP 封装、FreeRTOS/RT-Thread

## 仓库规则

每个技能必须：

1. 直接存放在 `skills/` 目录下
2. 包含有效的 `SKILL.md`
3. 在 `plugin/plugin.json` 中注册（登记在 `plugin/registry.json`）
4. 在本文档中列出

## 技能开发指南

创建或修改技能时：

- 保持职责聚焦、单一用途
- 避免技能之间的功能重叠
- 优先沉淀可复用的工程规则，而非项目特定逻辑
- 必要时附上实用示例
- 与现有技能的结构和命名保持风格一致

目标是为 AI 辅助开发构建一个可维护、可扩展、专业的嵌入式固件技能库。
