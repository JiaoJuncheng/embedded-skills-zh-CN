---
name: embedded-rtos-design
description: >
  在设计、生成或评审基于 RTOS 的嵌入式固件（FreeRTOS、CMSIS-RTOS2、RT-Thread、Zephyr、ThreadX），
  面向 STM32、GD32、ESP32、无人机飞控与机器人项目时使用。强制实施实时系统架构 ——
  任务拆分、调度、优先级分配、任务间通信、ISR 协同、资源归属与看门狗监控。
  防止 AI 常见反模式：把职责混在一起的巨型任务，以及和通信时序耦合、易抖动的控制环。
---

# 嵌入式 RTOS 设计（Embedded RTOS Design）

## 目的

本技能定义基于 RTOS 的嵌入式系统的架构规则。

目标：

- 调度确定性
- 低延迟
- 任务隔离
- 可维护性
- 可扩展性
- 时序行为可预测

适用范围：FreeRTOS、CMSIS-RTOS2、RT-Thread、Zephyr、ThreadX 等 RTOS。

AI 最常见的错误，是生成一个巨型任务：读传感器、跑 PID、驱动 UART、刷新 OLED、写 Flash 全塞在一个循环里。这种系统：

- 无法做实时行为分析
- 无法扩展，一改就破坏既有功能
- 所有关注点紧耦合
- 会被无关操作带着产生抖动

本技能就是把这种写法拆解成合理的任务架构。

## RTOS 设计原则

### 一个任务，一项职责

每个任务只拥有一个功能域。

正确的任务拆分：

```text
sensor_task      — read sensors, publish data
control_task     — compute control outputs
telemetry_task   — handle communication
logger_task      — background logging
```

错误 —— 巨型超级任务：

```text
main_task:
    read IMU
    run PID
    update OLED
    send UART
    write flash
    osDelay(1)
```

这种模式必须禁止。它把无关关注点耦合在一起，使实时分析无从下手，也无法扩展。

### 控制环时序隔离

控制环绝不能依赖通信时序。

允许：

```text
sensor_task  (1 kHz) → queue → control_task (1 kHz) → queue → motor_task (1 kHz)
telemetry_task (50 Hz, independent)
```

禁止 —— 由通信事件触发控制环：

```text
UART Receive → Trigger Control Loop
```

把控制耦合到通信会引入抖动、破坏控制周期稳定性。这对飞控、平衡车与无人车至关重要。

## 任务分类

AI 创建的每个任务都必须归入以下某一类。

### 采集任务（Acquisition Task）

示例：`imu_task`、`adc_task`、`encoder_task`、`gps_task`

职责：

- 从硬件采集原始数据
- 通过队列或事件发布数据

不得包含：

- 控制算法
- 日志输出
- 网络或协议处理

### 控制任务（Control Task）

示例：`attitude_task`、`motor_control_task`、`balance_task`

职责：

- 根据传感器输入计算控制输出
- 用 `osDelayUntil` / `vTaskDelayUntil` 保证控制环时序

不得包含：

- SPI 或 I2C 寄存器访问
- 显示刷新
- 文件 I/O

### 通信任务（Communication Task）

示例：`uart_task`、`can_task`、`usb_task`、`ethernet_task`

职责：

- 协议编解码
- 管理通信缓冲区
- 把收到的数据转发到相应队列

不得包含：

- 控制律计算
- 应用业务逻辑

### 服务任务（Service Task）

示例：`logger_task`、`storage_task`、`monitor_task`、`health_check_task`

职责：

- 后台日常维护
- 健康监控
- 数据落盘到非易失存储

不得包含：

- 实时控制操作
- 传感器采集

## 调度规则

### 定周期调度

周期任务必须用定周期调度，避免周期漂移。

禁止 —— 会漂移的循环：

```c
while (1) {
    work();
    osDelay(1);
}
```

`osDelay(1)` 是从 `work()` **结束之后**再等 1 ms，所以实际周期会叠加 `work()` 的执行时间而漂移。

必须 —— 无漂移调度：

```c
uint32_t tick = osKernelGetTickCount();

while (1) {
    work();
    osDelayUntil(tick, 1);
}
```

或：

```c
vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(1));
```

> **译注（原文勘误）**：CMSIS-RTOS2 的 `osDelayUntil()` 只接受**一个**参数（绝对 tick），
> 即 `osDelayUntil(tick)`，没有 `osDelayUntil(tick, 1)` 这种双参数写法；双参数的是
> RT-Thread 的 `rt_thread_delay_until(&tick, inc)`。FreeRTOS 对应 `vTaskDelayUntil`。

## 优先级规则

按实时关键性分配优先级：

```text
Higher Priority
    ↑
    Control Task           (highest — hard real-time)
    ↑
    Sensor Task            (next — data freshness)
    ↑
    Communication Task     (soft real-time)
    ↑
    Service / Logging Task (background)
    ↑
    Idle                   (lowest)
```

飞控示例：

