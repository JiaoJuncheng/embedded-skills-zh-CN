---
name: embedded-cstyle
description: >
  在生成、修改、评审或重构嵌入式固件（STM32、GD32、ESP32、FreeRTOS、裸机、驱动开发、机器人）
  的 C 代码时使用。强制执行工程级编码规范 —— 命名、类型、函数、变量、宏、头文件、内存、
  并发、错误处理与注释规范。可拦截 AI 常见错误：全局变量、魔法数字、缺失 static/const、
  volatile 滥用、忽略返回值、未判空指针、HAL 调用泄漏进业务逻辑。
---

# 嵌入式 C 编码风格（Embedded C Style）

## 目的

本技能定义嵌入式固件工程必须遵守的编码规范。

目标：

- 可读性
- 可维护性
- 可移植性
- 安全性
- 行为确定性

该风格借鉴 MISRA-C、Linux Kernel Style、AUTOSAR C 指南与 STM32 固件最佳实践 —— 面向中小型嵌入式工程的**实用落地**，而非僵硬的形式化合规。

凡是生成、修改、评审、重构 C 代码时，本技能均适用。

做取舍时的优先级：**安全 > 确定性 > 可维护性 > 可读性**。

## 接口边界规则

应用层与业务模块绝不允许直接调用 HAL API。

`app/` 与 `module/` 中禁止：

```c
HAL_GPIO_WritePin()
HAL_UART_Transmit()
HAL_SPI_Transmit()
HAL_I2C_Master_Transmit()
```

只有 `interface/` 与 `bsp/` 层可以访问厂商 HAL API。

## 命名规则

### 类型命名

格式：`typename_t`

必须：

```c
motor_t
imu_t
pid_t
uart_config_t
```

禁止：

```c
Motor
IMU
PIDStruct
UART_CONFIG
```

### 函数命名

格式：`module_action()` —— 全小写、下划线分隔。

必须：

```c
motor_init()
motor_set_speed()
imu_read()
pid_update()
```

禁止：

```c
InitMotor()
ReadIMU()
PID()
```

文件内（file-scope）内部函数必须声明为 `static`：

```c
static void motor_update(void);
```

### 宏命名

格式：`MODULE_DESCRIPTION` —— 全大写、下划线分隔。

必须：

```c
MOTOR_MAX_SPEED_RPM
UART_RX_BUFFER_SIZE
PID_DEFAULT_KP
```

禁止：

```c
MaxSpeed
bufferSize
```

## 类型规则

始终使用 `<stdint.h>` 的定宽类型。

禁止：

```c
int
short
long
unsigned
```

必须：

```c
uint8_t
uint16_t
uint32_t
int8_t
int16_t
int32_t
```

布尔量必须使用 `<stdbool.h>`：

```c
#include <stdbool.h>

bool ready;
```

禁止用这些冒充布尔：

```c
u8 flag;
uint8_t status;
```

## 变量规则

### 全局变量

裸全局变量一律禁止：

```c
int speed;  // forbidden
```

文件私有静态变量允许：

```c
static int32_t speed;  // allowed
```

跨模块访问必须经由接口函数：

```c
motor_get_speed()  // correct
```

而不是：

```c
extern int speed;  // forbidden
```

### `const` 优先

不可变数据必须加 `const`：

```c
static const uint8_t crc_table[256];
static const float pid_gains[3] = {1.0f, 0.1f, 0.05f};
```

### `volatile` 纪律

`volatile` 仅允许用在：

- ISR 共享变量
- DMA 状态变量
- 内存映射外设寄存器

```c
volatile bool uart_rx_done;  // correct
```

普通变量禁止加 `volatile`：

```c
volatile int count;  // forbidden
```

## 函数规则

### 参数校验

指针参数解引用前必须判空：

```c
if (ptr == NULL) {
    return ERR_INVALID_PARAM;
}
```

禁止：

```c
ptr->data = 1;  // no null check
```

### 返回值检查

调用方必须检查返回值：

```c
ret = uart_write(...);
if (ret != ERR_OK) {
    return ret;
}
```

禁止：

```c
uart_write(...);  // return value ignored
```

## 宏规则

### 禁止魔法数字

禁止：

```c
if (speed > 123)
```

必须：

```c
#define MOTOR_MAX_SPEED_RPM (123U)

if (speed > MOTOR_MAX_SPEED_RPM)
```

### 宏体必须加括号

禁止：

```c
#define MAX_SPEED 100 + 20
```

必须：

```c
#define MAX_SPEED (120U)
```

## 头文件规则

### Include Guard

每个头文件必须使用其中一种：

```c
#ifndef MOTOR_H
#define MOTOR_H

// ...

#endif
```

或：

```c
#pragma once
```

### 尽量减少头文件依赖

头文件中优先使用前向声明而不是 `#include`：

```c
struct motor;  // forward declaration
```

而不是：

