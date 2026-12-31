---
name: embedded-documentation
description: >
  在创建或评审嵌入式固件工程（STM32、FreeRTOS、无人机、机器人）时使用，
  确保文档完整、一致、可维护。自动生成并校验工程文档：README、架构文档、模块设计文档、
  接口规格、RTOS 任务设计、ISR 文档、状态机、硬件引脚映射与数据流图。
  触发时机：新工程、新模块、新 RTOS 任务/ISR、检测到状态机，或任何尚未文档化的组件。
---

# 嵌入式文档（Embedded Documentation）

## 目的

本技能定义嵌入式固件工程的文档标准。目标是确保每个生成的项目都附带足够的文档，让另一位工程师能够理解、构建、修改和维护该系统。

目标：

- 可维护性
- 可追溯性
- 新人上手效率
- 架构可见性
- 设计一致性

最有价值的嵌入式文档不是 Doxygen API 注释 —— 而是**架构总览、RTOS 任务设计与硬件资源映射**，它们能让新工程师在几分钟内理解整个系统。

文档必须与代码同步演进。绝不允许公共模块没有文档。

## 文档分级总览

| 级别 | 内容 | 生成时机 |
|------|------|----------|
| L1 —— 项目级 | README、架构、构建、硬件、目录结构 | 新建工程 |
| L2 —— 模块级 | 每个模块的设计文档 | 新建模块时 |
| L3 —— 接口级 | 接口契约文档 | 新建接口时 |
| L4 —— RTOS/ISR | TaskDesign、ISRDesign、EventFlow | 检测到 `osThreadNew` 或 `IRQHandler` |
| L5 —— 控制层 | ControlLoop、StateMachine、Estimator | 检测到状态机枚举或控制结构体 |

## 项目级文档（L1）

新建嵌入式工程时，生成：

```text
README.md

docs/
├── Architecture.md
├── Build.md
├── Hardware.md
└── DirectoryStructure.md
```

### README 要求

每个工程的 README 必须包含：

```markdown
# Project Overview

What this firmware does and which hardware it targets.

# Features

Key capabilities and supported peripherals.

# Hardware Platform

MCU family, board revision, key pin assignments.

# Build Instructions

Toolchain, build commands, optional features.

# Flash Instructions

Debugger, probe, or bootloader method.

# Project Structure

Overview of the directory layout.

# Software Architecture

Layer diagram and dependency direction.

# Dependencies

Middleware, SDKs, toolchains required.

# License
```

### 架构文档

必须描述分层模型 —— 用 ASCII 依赖图：

```text
app/
 ↓
module/
 ↓
interface/
 ↓
bsp/
 ↓
platform/
```

说明每一层的职责以及依赖方向约束。

### 目录结构文档

根据实际工程目录树自动生成：

```text
project/
├── app/              — Application entry, tasks, state machines
├── module/           — Business logic modules
├── interface/        — Hardware abstraction contracts
├── bsp/              — Board-specific driver implementations
├── platform/         — Vendor SDK, HAL, CMSIS, linker scripts
├── middleware/       — Third-party (FreeRTOS, lwIP, FatFS)
├── docs/             — Documentation
├── tools/            — Build and debug scripts
└── tests/            — Unit and integration tests
```

### 硬件文档

当工程引用了 GPIO、UART、SPI、I2C、CAN、PWM 或 ADC 时，生成 `docs/Hardware.md`，内含资源表：

```markdown
| Peripheral | Interface | Target       | Purpose          |
|------------|-----------|--------------|------------------|
| USART1     | uart_if   | Telemetry    | 115200 baud      |
| SPI1       | spi_if    | ICM-42688    | IMU data @ 1MHz  |
| TIM3       | pwm_if    | Motor driver | 50Hz PWM         |
| ADC1       |           | Battery      | Voltage monitor  |
| PB0        | gpio_if   | LED          | Status indicator |
```

## 模块级文档（L2）

新建模块（例如 `module/motor/`）时，生成 `docs/modules/motor.md`：

```markdown
# Motor Module

## Purpose

Control motor output — converts speed commands into PWM signals and monitors fault status.

## Responsibilities

- speed control loop execution
- PWM generation via pwm_if
- fault detection and safe stop
- current limiting

## Public API

error_t motor_init(void)
error_t motor_set_speed(int32_t rpm)
void    motor_stop(void)
bool    motor_is_faulted(void)

## Dependencies

- pwm_if
- timer_if
- gpio_if

## Data Flow

control_module → motor_module → pwm_if → platform_pwm

## State Machine

STOPPED → STARTING → RUNNING → FAULT → STOPPED
```