```text
control_task       priority 6
imu_task           priority 5
uart_task          priority 4
logger_task        priority 2
```

## 任务间通信规则

任务间共享数据**绝不能**使用裸全局变量。

禁止：

```c
// shared header
extern imu_data_t g_imu;   // forbidden
```

### 队列 —— 用于数据流

生产者到消费者的流式数据用消息队列：

```text
imu_task → [queue] → control_task
```

```c
osMessageQueuePut(imu_queue_id, &data, 0, timeout);
osMessageQueueGet(imu_queue_id, &data, NULL, wait);
```

### 事件标志 —— 用于状态通知

状态变化用事件标志通知：

- DMA 传输完成
- 数据就绪
- GPS 已定位

```c
osEventFlagsSet(event_id, IMU_DATA_READY);
osEventFlagsWait(event_id, IMU_DATA_READY, flags, timeout);
```

### 互斥量 —— 用于共享资源

多个任务访问同一共享资源（Flash、SD 卡、共享内存缓冲）时用互斥量：

```c
osMutexAcquire(flash_mutex_id, timeout);
// access shared flash
osMutexRelease(flash_mutex_id);
```

**不要**把互斥量当作消息传递机制使用。

## ISR 协同规则

ISR 必须极简，只允许以下操作：

- 置事件标志
- 发送到队列（ISR 安全 API）
- 释放信号量（ISR 安全 API）
- 启动一次 DMA 传输

示例：

```c
void USART_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    xQueueSendFromISR(rx_queue_id, &rx_byte, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

ISR 内禁止：

```c
printf()                  // blocking, non-deterministic
malloc() / free()         // non-deterministic latency
floating-point math       // excessive stack and cycle cost
protocol parsing          // should be in task context
control algorithm math    // should be in task context
```

### DMA 延迟处理模式

正确：

```text
DMA ISR → [event] → communication_task → protocol_parser
```

错误（全部在 ISR 上下文中完成）：

```text
DMA ISR → protocol_parser → control_algorithm
```

## 资源归属规则

每个硬件资源必须且只能有一个归属任务。

示例：

```text
UART1 → owner: telemetry_task
SPI1  → owner: imu_task
I2C1  → owner: sensor_task
```

禁止 —— 多个任务直接写同一个 UART：

```text
imu_task       ──┐
logger_task    ──┤→ UART1 (conflict)
control_task   ──┘
```

正确 —— 单归属，经队列共享：

```text
all tasks → [queue] → telemetry_task → UART1
```

## 看门狗规则

每个 RTOS 工程都必须包含看门狗或健康监控机制：

```c
health_monitor_task:
    - verify all task periodic heartbeats
    - monitor queue fill levels
    - track CPU load (via idle task hook)
    - report anomalies or trigger safe state
```

最低限度的看门狗覆盖范围：

- 任务存活（每个任务在自己的周期内翻转一个"仍然存活"标志）
- 队列深度（检查是否接近溢出）
- 栈水位（configASSERT 或 uxTaskGetStackHighWaterMark）

## 时序文档化

创建周期任务时，在任务设计文档中记录以下参数：

```text
+----------------+------+----------+-------+--------+
| Task           | Hz   | Priority | Stack | WCET   |
+----------------+------+----------+-------+--------+
| imu_task       | 1000 | 5        | 1024  | 150 µs |
| control_task   | 1000 | 6        | 1024  | 200 µs |
| telemetry_task | 50   | 3        | 512   | 50 µs  |
+----------------+------+----------+-------+--------+
```

每个硬实时任务都应估算并记录 WCET（最坏情况执行时间）。

## 校验清单

生成 RTOS 代码后，逐项核对：

- [ ] 每个任务都有单一、清晰定义的职责
- [ ] 没有把采集、控制、通信混在一起的超级任务
- [ ] 周期任务使用 `osDelayUntil` 或 `vTaskDelayUntil`（而非 `osDelay`）
- [ ] 优先级按实时关键性分配
- [ ] ISR 中没有 `printf`、`malloc`、浮点运算、协议解析或控制逻辑
- [ ] ISR→任务交接通过队列或事件（而非共享全局变量）
- [ ] 任务间通信使用队列、事件或互斥量 —— 不是裸 `extern` 全局变量
- [ ] 控制环未与通信时序耦合
- [ ] DMA 后处理在任务上下文运行，不在 ISR 中
- [ ] 每个硬件资源都有唯一的归属任务
- [ ] 存在看门狗或健康监控，并覆盖任务存活检查
- [ ] 时序参数（周期、优先级、栈、WCET）已文档化

## 自动修复策略

发现违规时：

1. **识别**任务职责重叠或 ISR 越界
2. **拆分**巨型任务为单一职责任务
3. **替换**裸全局共享为队列、事件或互斥量
4. **搬移** ISR 中的重活（协议解析、控制运算）到任务上下文（延迟处理）
5. **引入**资源归属模型 —— 每个外设只有一个归属者
6. 按实时关键性**重新分配**优先级
7. **重新生成** RTOS 架构与任务文档