```c
#include "a.h"
#include "b.h"
#include "c.h"
#include "d.h"
```

## 内存规则

### 禁止动态分配

禁止运行时堆分配：

```c
malloc()
calloc()
realloc()
free()
```

改用静态分配：

```c
static uint8_t rx_buffer[256];
```

这样可以避免堆碎片与不可预测的分配延迟 —— 这对实时嵌入式系统至关重要。

## 并发规则

### 临界区

被多个线程或 ISR 访问的共享资源必须保护：

```c
osMutexAcquire(mutex_id, timeout);
// ... access shared resource ...
osMutexRelease(mutex_id);
```

或：

```c
taskENTER_CRITICAL();
// ... access shared resource ...
taskEXIT_CRITICAL();
```

## 错误处理规则

### 统一错误码

使用工程统一的错误枚举，而不是魔法返回值：

```c
typedef enum {
    ERR_OK = 0,
    ERR_TIMEOUT,
    ERR_BUSY,
    ERR_INVALID_PARAM,
    ERR_NOT_INITIALIZED,
    ERR_OVERFLOW,
    ERR_UNDERFLOW,
} error_t;
```

禁止：

```c
return -1;
return -2;
return -3;
```

## 注释规则

### 总原则

- 注释写**为什么**（约束、单位、调用上下文、踩过的坑），不写**是什么**（代码已自明）
- 注释必须与代码同步：改了代码没改注释，视同违规，评审必拦
- 同一工程统一一种语言（中文或英文）；标识符、寄存器名保留英文
- 单位优先体现在名字或注释里（`timeout_ms`、`speed_rpm`）；无单位整数必须注释说明量纲

### 文件头（每个 `.c` / `.h` 必须）

```c
/**
 * @file    motor.c
 * @brief   电机控制模块 —— 速度环执行、PWM 输出与故障停机
 * @layer   module
 * @note    仅允许 control_task 上下文调用；ISR 不得调用
 *
 * SPDX-License-Identifier: MIT
 */
```

`@layer` 必须与文件所在目录一致（`app` / `module` / `interface` / `bsp` / `platform`）。

### 公共接口 Doxygen

多错误码且调用方需按码分支处理时，用 `@retval` 逐个说明（示例）：

```c
/**
 * @brief 设置电机目标转速
 *
 * @param rpm 目标转速，单位 RPM，范围 [-MOTOR_MAX_SPEED_RPM, MOTOR_MAX_SPEED_RPM]
 *
 * @retval ERR_OK             设置成功
 * @retval ERR_INVALID_PARAM  rpm 超出范围
 * @retval ERR_NOT_INITIALIZED 模块未初始化
 * @retval ERR_BUSY           故障状态下拒绝调速
 *
 * @note    非阻塞；新转速在下一个控制周期生效
 * @warning 调用前必须先调用 motor_init()
 * @see    motor_stop(), motor_is_faulted()
 */
error_t motor_set_speed(int32_t rpm);
```

要求：

- `@brief` 必须有；每个 `@param` 写清含义，有单位/范围的一定写
- 返回值必须说明成败条件，**两种写法都接受**：
  - `@return error_t ...` —— 单错误码、或错误码语义自明且调用方一般不分支时（日常首选）
  - `@retval <错误码> <含义>` —— 返回多个错误码、且调用方需要**按错误码分支处理**或容易混淆时（如 `ERR_TIMEOUT` 重试 vs `ERR_BUSY` 放弃），**按需使用，不强制逐条列全**
- 禁止只写 `@return error_t` 而不说明成功/失败条件
- 有副作用、阻塞、限制条件时加 `@note` / `@warning`；相关接口加 `@see`
- 结构体用 `@struct`，枚举每个值单独说明

简单接口示例（用 `@return` 即可）：

```c
/**
 * @brief 读取当前电机转速
 *
 * @param rpm 输出：转速，单位 RPM
 *
 * @return error_t ERR_OK 读取成功；rpm 为 NULL 时返回 ERR_INVALID_PARAM
 * @note 任务上下文调用；ISR 不可调用
 */
error_t motor_get_speed(int32_t *rpm);
```

### 内部（`static`）函数

每个 `static` 函数定义处必须有一行 `@brief`；复杂算法另在函数体内注明：前提条件、不变量、
中断上下文限制、复杂度或最坏执行时间。

### 结构体 / 枚举 / 宏 / 变量

```c
typedef struct {
    uart_if_t *uart;        /**< 所属总线接口，不得为 NULL */
    uint32_t   timeout_ms;  /**< 单次发送超时，单位 ms */
    uint8_t    tx_buf[256]; /**< 发送缓冲；仅本模块与 uart_isr 访问 */
} motor_ctx_t;

typedef enum {
    STATE_IDLE = 0, /**< 等待启动命令 */
    STATE_RUN  = 1, /**< 正常运行 */
} motor_state_t;

/** 单个控制周期时长的毫秒数，须与 osDelayUntil 周期一致 */
#define MOTOR_PERIOD_MS (1U)
```

