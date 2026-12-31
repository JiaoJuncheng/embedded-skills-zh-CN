---
name: embedded-isr-design
description: >
  在生成或评审嵌入式固件（STM32、GD32、ESP32、FreeRTOS、裸机、无人机飞控、机器人）
  的中断服务程序（ISR）时使用。强制贯彻"快进快出（Fast In, Fast Out）"原则 ——
  ISR 只负责捕获事件，把处理延迟到任务上下文。拦截 AI 常见错误：在 ISR 里解析协议、
  跑控制算法、printf/malloc、阻塞调用、忘记清中断标志、未使用 FromISR API 对接 RTOS。
---

# 嵌入式 ISR 设计（Embedded ISR Design）

## 目的

为嵌入式系统设计并评审中断服务程序。

目标：

- 低中断延迟
- 执行确定性
- ISR 工作量最小化
- 与 RTOS 安全集成
- 系统行为可预测

核心原则：**ISR 捕获事件，任务处理业务逻辑。** ISR 不是一个普通函数 —— 它是硬件触发的上下文切换，必须以尽可能快的速度执行并返回。

AI 最常见、也最危险的错误，是写出包含协议解析、传感器融合、PID 计算或 `printf` 调用的 ISR。这种写法会：

1. 抬高其他所有中断的延迟（被阻塞或被抢占）
2. 破坏 RTOS 调度（调度器只在 ISR 之外运行）
3. 导致 DMA 缓冲区溢出（数据到达速度快于臃肿 ISR 的处理速度）
4. 引入抖动，使控制环失稳
5. 当 ISR 试图获取被抢占任务持有的互斥量时，产生死锁风险

## ISR 核心原则

**快进快出（Fast In, Fast Out）** —— 快速进入，只做最小必要动作，立即退出。

ISR 的耗时应当以**微秒**计，而不是毫秒。

## ISR 职责边界

### ISR 中允许 —— 只做事件捕获

- 读硬件状态寄存器
- 清除中断标志
- 记录时间戳
- 把少量、有界的数据拷贝到缓冲区或寄存器
- 置事件标志（`xTaskNotifyGiveFromISR`、`osEventFlagsSet`）
- 发送到队列（`xQueueSendFromISR`、`osMessageQueuePut`）
- 释放信号量（`xSemaphoreGiveFromISR`）
- 启动一次 DMA 传输
- 唤醒任务（`vTaskNotifyGiveFromISR`）
- 有界计数器自增

### ISR 中禁止 —— 业务处理

- 协议解析（JSON、protobuf、NMEA、MAVLink、自定义二进制）
- 姿态估计（Mahony、Madgwick）
- PID 计算或任何控制律计算
- 卡尔曼滤波更新
- 路径规划或导航逻辑
- 文件系统操作
- Flash 写入/擦除
- 网络协议处理
- 显示刷新（OLED、LCD）
- 日志输出
- 边界不固定的复杂循环
- 任何形式的阻塞调用

## ISR 执行时间预算

每个 ISR 都必须有有界且可预测的执行时间。

| ISR 类型 | 建议最大执行时间 |
|----------|------------------|
| GPIO     | < 5 µs           |
| UART     | < 10 µs          |
| SPI      | < 10 µs          |
| DMA      | < 10 µs          |
| I2C      | < 15 µs          |
| CAN      | < 20 µs          |
| Timer    | < 20 µs          |

禁止 —— ISR 中出现无界循环：

```c
for (int i = 0; i < large_variable; i++) {  // forbidden — unbounded
    process(data[i]);
}
```

## ISR 中的数据处理

允许 —— 最小化的数据搬运：

```c
rx_buf[index++] = data;       // allowed — bounded ring buffer write
```

禁止 —— 重度处理：

```c
json_parse(&parser, byte);       // forbidden
protobuf_decode(&msg, buf, len); // forbidden
kalman_update(&kf, measurement); // forbidden
```

## `printf` 规则

ISR 上下文中**严格禁止** `printf`（或任何 printf 系列函数）。原因：

- 阻塞（等待 stdout，可能是 UART、半主机或 ITM）
- 执行时间不确定
- 通常不可重入
- 延迟极高（单次 `printf` 可能耗时数百微秒到数毫秒）

禁止：

```c
void USART1_IRQHandler(void) {
    printf("rx byte: %02x\r\n", data);  // forbidden
}
```

## 动态内存规则

ISR 中严格禁止堆分配函数：

```c
malloc(size);     // forbidden
calloc(n, size);  // forbidden
realloc(ptr, sz); // forbidden
free(ptr);        // forbidden
```

堆操作的延迟不确定（合并、拆分，以及某些分配器的垃圾回收），违背 ISR 的执行时间有界要求。

