# Embedded Skills（嵌入式技能库 · 中文版）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 本目录基于英文原仓库 `embedded-skills-master` 译制整理：正文译为简体中文，代码块、标识符、命令与路径保持原样。为便于在任何通用 AI 助手中使用，另做了通用化调整：仓库规则文件改用通用命名 `AGENTS.md`，插件元数据目录移至 `plugin/`（`plugin.json` + `registry.json`），移除特定 AI 产品名称与作者署名，并新增 `embedded-vitis-design` 专项技能。

一套面向**嵌入式固件工程**的**通用 AI 助手技能集（Skills）**，适配 STM32、GD32、ESP32、RP2040、NXP、Nordic 等常见 MCU 平台，并覆盖 Zynq UltraScale+ MPSoC 与 MicroBlaze（见 `embedded-vitis-design`）。

这些技能用于引导任意支持 `AGENTS.md` / Skills 约定的 AI 编程助手产出**量产级（production-grade）**嵌入式固件，适用于基于 RTOS 的系统、无人机飞控、机器人与工业控制等场景。

## 技能列表

| 技能 | 说明 |
| --- | --- |
| [embedded-architecture](skills/embedded-architecture/SKILL.md) | 固件架构 —— 工程目录结构、分层隔离、依赖规则、平台隔离 |
| [embedded-cstyle](skills/embedded-cstyle/SKILL.md) | C 编码规范 —— 命名、类型、函数、变量、宏、头文件、内存、错误处理、**注释规则（文件头、公共接口 Doxygen、`_reg.h` 四要素）** |
| [embedded-driver-design](skills/embedded-driver-design/SKILL.md) | 驱动分层设计 —— 总线抽象、设备上下文、寄存器封装、Mock 测试 |
| [embedded-rtos-design](skills/embedded-rtos-design/SKILL.md) | RTOS 系统架构 —— 任务拆分、调度、优先级、任务间通信、看门狗 |
| [embedded-isr-design](skills/embedded-isr-design/SKILL.md) | 中断设计 —— 快进快出（Fast In Fast Out）、事件捕获、延迟处理、FromISR API、优先级层次 |
| [embedded-documentation](skills/embedded-documentation/SKILL.md) | 文档生成 —— 五级文档体系，覆盖项目 / 模块 / 接口 / RTOS / 控制文档 |
| [embedded-vitis-design](skills/embedded-vitis-design/SKILL.md) | **（中文版增补）Vitis 专属** —— Zynq UltraScale+（A53/R5）与 MicroBlaze：PS-PL 边界、缓存一致性与 DMA、GIC/AXI INTC、AMP 与 BOOT.BIN、XStatus→error_t 封装、FreeRTOS/RT-Thread 细则 |

## 架构

所有技能共同强制一套统一的分层固件架构：

```text
APP → MODULE → INTERFACE → BSP → PLATFORM
```

依赖关系永远只能**向下指向**。业务逻辑绝不允许依赖 MCU 厂商库。

## 仓库结构

```text
.
├── AGENTS.md              # 仓库规则与开发指南（通用 AI 助手约定文件名）
├── CONTEXT.md             # 项目理念、技术栈、设计原则
├── 00-内容总览.md          # 中文导读：主线、技能对照、指标速查
├── README.md
├── readme_zh_cn.md
├── LICENSE                # MIT（版权声明按许可证要求保留）
├── plugin/                # 通用插件元数据：plugin.json / registry.json
└── skills/                # 七个技能，每个目录一个 SKILL.md
    ├── embedded-architecture/
    ├── embedded-cstyle/
    ├── embedded-driver-design/
    ├── embedded-rtos-design/
    ├── embedded-isr-design/
    ├── embedded-documentation/
    └── embedded-vitis-design/
```

## 快速开始

```bash
# 把全部技能复制到你的 AI 助手的技能目录
cp -r skills/* /path/to/agent/.skills/
```

项目理念与设计原则见 [CONTEXT.md](CONTEXT.md)。

## 许可证

MIT —— 见 [LICENSE](LICENSE)。

## 作者

- **bayze** —— 中文翻译、Vitis 专项增补与通用化整理
