---
name: embedded-driver-design
description: >
  在开发或评审嵌入式固件的外设驱动（STM32、GD32、ESP32、FreeRTOS、无人机飞控、机器人）时使用。
  强制实施分层驱动架构：总线抽象、设备上下文对象、寄存器封装，并严格区分
  总线驱动、设备驱动、BSP 与业务模块。防止 HAL/寄存器访问泄漏进设备驱动，
  同时把控制算法（PID、卡尔曼滤波、姿态估计）挡在驱动代码之外。
---

# 嵌入式驱动设计（Embedded Driver Design）

## 目的

用分层架构来设计和评审嵌入式驱动。

目标：

- 跨 MCU 平台可移植
- 通过 Mock 总线接口可测试
- 通过稳定的接口契约保持可维护
- 用硬件抽象屏蔽 MCU 细节
- 总线无关 —— 设备驱动面对的是接口，不是某个外设
- 平台无关 —— 同一份驱动在 STM32、GD32 或 PC 测试桩上无需修改即可编译

驱动必须把硬件细节藏在稳定接口之后。业务逻辑绝不允许直接访问 MCU 外设。

## 分层架构

完整的驱动栈：

```text
APP
 ↓
MODULE  (business logic — estimator, controller, navigation)
 ↓
INTERFACE  (contracts only — uart_if.h, spi_if.h)
 ↓
DEVICE DRIVER  (icm42688, w25q64, bmp280)
 ↓
BUS DRIVER  (spi, i2c, uart, can)
 ↓
HAL / BSP  (vendor HAL -> platform abstraction)
 ↓
STM32 HAL / CMSIS
```

禁止的模式 —— IMU 驱动直接调 HAL：

```text
APP
 ↓
ICM42688  ← contains HAL_SPI_Transmit()
 ↓
HAL_SPI_Transmit()
```

这会把设备驱动绑死在某一个 MCU 系列上，使移植、测试与复用都变得不可能。

## 驱动分类规则

在生成驱动代码之前，先把驱动**唯一地**归入以下某一类。

### 总线驱动 —— `driver/bus/`

负责在特定 MCU 上完成总线协议事务。

示例：`SPI`、`I2C`、`UART`、`CAN`、`USB`、`ETH`

目录：`driver/bus/spi/`、`driver/bus/i2c/`

### 设备驱动 —— `driver/device/`

负责某一颗具体的外设芯片。

示例：`ICM42688`、`MPU6050`、`W25Q64`、`BMP280`、`SX1278`

目录：`driver/device/icm42688/`

### BSP 驱动 —— `bsp/`

映射到具体硬件的板级资源。

示例：`LED`、`Button`、`Buzzer`、`OLED`

目录：`bsp/`（不是 `driver/`）

不少 AI 工具会把 LED、Button 这类板级对象误放进 `driver/`。BSP 对象属于 `bsp/`，不属于 `driver/`。

### 驱动层职责边界

设备驱动**绝不允许**包含：

- PID 控制器逻辑
- 卡尔曼滤波实现
- 姿态估计算法
- 导航算法
- 应用层状态机

把驱动代码和控制算法混在一起，是 AI 生成飞控/机器人固件时常见的架构错误。IMU 驱动只负责读取并转换传感器数据；姿态估计器负责处理这些数据。二者必须分层：

```text
driver/device/imu/          ← register reads, data conversion only
module/estimator/           ← Kalman, attitude fusion
module/controller/          ← PID, control law
```

## 规定的目录结构

```text
driver/
├── bus/
│   ├── spi/
│   ├── i2c/
│   ├── uart/
│   └── can/
├── device/
│   ├── icm42688/
│   │   ├── icm42688.c
│   │   ├── icm42688.h
│   │   └── icm42688_reg.h
│   ├── w25qxx/
│   │   ├── w25qxx.c
│   │   ├── w25qxx.h
│   │   └── w25qxx_reg.h
│   └── bmp280/
└── common/
    ├── error.h
    └── types.h
```

## 总线抽象规则

**每条总线都必须暴露一个抽象接口。** 设备驱动只依赖这些接口 —— 绝不依赖厂商 HAL 类型。

SPI 总线接口：

```c
typedef struct {
    int32_t (*transfer)(const uint8_t *tx, uint8_t *rx, uint32_t len);
    int32_t (*transfer_async)(const uint8_t *tx, uint8_t *rx, uint32_t len,
                              void (*callback)(int32_t status));
} spi_if_t;
```

I2C 总线接口：

```c
typedef struct {
    int32_t (*write)(uint8_t addr, const uint8_t *data, uint32_t len);
    int32_t (*read)(uint8_t addr, uint8_t *data, uint32_t len);
    int32_t (*write_read)(uint8_t addr, const uint8_t *cmd, uint32_t cmd_len,
                          uint8_t *rx, uint32_t rx_len);
} i2c_if_t;
```

设备驱动只能通过 `spi_if_t` 或 `i2c_if_t` 访问总线，绝不可直接操作 `SPI_HandleTypeDef` 或 `HAL_SPI_Transmit()`。

任何设备驱动中都禁止：

```c
SPI_HandleTypeDef hspi1;       // forbidden — MCU-specific type
HAL_SPI_Transmit(&hspi1, ...); // forbidden — vendor HAL API
```

必须 —— 始终经由总线接口：

```c
spi->transfer(tx, rx, len);    // correct
```

## 设备上下文规则

驱动状态必须存放在设备上下文结构体中，而不是全局变量里。

禁止 —— 全局设备状态：