- 与 ISR 共享的变量：注释必须写明"谁写谁读"及 `volatile` 的原因
- 宏有隐含约束（与某周期/某分频绑定）的，必须写一句"须与…保持一致"

### 并发与上下文（强制注明）

- 可被 ISR 调用的函数：注明 `@note ISR-safe`（以及必须使用哪套 FromISR/ISR 安全 API）
- 阻塞函数：注明阻塞条件与最大阻塞时间
- 非线程安全函数：注明"调用方须加锁"
- 临界区/关中断处：注释说明**保护的是哪些共享对象、为什么必须保护**

```c
/* 临界区保护：g_tx_count 与 g_tx_buf 在 uart_isr 与 telemetry_task 间共享 */
taskENTER_CRITICAL();
/* ... */
taskEXIT_CRITICAL();
```

### 寄存器头文件注释（`_reg.h`）四要素

每个寄存器、每个位域都必须带：**手册来源、偏移/复位值、访问属性、含义**。

```c
/* USART1->CR1 — 偏移 0x0C，复位值 0x0000_0000，RW
 * 见 STM32F4 参考手册 USART 寄存器章节 */
#define USART_CR1_RE (0x01U << 2) /**< [2] RE：接收使能，0=禁止，1=使能 */
```

访问属性须写明 RW / RO / WO / W1C（写 1 清）等；Xilinx 生成的 BSP 头文件只读，不在此列，
仅要求你自建的 `_reg.h` 与自定义 AXI IP 寄存器定义遵守。

### 必须写注释的场景

1. 任何寄存器写入、魔数换算（分频、波特率、延时系数）——写出计算式来源
2. 时序约束（如"必须在 50 µs 内完成，否则传感器 NAK"）
3. 临界区、关中断、内存屏障、`volatile`、缓存 Flush/Invalidate 的原因
4. workaround 与芯片勘误（写勘误编号与出处）
5. 状态机转移条件、协议字段编码（如 DLC/PCI 格式）
6. 非 SI 单位的整数量（tick、0.1 ms 计数）

### 禁止项

- 注释掉的死代码（包括 `#if 0`）—— 交由 git 管理
- 过期/与代码矛盾的注释
- 装饰性分隔线（`//********`、`//=====` 刷屏）
- 复述代码（`i++; /* i 自增 */`）
- 裸 `TODO` / `FIXME` / `HACK` —— 必须写成 `TODO(姓名或单号): 具体事项`
- 写未经核实的断言（如随口写"线程安全"）

## 校验清单

生成或评审代码后，逐项核对：

- [ ] 使用 `<stdint.h>` 类型 —— 没有裸 `int`、`short`、`long`、`unsigned`
- [ ] 布尔量使用 `<stdbool.h>`
- [ ] 内部函数声明为 `static`
- [ ] 没有未判空的指针解引用
- [ ] 没有忽略返回值
- [ ] 没有运行时 `malloc`/`free`
- [ ] 没有魔法数字 —— 常量全部为具名宏
- [ ] 宏体加括号
- [ ] 全局变量最小化；跨模块访问走函数
- [ ] 不可变数据都加 `const`
- [ ] `volatile` 仅用于 ISR/DMA/寄存器变量
- [ ] 命名遵守 `module_action`、`typename_t`、`MACRO_NAME` 约定
- [ ] 公共接口有 Doxygen 注释块（`@brief` + 每个 `@param` 带单位/范围 + 返回值说明：`@return` 或必要处 `@retval` + `@note`/`@warning`）
- [ ] 每个 `.c`/`.h` 有文件头（`@file`/`@brief`/`@layer`/SPDX），`@layer` 与目录一致
- [ ] 每个 `static` 内部函数有一行 `@brief`
- [ ] 结构体成员、枚举值、宏有注释；无单位整数注明量纲
- [ ] ISR-safe / 是否阻塞 / 线程安全性已注明；临界区注明保护对象；`volatile` 注明原因
- [ ] `_reg.h` 寄存器与位域写全四要素：手册来源、偏移/复位值、访问属性、含义
- [ ] 无注释掉的死代码、无过期注释、无裸 TODO（必须带姓名或单号）
- [ ] `app/` 与 `module/` 中没有 HAL 调用

## 自动修复策略

发现违规时：

1. **报告**违规位置（文件与行号）
2. **解释**其在嵌入式场景下的影响（安全、确定性或可移植性风险）
3. **给出**就地修正后的代码
4. 若修改是机械性的，**自动重构**
5. 注释类问题单独处理：缺失的文件头、`static` 函数 `@brief`、成员注释可**机械补齐**；
   注释与代码矛盾时，**以代码行为为准**，把可疑注释标为
   `TODO(待确认): 原注释与实现不一致`，不得自行猜测语义改写注释

修复优先级：

```
Safety > Determinism > Maintainability > Readability
```