## 浮点运算规则

ISR 上下文中禁止大量浮点运算：

```c
float angle = atan2f(y, x);  // forbidden — FPU operations are costly, stack-heavy
```

在带 FPU 的 Cortex-M4F/M7F 上，单次 `atan2f` 就可能花 50~150 个周期；在无 FPU 的 Cortex-M3/M0 上，软件浮点仿真会额外消耗数千周期和大量栈空间。

## HAL 调用规则

允许 —— 用于清除硬件状态的中断分发调用：

```c
HAL_UART_IRQHandler(&huart1);  // allowed — dispatches to HAL RX/TX/error callbacks
HAL_DMA_IRQHandler(&hdma);     // allowed
```

禁止 —— ISR 中的阻塞型 HAL 操作：

```c
HAL_UART_Transmit(&huart1, data, len, timeout);  // forbidden — blocking, polling
HAL_SPI_Transmit(&hspi1, data, len, timeout);    // forbidden
HAL_Delay(ms);                                    // forbidden — SysTick-based blocking
```

## DMA 协同设计

正确 —— DMA 完成中断只通知任务去处理数据：

```text
DMA Complete IRQ → [Event Flag / TaskNotify] → Task → Process Data
```

错误 —— DMA ISR 里直接内联处理：

```text
DMA Complete IRQ → Parse Protocol → Control Logic  (forbidden)
```

## RTOS 集成规则

使用 RTOS（FreeRTOS、CMSIS-RTOS2、RT-Thread、Zephyr）时，ISR 到任务的通信**必须**使用 RTOS API 的 `FromISR` 变体：

FreeRTOS 必须使用：

```c
xQueueSendFromISR(queue, &data, &higherPriorityTaskWoken);
vTaskNotifyGiveFromISR(task, &higherPriorityTaskWoken);
xSemaphoreGiveFromISR(semaphore, &higherPriorityTaskWoken);
portYIELD_FROM_ISR(higherPriorityTaskWoken);
```

CMSIS-RTOS2 必须使用：

```c
osMessageQueuePut(queue, &data, 0, timeout);      // allowed in ISR
osEventFlagsSet(flags, mask);                     // allowed in ISR
```

禁止 —— ISR 中使用非 FromISR API：

```c
xQueueSend(queue, &data, timeout);     // forbidden
osMessageQueuePut(queue, &data, ...);  // forbidden with non-zero timeout
xSemaphoreGive(semaphore);             // forbidden
```

必须检查 `higherPriorityTaskWoken`，为真时调用 `portYIELD_FROM_ISR()`，使调度器在最外层中断返回前完成切换。

## 中断优先级规则

中断优先级必须体现实时关键性，而不是图配置方便：

```text
Highest Priority
    ↑
    Timer Control   (control loop tick — highest, hard real-time)
    ↑
    DMA             (data throughput, buffer management)
    ↑
    SPI / I2C       (sensor data streaming)
    ↑
    UART            (communication — lower priority than control)
    ↑
    EXTI            (user buttons, low-speed events)
    ↑
Lowest Priority
```

以飞控为例：

```text
TIM Update IRQ      priority 0 (highest — control loop tick)
IMU Data Ready IRQ  priority 1
SPI DMA IRQ          priority 2
UART IRQ             priority 3
EXTI (button)       priority 4
```

**与控制相关的中断优先级必须高于通信类中断。** 这可以避免突发 UART 数据拖延控制环。

## 共享数据规则

ISR 与任务上下文之间共享的裸全局变量必须受保护。推荐的机制（按优先顺序）：

1. **队列** —— ISR 入队，任务出队

   ```c
   // ISR
   xQueueSendFromISR(rx_queue, &byte, &woken);

   // Task
   xQueueReceive(rx_queue, &byte, portMAX_DELAY);
   ```

2. **双缓冲** —— ISR 写一块缓冲，任务读另一块

   ```c
   static uint8_t buf[2][256];
   static uint8_t active_buf = 0;
   static uint16_t index = 0;

   // ISR: fill active buffer
   buf[active_buf][index++] = byte;

   // Task: when buffer is full, swap and process
   ```

3. **事件标志 + 单一读者** —— 适用于简单状态通知

   ```c
   // ISR
   vTaskNotifyGiveFromISR(consumer_task, &woken);

   // Task
   ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
   ```

禁止 —— 无同步的非结构化共享全局变量：

```c
volatile imu_t imu_data;  // ISR writes, task reads — no synchronization

// ISR
imu_data = sensor_read();     // problematic

// Task
process(&imu_data);           // data may be partially updated
```

### UART 接收的环形缓冲

UART RX 应使用环形缓冲，而不是在 ISR 里解析：