```c
static float gyro_x;
static float gyro_y;
static uint8_t initialized;  // forbidden
```

必须 —— 设备上下文：

```c
typedef struct {
    spi_if_t      *spi;
    float          gyro[3];
    float          accel[3];
    uint8_t        initialized;
    uint32_t       timeout_ms;
} icm42688_t;
```

所有状态都属于设备对象。这样才能在同一总线的不同通道上挂载多个同类设备实例。

## 初始化规则

统一初始化接口 —— 所有设备驱动必须遵循该签名：

```c
error_t xxx_init(xxx_t *dev);
```

示例：

```c
error_t icm42688_init(icm42688_t *imu);
```

禁止：

```c
void imu_init(void);  // hidden global state — cannot determine which instance
```

## 寄存器封装规则

寄存器地址与位域定义必须集中放在 `_reg.h` 头文件中。

禁止 —— 魔法寄存器地址散落在驱动代码里：

```c
spi_write(0x1A, 0x80);   // what is 0x1A? what is 0x80?
```

必须 —— 具名寄存器常量：

```c
// icm42688_reg.h
#define ICM42688_REG_PWR_MGMT0    (0x4EU)
#define ICM42688_BIT_TEMP_EN      (0x01U << 4)

// icm42688.c
ret = icm42688_write_reg(imu, ICM42688_REG_PWR_MGMT0, ICM42688_BIT_TEMP_EN);
```

## 同步与 DMA 规则

设备驱动不得感知 DMA 流、DMA 通道或 IRQ 编号 —— 这些属于总线驱动层。

总线接口同时暴露同步与异步传输函数：

```c
spi->transfer(tx, rx, len);           // synchronous — blocks until done
spi->transfer_async(tx, rx, len, cb); // asynchronous — callback on completion
```

设备驱动只选择使用哪种模式，不直接配置 DMA 硬件。

设备驱动中禁止：

```c
DMA_HandleTypeDef hdma_spi1_tx;  // forbidden — DMA is a bus-layer concern
__HAL_DMA_ENABLE(...);           // forbidden
```

## RTOS 隔离规则

设备驱动必须与 RTOS 无关，不得调用：

```c
osDelay();          // forbidden — introduces RTOS dependency
vTaskDelay();       // forbidden
osMutexAcquire();   // forbidden
```

设备驱动也不能忙等：

```c
while (!(reg & BIT_READY));  // forbidden — spin-wait blocks the entire system
```

应改用超时、回调或事件机制：

```c
ret = spi->transfer(tx, rx, len);
if (ret == ERR_TIMEOUT) {
    // handle timeout — caller decides retry or recovery
}
```

RTOS 相关事务（阻塞、让出 CPU、互斥保护）由设备驱动**上层**负责 —— 若多个任务共享同一设备，由 module 或 app 层协调访问。

## 错误处理规则

所有驱动必须使用统一的错误码类型：

```c
typedef enum {
    ERR_OK = 0,
    ERR_TIMEOUT,
    ERR_BUSY,
    ERR_INVALID_PARAM,
    ERR_NOT_READY,
    ERR_COMMUNICATION,
} error_t;
```

禁止：

```c
return -1;  // meaningless — what failed?
return -2;
return -3;
```

## Mock 测试规则

每个总线接口都必须可 Mock。总线抽象（`spi_if_t`、`i2c_if_t`）的设计天然支持这一点 —— 同一个接口既可指向真实硬件，也可指向测试桩：

```c
// real hardware
spi_if_t spi = { .transfer = stm32_spi_transfer };

// test mock
spi_if_t mock_spi = { .transfer = mock_spi_transfer };
```

这样可以不依赖任何 MCU 硬件，直接在 PC 上测试设备驱动：

- 面向宿主机编译（x86/ARM64）
- 注入返回已知数据模式的 `mock_spi`
- 校验寄存器操作序列与数据换算逻辑

## 校验清单

生成驱动代码后，逐项核对：

- [ ] 设备驱动中没有 HAL API 调用
- [ ] 设备驱动中没有 MCU 专属类型
- [ ] 设备驱动依赖总线接口，而非 MCU 总线外设
- [ ] 没有魔法寄存器地址 —— 全部收在 `_reg.h`
- [ ] 寄存器位域用具名常量
- [ ] 设备状态放在上下文结构体中，而非全局变量
- [ ] 没有全局 `static` 设备状态
- [ ] 初始化接口符合 `error_t xxx_init(xxx_t *dev)` 模式
- [ ] 错误码有类型（`error_t`），不是魔法 `-1`/`-2`
- [ ] 设备驱动内没有 DMA 配置
- [ ] 设备驱动内没有 IRQ 编号
- [ ] 驱动代码中没有 RTOS 调用（`osDelay`、`vTaskDelay`、互斥量）
- [ ] 没有忙等循环
- [ ] 总线接口支持注入 Mock 以便测试
- [ ] 驱动内没有 PID、卡尔曼或控制算法逻辑

## 自动修复策略

发现违规时：

1. **识别**设备驱动中泄漏进来的 HAL 或寄存器访问
2. **抽出**总线操作，封装为 `spi_if_t` / `i2c_if_t` 接口
3. **迁移**寄存器常量到独立的 `_reg.h` 头文件
4. **封装**全局设备状态到上下文结构体
5. **替换**魔法错误码为 `error_t` 枚举值
6. **移除**设备层的 DMA/IRQ/RTOS 依赖
7. **分离**控制算法到 `module/` —— 驱动负责读数据，模块负责处理数据
