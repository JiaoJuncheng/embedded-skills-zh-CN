---
name: embedded-architecture
description: >
  在新建嵌入式固件工程、新增模块、重构固件、评审架构或生成工程目录结构时使用。
  强制实施架构规则，产出可维护、可移植、可测试、与硬件无关的固件，
  适用于 STM32、GD32、ESP32、RP2040、NXP、Nordic 等 MCU 平台。
  覆盖工程结构、依赖管理、模块边界、平台抽象与架构校验。
---

# 嵌入式架构（Embedded Architecture）

## 目的

定义嵌入式固件工程必须遵守的架构规则。

目标是生成**可维护、可移植、可测试、与硬件无关**的固件，适配 STM32、GD32、ESP32、RP2040、NXP、Nordic 等 MCU 平台。

本技能关注：

- 工程结构
- 依赖管理
- 模块边界
- 平台抽象
- 代码归属（code ownership）
- 架构校验

## 架构原则

生成的固件必须遵循：

1. 单一职责
2. 低耦合
3. 高内聚
4. 显式接口
5. 硬件抽象
6. 平台可移植
7. 可测试
8. 行为确定性

应用层绝不允许直接依赖 MCU 厂商库。

业务逻辑必须独立于 STM32 HAL、CMSIS、FreeRTOS 内部实现以及外设寄存器。

## 规定的工程结构

固件工程必须采用以下目录布局：

```text
project/
├── app/
├── module/
├── interface/
├── bsp/
├── platform/
├── middleware/
├── docs/
├── tools/
└── tests/
```

### `app/` —— 应用入口层

包含：

- 状态机
- 应用流程编排
- 系统启动流程
- 任务创建

不得包含：

- 寄存器访问
- HAL 调用
- 外设驱动

### `module/` —— 业务逻辑层

示例：`motor/`、`imu/`、`control/`、`telemetry/`、`navigation/`、`power/`

模块只能依赖 `interface/`。

模块不得直接访问：HAL、CMSIS、GPIO 寄存器、UART 寄存器、SPI 寄存器。

### `interface/` —— 硬件抽象契约

示例：`gpio_if.h`、`uart_if.h`、`spi_if.h`、`pwm_if.h`、`timer_if.h`

只定义接口契约，不得包含实现。

### `bsp/` —— 板级实现

示例：`led`、`button`、`buzzer`、`oled`、`imu_board`

负责把接口映射到具体硬件。可以使用 platform 层。

### `platform/` —— 厂商相关代码

```text
platform/
└── stm32f407/
    ├── core/
    ├── hal/
    ├── cmsis/
    ├── startup/
    └── linker/
```

包含：CubeMX 生成代码、HAL 驱动、CMSIS、启动文件、链接脚本。

绝不允许包含业务逻辑。

### `middleware/` —— 第三方中间件

示例：`freertos/`、`lwip/`、`fatfs/`、`usb/`

应与应用逻辑保持隔离。

## 依赖规则

允许的依赖方向（只能自上而下）：

```text
APP → MODULE → INTERFACE → BSP → PLATFORM
```

禁止：

- `APP → HAL`
- `APP → STM32_GPIO / STM32_UART`
- `MODULE → HAL`
- `MODULE → Register Access`
- `MODULE → CMSIS`
- `MODULE → FreeRTOS Internal APIs`
- `PLATFORM → MODULE`
- `PLATFORM → APP`
- `BSP → APP`

依赖必须始终向下指向。禁止循环依赖。

## 平台隔离规则

所有 MCU 厂商文件都必须放在 `platform/<target>/` 之内：

```text
platform/stm32f407/
platform/stm32h743/
platform/gd32f450/
platform/esp32s3/
```

绝不要把生成的厂商代码放在工程根目录。

工程根目录禁止出现：`/Core`、`/Drivers` —— 应迁入 platform 目录。

## 接口规则

每个硬件服务都必须暴露一个接口。

示例：

```c
typedef struct {
    int32_t (*write)(const uint8_t *data, uint32_t len);
    int32_t (*read)(uint8_t *data, uint32_t len);
} uart_if_t;
```

模块只与接口交互。模块不得知道：UART 实例号、GPIO 端口、DMA 通道、MCU 系列。

## 模块规则

每个模块应只承担一项职责。

好的：`motor`、`imu`、`control`、`telemetry`、`storage`

不好的：`system_manager`、`all_in_one`、`utility`、`misc`

避免"上帝模块"（god-module）。

## RTOS 分离

RTOS 任务创建属于 `app/`；业务逻辑属于 `module/`。

反例 —— 任务函数里把传感器读取、控制算法、日志、通信全部揉在一起。

正例 —— 任务调用模块 API，模块 API 调接口，接口调驱动：

```text
TASK → MODULE API → INTERFACE → DRIVER
```

## 架构校验清单

接受生成代码前，逐项核对：

- [ ] 工程遵循规定的目录布局
- [ ] `app/` 中没有使用 HAL
- [ ] `module/` 中没有使用 HAL
- [ ] `platform/` 之外没有寄存器访问
- [ ] `platform/` 之外没有 CubeMX 代码
- [ ] 所有外设都通过接口抽象
- [ ] 没有循环依赖
- [ ] BSP 中没有业务逻辑
- [ ] platform 中没有业务逻辑
- [ ] 模块职责单一
- [ ] 接口文件中只有声明
- [ ] 依赖方向正确

若发现违规：

1. 报告违规点
2. 解释它为什么有害
3. 给出修正后的架构方案
4. 按此重构生成的代码

**架构正确性优先于实现便利性。**