## 接口文档（L3）

`interface/` 中的每个接口都必须说明：

```markdown
# UART Interface

## Purpose

Provide hardware-independent UART access for modules.

## Public API

int32_t uart_init(uart_config_t *cfg)
int32_t uart_write(const uint8_t *data, uint32_t len)
int32_t uart_read(uint8_t *data, uint32_t len)

## Ownership

Implemented by BSP layer. Consumed by module/ layer.

## Thread Safety

Not thread-safe. Caller must protect with mutex or critical section.
```

## RTOS 任务文档（L4）

当代码中出现 `osThreadNew()` 或 `xTaskCreate()` 时，生成 `docs/TaskDesign.md`：

```markdown
# Task Design

| Task            | Period | Priority | Stack  | Responsibility          |
|-----------------|--------|----------|--------|-------------------------|
| imu_task        | 1 ms   | High     | 512    | Sensor acquisition      |
| control_task    | 1 ms   | High     | 1024   | PID control loop        |
| telemetry_task  | 20 ms  | Low      | 256    | UART telemetry output   |
| usb_cdc_task    | event  | Medium   | 512    | USB serial handling     |
```

同时记录同步原语：

```markdown
### Synchronization

| Resource         | Type         | Purpose                  |
|------------------|--------------|--------------------------|
| imu_data_queue   | MessageQueue | IMU → Control            |
| control_mutex    | Mutex        | Shared setpoint access   |
| telemetry_event  | EventFlags   | Telemetry trigger        |
```

## ISR 文档（L4）

当代码中出现 `IRQHandler` 函数时，生成 `docs/ISRDesign.md`：

```markdown
# ISR Design

| Interrupt      | Source   | Priority | Execution Time | Shared Variables        |
|----------------|----------|----------|----------------|-------------------------|
| USART1_IRQn    | RX       | 5        | < 5 µs         | rx_buffer, rx_index     |
| TIM3_IRQn      | Update   | 4        | < 2 µs         | pwm_duty                |

### Deferred Processing

| ISR            | Deferred Mechanism     | Consumer      |
|----------------|------------------------|---------------|
| USART1_IRQn    | osMessageQueuePut      | usb_cdc_task  |
| TIM3_IRQn      | Direct (in-isr update) | —             |
```

## 状态机文档（L5）

当代码中出现状态枚举或 `switch(state)` 时，生成 `docs/StateMachine.md`：

```text
INIT
 ↓
IDLE
 ↓
RUNNING
 ↓
FAULT → IDLE
```

并补充转移条件：

```markdown
| Transition | From     | To       | Condition               |
|------------|----------|----------|-------------------------|
| start      | IDLE     | RUNNING  | system_ready == true    |
| fault      | RUNNING  | FAULT    | motor_fault_detected    |
| reset      | FAULT    | IDLE     | fault_ack received      |
| error      | INIT     | IDLE     | init complete           |
```

## 图表生成规则

生成文档时，架构图与数据流图优先使用 ASCII 图，这样在任何 Markdown 查看器中都能直接显示，无需外部工具。

### 架构图

```text
app/
 ↕
module/
 ↕
interface/
 ↕
bsp/
 ↕
platform/
```

### 数据流图

```text
imu_sensor
    ↓ (SPI)
imu_module
    ↓ (queue)
estimator
    ↓ (shared data)
controller
    ↓ (pwm_if)
motor_driver
```

### 任务交互图

```text
imu_task ──queue──→ control_task ──queue──→ telemetry_task
```

## 文档校验清单

生成代码后，逐项核对：

- [ ] README 存在且覆盖所有必需章节
- [ ] 架构文档描述了分层模型
- [ ] 构建说明已文档化
- [ ] 硬件资源有外设表记录
- [ ] 每个新模块都有设计文档
- [ ] 所有接口都说明了用途、API、归属方与线程安全性
- [ ] RTOS 任务记录了周期/优先级/栈/职责
- [ ] ISR 记录了中断源、延迟、共享变量与延迟处理方式
- [ ] 状态机记录了转移与条件
- [ ] 依赖图与数据流已文档化
- [ ] 目录结构已文档化

## 自动修复策略

发现文档缺失时：

1. **识别**未文档化的组件（模块、接口、任务、ISR、硬件）
2. **生成**对应文档，套用上述模板
3. **挂链**：从 README 目录中链接到新文档
4. **更新**架构引用，保持文档图一致

文档应与代码同步演进。绝不允许公共模块没有文档。