```text
UART IRQ → Ring Buffer → UART Task → Protocol Parser
```

```c
// ISR
ringbuf_put(&uart_rx_ring, rx_byte);

// Task
uint8_t byte;
ringbuf_get(&uart_rx_ring, &byte);
// parse protocol here — in task context
```

## 定时器 ISR 规则

定时器 ISR 只应负责：

- 产生系统节拍（`osKernelGetTickCount`）
- 触发周期性事件标志
- 捕获输入捕获时间戳
- 为计时自增计数器

定时器 ISR 中禁止：

```c
void TIM_IRQHandler(void) {
    HAL_TIM_IRQHandler(&htim);

    pid_update();           // forbidden — control algorithm belongs in task
    telemetry_send();       // forbidden — communication belongs in task
    sensor_fusion_update(); // forbidden — estimation belongs in task
}
```

## ISR 设计模式

### 标志位模式 —— 单个二值事件

```c
void EXTI_IRQHandler(void) {
    data_ready = true;     // simple flag, checked by task poll
    EXTI->PR1 |= (1U << 0);
}
```

### 队列模式 —— 数据流

```c
void USART1_IRQHandler(void) {
    uint8_t byte;
    byte = (uint8_t)(USART1->DR & 0xFFU);
    BaseType_t woken = pdFALSE;
    xQueueSendFromISR(rx_queue, &byte, &woken);
    portYIELD_FROM_ISR(woken);
}
```

### 事件模式 —— 任务通知

```c
void DMA2_IRQHandler(void) {
    DMA2->IFCR |= (1U << 0);
    BaseType_t woken = pdFALSE;
    vTaskNotifyGiveFromISR(processor_task, &woken);
    portYIELD_FROM_ISR(woken);
}
```

### 环形缓冲模式 —— 带缓冲的 UART 接收

```c
void USART1_IRQHandler(void) {
    uint8_t byte = (uint8_t)(USART1->DR & 0xFFU);
    ringbuf_put(&uart_rx_ring, byte);
    USART1->SR &= ~(USART_SR_RXNE);
}
```

> **译注（原文勘误）**：`USART1->SR &= ~(USART_SR_RXNE);` 清不掉 RXNE。按 STM32 参考手册，
> RXNE 由"先读 SR、再读 DR"的序列清除（读 DR 即清），向 SR 写 0 无效；照抄会导致中断
> 反复进入。上面读 `USART1->DR` 已经完成清除，最后那一行应删掉；若使用 HAL，请走
> `HAL_UART_IRQHandler()` 由库清标志。

## 飞控专项规则

针对飞控与机器人应用：

禁止 —— 在 IMU 数据就绪 ISR 里跑 Mahony/PID：

```text
IMU IRQ → Mahony → PID → PWM  (all in ISR — forbidden)
```

必须 —— ISR 只通知控制任务：

```text
IMU IRQ → [TaskNotify]
           ↓
       Control Task (1 kHz)
           ↓
       Mahony → PID → PWM
```

采用该模式后，控制环周期由 RTOS 调度器决定，而不是由 ISR 执行时间决定。ISR 延迟会累积成控制环抖动 —— 把 ISR 保持极简，才能获得一致、可预测的控制时序。

## 校验清单

生成 ISR 代码后，逐项核对：

- [ ] ISR 有单一、清晰定义的职责
- [ ] ISR 执行时间有界且可预测
- [ ] ISR 中没有边界可变的复杂循环
- [ ] ISR 中没有协议解析
- [ ] ISR 中没有控制算法计算
- [ ] ISR 中没有 `printf` 或日志输出
- [ ] ISR 中没有 `malloc`/`free` 或堆操作
- [ ] ISR 中没有阻塞调用（HAL_Delay、轮询等待）
- [ ] 适用处已使用 RTOS 的 `FromISR` API
- [ ] 中断标志已正确清除
- [ ] 使用事件通知或队列完成 ISR→任务的交接
- [ ] ISR 职责与任务职责已分离
- [ ] ISR 中没有业务逻辑
- [ ] DMA ISR 把处理延迟到任务上下文
- [ ] 若使用 RTOS：请求唤醒任务时已调用 `portYIELD_FROM_ISR()`

## 自动修复策略

发现 ISR 违规时：

1. **识别** ISR 内的重操作（解析、数学运算、循环、阻塞调用）
2. **搬移**这些操作到专用任务上下文
3. **替换** ISR→任务的直接共享变量通信，改用队列、事件或环形缓冲
4. **替换**阻塞 API 为非阻塞或 `FromISR` 变体
5. 必要时**引入**环形缓冲来累积串口数据
6. 修改后**重新估算**最坏情况中断延迟
7. 按清单**重新校验**整个 ISR 设计
