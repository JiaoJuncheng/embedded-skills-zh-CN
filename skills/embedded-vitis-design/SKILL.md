---
name: embedded-vitis-design
description: >
  在 AMD/Xilinx Vitis 上开发或评审嵌入式固件时使用，目标平台包括
  Zynq UltraScale+ MPSoC（如 ZU4EV：A53 + R5F）与 MicroBlaze 软核，运行形态覆盖
  裸机 standalone、FreeRTOS、RT-Thread。强制实施 Vitis 专属规则：PS-PL 边界、
  缓存一致性与 DMA、GIC/AXI INTC 中断模型、AMP 与 BOOT.BIN 启动链、
  Xilinx BSP 封装边界（XStatus → error_t）、Vitis 工具链事实校验。
  用于补齐通用 MCU 技能（architecture / driver / isr / rtos）在 Zynq 上的空白。
---

# Vitis 嵌入式设计（Embedded Vitis Design）

## 目的

本技能是 `embedded-architecture` / `embedded-cstyle` / `embedded-driver-design` /
`embedded-isr-design` / `embedded-rtos-design` 的**Vitis 补充规则**。通用规则仍然有效；
当通用规则与 Vitis 现实冲突时（见"规则豁免"一节），以本技能为准。

适用范围：

| 维度 | 覆盖 |
|---|---|
| 器件 | Zynq UltraScale+ MPSoC（ZU4EV 等，A53 ×4 + R5F ×2）、MicroBlaze 软核；Zynq-7000 可参考但 GIC/A9 细节不同 |
| 运行形态 | 裸机 standalone、FreeRTOS（A53/R5 域）、RT-Thread（R5/A53） |
| 工具 | Vivado 导出 `.xsa` → Vitis platform 组件 → domain（standalone / freertos / RT-Thread）→ app 组件；XSCT 脚本；BOOT.BIN |
| 不覆盖 | Linux 应用、PetaLinux、Device Tree 驱动、Vitis HLS 内核本身 |

目标：产出**在 Zynq 上真的会跑、且能被别人接着维护**的固件，而不是"JTAG 下跑通一次"的 demo。

## 硬规则 0：一切以本机生成的 BSP 为准

Vitis 的宏名、驱动 API、中断号、内存映射**随 embeddedsw 版本与生成方式变化**
（classic 流程 vs 2023.x SDT 流程的 `xparameters.h` 宏名就有差异）。

- 写代码前先看本机生成的 `xparameters.h`、`xil_io.h`、`xil_cache.h` 与所用驱动的 `.h`
- 禁止从博客/记忆里抄 `XPAR_xxx` 宏名；正确做法是 grep 本机 `xparameters.h`
- 文档、示例里引用的宏名，若未在本机 `xparameters.h` 中核实，**必须标注"待核实"**
- TRM/UG 是参考手册，`embeddedsw` 源码是最终行为，两者不一致时以源码为准

## 平台与域的事实矩阵

| 目标 | 编译器 | 域/启动 | 备注 |
|---|---|---|---|
| A53（APU） | `aarch64-none-elf-gcc` | standalone / FreeRTOS | **不是** `arm-none-eabi-gcc`（那是 32 位） |
| R5F（RPU） | `arm-none-eabi-gcc` | standalone / FreeRTOS / RT-Thread | 32 位；TCM 是 R5 的私有高速内存，DDR 需经 PS 互连 |
| MicroBlaze | `mb-gcc` | 无 FSBL，bitstream + ELF | 中断走 AXI INTC；软核无 PS，无 DDR 时全在 BRAM/LMB |
| 构建 | Vitis 生成 CMake / XSCT | platform 组件 + app 组件 | BSP 目录是**生成物**，重生成会覆盖 |

禁止：在 CONTEXT 或文档里笼统写"用 arm-none-eabi-gcc"——必须先说明目标核。

## PS-PL 边界与项目结构映射

通用五层架构在 Vitis 上的落位：

```text
project/
├── app/                 # 应用入口、任务、状态机（你的代码）
├── module/              # 业务逻辑（不含任何 xil_/X* 调用）
├── interface/           # 抽象契约：gpio_if.h / spi_if.h / dma_if.h / can_if.h
├── bsp/                 # 板级封装：返回 error_t，包住 Xilinx 驱动实例
├── platform/
│   └── zu4ev/           # XSA、生成的 BSP、lscript.ld、Vivado 约束/构建说明
├── middleware/          # lwIP、xilffs、FreeRTOS、RT-Thread
├── docs/
└── tests/
```

规则：

- Xilinx 生成目录（`_bsp/`、`platform/export/`）**只读**——要改 BSP 配置走 Vitis
  的 BSP 设置（如改 `XIL_...` 选项后重新 Generate BSP），不要手改生成产物
- 业务适配写成独立文件放 `bsp/` 或 `platform/zu4ev/overlay/`，纳入版本管理
- `app/`、`module/` 里禁止出现 `Xil_*`、`X*Ps_*`、`XScuGic`、`XAxiDma`、
  `Xil_Out32`、`Xil_DCacheFlushRange`、`xil_printf` 以及任何 `xparameters.h` 宏
- PL 侧 IP 的地址/中断号只允许出现在 `platform/` 或 `bsp/` 的映射表里
- Vivado 硬件工程是**另一个仓库/另一个版本线**：XSA 版本必须与 Vitis 平台版本、文档
  里记录的版本一致；升级 Vivado/Vitis 必须同步重出 XSA 并重新生成 BSP

## 缓存一致性与 DMA（Zynq 第一大坑）

Zynq 上 PL 侧 master（AXI DMA、自定义 AXI master、HP 口）访问 DDR **不保证与
CPU 的 D-Cache 一致**；MicroBlaze 与 R5 同样**没有硬件一致性**。规则：

1. **任何由 DMA/PL 读写的缓冲区**，必须满足：
   - 地址按 cache line 对齐（A53 64 字节；R5 32 字节；MicroBlaze 按其 cache line，
     通常 32 字节，以 IP 配置为准），用
     `__attribute__((aligned(64)))` 或链接脚本段对齐
   - TX（CPU 写、DMA 读）：启动传输**前** `Xil_DCacheFlushRange(addr, len)`
   - RX（DMA 写、CPU 读）：启动传输**前** `Xil_DCacheInvalidateRange(addr, len)`
     （防止 CPU 脏行回写覆盖收到的数据），完成后再次 Invalidate 再读
   - 长度必须是 cache line 的整数倍，或至少 Flush/Invalidate 覆盖整个尾部行
2. **能用 MPU/MMU 把 DMA 缓冲区标成 non-cacheable 的，优先这么做**，
   少一半 flush/invalidate 的漏网 bug；但 CPU 访问该区会变慢，需在文档里记性能取舍
3. DMA 描述符（AXI DMA Scatter-Gather 的 BD 环）同样受缓存影响：**描述符内存必须
   Flush，状态回读前 Invalidate**；不用 SG 模式（Simple Transfer）时也要按上面处理
4. **禁止**假设"L2 Cache 会处理"——ZynqMP 上 CPU 与 PL 的 L2 不共享；只有走
   ACE/ACP 的一致性路径（需 Vivado 里正确配置并确认端口）才可能免 flush，
   且必须由架构师在文档里写明"已启用一致端口"，否则一律按手动维护处理
5. 裸机下 `printf`/`xil_printf` 走 UART 轮询，**不要**在中断里调用；
   `xil_printf` 不支持浮点，需要打印 `%d`/`%x` 自己换算
6. **`Xil_Assert` 不是参数校验**：Release 构建（`NDEBUG`）下断言可能被编译掉，
   指针/长度/状态校验必须写成显式 `if (x == NULL) return ERR_INVALID_PARAM;`

允许：

```c
#define DMA_BUF_LEN  256U
static uint8_t rx_buf[DMA_BUF_LEN] __attribute__((aligned(64)));
static uint8_t tx_buf[DMA_BUF_LEN] __attribute__((aligned(64)));

/* TX：CPU 填好数据 → flush → 启动 DMA */
memcpy(tx_buf, src, n);
Xil_DCacheFlushRange((UINTPTR)tx_buf, DMA_BUF_LEN);
ret = dma_send(tx_buf, DMA_BUF_LEN);

/* RX：启动前 invalidate，完成后 invalidate 再读 */
Xil_DCacheInvalidateRange((UINTPTR)rx_buf, DMA_BUF_LEN);
ret = dma_recv(rx_buf, DMA_BUF_LEN);
/* ... 等待完成事件 ... */
Xil_DCacheInvalidateRange((UINTPTR)rx_buf, DMA_BUF_LEN);
```

禁止：

```c
uint8_t rx_buf[256];                 /* 未对齐，且无 flush/invalidate */
XAxiDma_SimpleTransfer(&dma, ...);   /* 直接传栈上缓冲或未处理缓存的地址 */
```

## 中断模型：GIC（A53/R5）与 AXI INTC（MicroBlaze）

### A53 / R5（ZynqMP GIC）

Zynq UltraScale+ 用 GIC，驱动是 `xscugic.h`（`XScuGic`）；R5 侧中断经 **GIC Proxy**
接入（寄存器与 A53 视角不同，但 Xilinx 的 `XScuGic` 驱动对 R5 做了适配，具体以本机
`xscugic.c` 与 BSP 的 port 实现为准）。标准接入骨架：

```c
#include "xscugic.h"
#include "xil_exception.h"

static XScuGic gic;

static void uart_isr(void *ref)
{
    XUartPs *uart = (XUartPs *)ref;
    /* Xilinx 驱动的 ISR 自己清状态；不要手写 SR 清零 */
    while (XUartPs_IsReceiveData(uart->Config.BaseAddress)) {
        uint8_t b = (uint8_t)XUartPs_ReadReg(uart->Config.BaseAddress, XUARTPS_FIFO_OFFSET);
        ringbuf_put(&uart_rx_ring, b);   /* 有界环形缓冲，仅此而已 */
    }
}

error_t gic_attach(uint16_t irq_id, Xil_ExceptionHandler handler, void *ref)
{
    XScuGic_Config *cfg = XScuGic_LookupConfig(XPAR_SCUGIC_0_DEVICE_ID);
    if (cfg == NULL) {
        return ERR_NOT_INITIALIZED;
    }
    if (XScuGic_CfgInitialize(&gic, cfg, cfg->CpuBaseAddress) != XST_SUCCESS) {
        return ERR_BUSY;
    }

    Xil_ExceptionInit();
    Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_IRQ_INT,
                                 (Xil_ExceptionHandler)XScuGic_InterruptHandler,
                                 &gic);
    XScuGic_Connect(&gic, irq_id, handler, ref);
    XScuGic_SetPriorityTriggerType(&gic, irq_id, 0xA0U, 0x3U); /* 高字节优先级/低字节触发类型 */
    XScuGic_Enable(&gic, irq_id);
    Xil_ExceptionEnable();
    return ERR_OK;
}
```

规则：

- 中断号、`XPAR_SCUGIC_*`、`XPAR_*_INTR` 等宏**一律先 grep 本机 `xparameters.h`**；
  SDT 流程下宏名与 classic 不同，示例中的名字只是占位
- 优先级：按 `embedded-isr-design` 的"控制 > 数据 > 通信"原则分配；GIC 优先级字段
  宽度和编码以 `xscugic_hw.h` 为准，别假设与 NVIC 相同
- 多核：A53 域和 R5 域各有一套 GIC 接入；**PL 中断（`pl_ps_irq`）路由到哪个域
  由 Vivado 的 PS 配置决定**，文档里必须写明"该 IRQ 归谁"
- ISR 职责遵守 `embedded-isr-design`：只清源、搬数据、置事件/发队列；禁止在 ISR 里
  调 `XScuGic_Connect`、打印、浮点、协议解析、找设备
- 中断标志清理由具体外设驱动负责（Xilinx 驱动通常在 `X*_InterruptHandler` 里做）；
  **不要照抄 `SR &= ~FLAG` 这种写法**——多数 Xilinx IP 的状态位是写 1 清或读清

### MicroBlaze（AXI INTC）

```c
#include "xintc.h"
#include "xil_exception.h"

static XIntc intc;

error_t intc_init(void)
{
    if (XIntc_Initialize(&intc, XPAR_INTC_0_DEVICE_ID) != XST_SUCCESS) {
        return ERR_NOT_INITIALIZED;
    }
    /* 仅连接，不使能：使能在各自模块初始化时做，避免早开中断 */
    Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                                 (Xil_ExceptionHandler)XIntc_InterruptHandler,
                                 &intc);
    XIntc_Start(&intc, XIN_REAL_MODE);
    Xil_ExceptionEnable();
    return ERR_OK;
}
```

规则：

- 每个外设的连接/使能放在该外设的 `bsp` 初始化里，不要在 `main` 里一把梭
- AXI INTC 的优先级在 IP 配置里定（多实例时可 daisy-chain），代码里无法动态改；
  因此优先级评审要回到 Vivado 工程
- MicroBlaze 若开了 I/D Cache 或 MMU，DMA 缓冲区同样按上一节处理；
  跑在 BRAM/LMB 上的小数据也要检查是否会被 PL 访问（PL 访问 BRAM 可能走不同端口）

## AMP 与启动链

ZU4EV 上常见组合：R5 跑裸机/FreeRTOS/RT-Thread（实时与诊断任务），A53 跑裸机/FreeRTOS，
或 A53 后续上 Linux。规则：

1. **启动归属**：ZynqMP 正常启动链是
   `PMU Firmware → FSBL（A53）→ ATF（若 Linux）→ 应用 ELF`；R5 的 ELF 由 FSBL
   按 `.bif` 里的 `load`/`destination_cpu=r5-0` 加载并释放复位启动
2. **一个核一个工程**：A53 域与 R5 域各自的 app 组件独立构建；`.bif` 写明各 ELF 的
   加载地址与核；BOOT.BIN 的组成（PMU FW、FSBL、bitstream、各核 ELF）必须进文档
3. **内存分区**：R5 与 A53 的 DDR 使用区间必须在链接脚本里**互不重叠**，
   在 `docs/` 有一张"内存地图"表（起止地址、大小、归属核、用途、是否 cacheable）
4. **TCM 归 R5 独占**：R5 的 TCM 不要映射给 A53/PL 使用；中断向量、栈、关键缓冲区
   放 TCM 的，要在链接脚本注释里写明
5. **R5 双核**：Vivado 里 RPU 配成 lockstep / split 决定可用核数；lockstep 下
   只有 RPU0 可用，split 下两核各有独立工程与链接脚本
6. **资源归属写在文档里**：每个外设（UART、CAN、GPIO、DMA）属于哪个域/哪个核，
   Vivado 的 MIO/EMIO 配置是唯一权威；两个核同时初始化同一个 UART = 后期随机
   丢字节的经典来源
7. **MicroBlaze 没有 FSBL**：bitstream + ELF 用 bootgen 打包或 JTAG 下载；
   若板上有 QSPI/SD 启动，镜像布局单独写进 `docs/Build.md`
8. **共享通信**（AMP）：两核间通信只用约定的共享内存区 + 软中断/消息缓冲，
   共享区大小、方向、同步原语必须写进接口文档；不要让两个域各写一套队列实现

## Xilinx BSP 封装边界

1. **错误码映射**：Xilinx 驱动返回 `XStatus`（`XST_SUCCESS`/`XST_FAILURE`），
   业务层只认 `error_t`。在 `bsp/` 适配函数里映射：

   ```c
   error_t uart_if_write(const uint8_t *data, uint32_t len)
   {
       if (data == NULL || len == 0U) return ERR_INVALID_PARAM;
       int32_t sent = XUartPs_Send(&uart_inst, (uint8_t *)data, len); /* 非阻塞，返回已写 */
       if (sent < 0) return ERR_COMMUNICATION;
       if ((uint32_t)sent != len) return ERR_BUSY;
       return ERR_OK;
   }
   ```

   禁止把 `XStatus` 直接透传到 `app/`、`module/`；更不要 `return XST_FAILURE` 当错误码
2. **驱动实例**：Xilinx 驱动实例是全局/文件私有 `static` 对象，**允许**（符合 cstyle 的
   file-private static）；但跨模块访问必须走 `bsp` 接口函数，不能 `extern XUartPs`
3. **禁止在 `bsp`/`platform` 之外出现 Xilinx 类型**：`XUartPs`、`XScuGic`、`XAxiDma`、
   `XCanPs` 等只出现在 `bsp/` 与 `platform/`
4. **初始化顺序**：`Xil_ExceptionInit` → GIC/INTC → 各外设 `LookupConfig`+`CfgInitialize`
   → 使能外设中断 → `Xil_ExceptionEnable`；每个步骤有返回值检查，失败返回 `error_t`
5. **轮询 vs 中断**：`bsp` 里给每个外设提供"阻塞轮询"和"中断+事件"两种实现时，
   在接口文档里写清楚哪些线程安全、哪些会阻塞；不要在 ISR 里调阻塞版
6. **复位与 PL**：AXI DMA / AXI 外设的复位（`XAxiDma_Reset` 等）放在 `bsp` 初始化，
   失败要返回错误而不是 `while(1)` 等
7. **自定义 AXI IP 的寄存器注释**：自建的 `_reg.h` 每个寄存器/位域必须写全四要素 ——
   **IP 手册或 PG 编号的章节来源、偏移/复位值、访问属性（RW/RO/W1C/WO）、位域含义**：

   ```c
   /* 自定义 PWM IP -> CTRL — 偏移 0x10，复位值 0x0000_0000，RW
    * 见 <IP 名> 产品指南（PGxxx）寄存器章节 / 本仓库 docs/ip_pwm.md */
   #define PWM_CTRL_EN     (0x01U << 0) /**< [0] EN：0=停止输出，1=使能 */
   #define PWM_CTRL_POL    (0x01U << 1) /**< [1] POL：输出极性，0=高有效，1=低有效 */
   ```

   Xilinx 生成的 BSP 头文件（`xuartps_hw.h`、`xaxidma_hw.h` 等）**只读**，不要求也不允许补注释；
   本细则只针对自建寄存器头文件。适配函数与 ISR 的注释按 `embedded-cstyle` 的注释规则执行，
   并额外注明**"调用前缓冲区是否必须已 Flush、是否要求对齐、可否在 ISR 上下文调用、对应哪个核"**

## 规则豁免（通用技能在 Vitis 上的例外）

以下通用规则在 Vitis 上**必须写成例外**，否则 review 永远过不了：

| 通用规则 | Vitis 现实 | 处理 |
|---|---|---|
| `embedded-cstyle`：禁止 `malloc`/`free` | lwIP、xilffs、FreeRTOS heap 必然动态分配 | 改为"`app/`、`module/`、`bsp/` 手工代码禁止动态分配；`middleware/` 与生成 BSP 豁免，但需在文档登记堆来源与大小" |
| `embedded-driver-design`：驱动内不许阻塞/RTOS 调用 | Xilinx 驱动内部会轮询等待、部分驱动依赖 BSP 的 sleep/timer | 只约束**你写的** `bsp`/`module` 代码；Xilinx 生成驱动视为 `platform` 层，豁免 |
| `embedded-architecture`：`platform/` 只放厂商代码 | Vitis BSP 目录是生成物 | `platform/<soc>/` 放 XSA + 生成的 BSP（只读）+ `overlay/` 手写适配；业务代码仍在 `bsp/`、`module/` |
| `embedded-isr-design`：中断标志自己清 | Xilinx 驱动在 `X*_InterruptHandler` 里清 | 用驱动提供的 Handler，不要绕过它去手写寄存器清零 |

## RTOS 细则（FreeRTOS / RT-Thread）

### FreeRTOS（A53 / R5 域）

- 通用规则（一任务一职责、`vTaskDelayUntil` 定周期、单归属、看门狗）全部适用
- **中断优先级阈值**：调用 `FromISR` API 的中断，其 GIC 优先级数值必须大于
  `configMAX_API_CALL_INTERRUPT_PRIORITY` 对应的阈值（具体编码看所用 Xilinx
  FreeRTOS port 的 `port.c`/`portmacro.h`，不同版本有差异）；越界会导致
  `configASSERT` 失败或调度器状态损坏
- **GIC 接入方式随 BSP 版本变化**：有的版本提供 `xPortInstallInterruptHandler`
  之类的钩子（FreeRTOS 自己管 GIC），有的要求先用 `XScuGic_Connect` 再启用。
  以所用 BSP 的 `freertos` 示例工程为准，别混用两种写法
- `FromISR` 中只允许 `xQueueSendFromISR` / `vTaskNotifyGiveFromISR` /
  `xSemaphoreGiveFromISR` + `portYIELD_FROM_ISR`；禁止 `xQueueSend`、`printf`、
  `Xil_DCacheFlushRange` 以外的重活（flush 也建议挪到任务里，DMA 启动前做）
- 任务栈大小要实测（`uxTaskGetStackHighWaterMark`），R5 的 TCM 栈尤其容易溢出

### RT-Thread（R5 / A53）

- **不是 CMSIS-RTOS2**：`embedded-rtos-design` 里的 `osDelayUntil(tick, 1)`、
  `osMessageQueuePut` 等示例**不能照抄**，换成 RT-Thread API：
  `rt_thread_delay_until(&tick, inc)`、`rt_mq_send`/`rt_mq_recv`、`rt_sem_release`、
  `rt_event_send`
- ISR 内必须 `rt_interrupt_enter()` / `rt_interrupt_leave()` 包裹，且只用
  `rt_*_isr` 或非阻塞发送；否则调度器在中断上下文切换 = 随机 HardFault
- 中断控制器由 RT-Thread 的 `rt_hw_interrupt_*` 接管；如果 RT-Thread 的 `bsp` 里已有
  GIC/串口驱动，**不要**再初始化一遍 Xilinx `XScuGic`/`XUartPs` 实例
- RT-Thread 对 ZynqMP 的官方支持程度随版本变化，移植前先确认所用版本有对应 BSP；
  没有就按"新 BSP 移植"立项，工作量单列，不要假装能直接跑

## 文档必须补齐的 Vitis 字段

在 `embedded-documentation` 的模板基础上追加：

- `README.md`：Vivado 版本、Vitis 版本、XSA 文件与生成日期、目标板卡/器件型号
  （如 ZU4EV）、PL 时钟与复位说明
- `docs/Build.md`：使用的编译器与路径、Vitis 组件/域、构建命令（GUI 或 XSCT），
  **禁止写死本机绝对路径**
- `docs/Boot.md`（新增）：BOOT.BIN 组成表（PMU FW / FSBL / bitstream / 各核 ELF）、
  启动介质（JTAG / QSPI / SD）、各 ELF 加载地址与目标核
- `docs/Hardware.md`：在原有外设表基础上增加"归属域/核、PL 中断号、AXI 地址、
  MIO/EMIO"列；**PL 中断要写明路由到 GIC 还是 AXI INTC**
- `docs/MemoryMap.md`（新增）：DDR/OCM/TCM/BRAM 分区表、链接脚本位置、DMA 缓冲区
  是否 cacheable、对齐要求
- `docs/Dma.md`（新增）：每路 DMA 的 TX/RX 缓冲区、flush/invalidate 点、描述符位置

## 校验清单（Vitis 验收）

生成或评审代码后逐项核对：

- [ ] 文档写明器件/核/运行形态；编译器与目标核匹配（A53→aarch64，R5→arm-none-eabi，MB→mb-gcc）
- [ ] `app/`、`module/` 内无 `Xil_*`、`X*Ps_*`、`XScuGic`、`XAxiDma`、`xil_printf`、`XPAR_*` 宏
- [ ] 所有 `XPAR_*` 宏名都能在**本机生成的** `xparameters.h` 里找到
- [ ] BSP 生成目录未被手改（`git diff` 干净）；适配代码在 `bsp/` 或 `overlay/`
- [ ] 自建 `_reg.h`（含自定义 AXI IP）寄存器/位域注释齐全：手册/PG 来源、偏移与复位值、访问属性、位域含义；Xilinx 生成头文件未改动
- [ ] `bsp` 适配函数已注明：Flush/对齐前置条件、是否 ISR-safe、对应哪个核/中断
- [ ] 每个 DMA/PL 缓冲区有：对齐声明、Flush（TX）/Invalidate（RX）位置、长度对齐
- [ ] SG 描述符区有 Flush/Invalidate；Simple 模式缓冲同样已处理
- [ ] 参数校验为显式 `if` 返回 `error_t`，不依赖 `Xil_Assert` 唯一兜底
- [ ] GIC/INTC 初始化顺序正确；`Xil_ExceptionInit` + `Xil_ExceptionEnable` 已调用
- [ ] 中断号、优先级、触发类型与 Vivado PS 配置一致；PL 中断归属域已写明
- [ ] ISR 里无 `printf`/`xil_printf`、无浮点、无协议解析、无阻塞调用
- [ ] FreeRTOS：使用 `FromISR` API 的中断优先级在 `configMAX_API_CALL_INTERRUPT_PRIORITY` 允许范围内
- [ ] RT-Thread：ISR 已 `rt_interrupt_enter/leave`；未与 Xilinx 驱动重复初始化 GIC
- [ ] 各核链接脚本的 DDR 区间互不重叠；内存地图已入档
- [ ] BOOT.BIN 组成表存在；R5 ELF 的加载核/地址已写明
- [ ] `malloc`/`free` 只出现在 `middleware/` 与生成 BSP 中，且堆来源/大小已登记
- [ ] `docs/Build.md` 不含本机绝对路径；XSA/Vitis 版本已记录

若发现违规：

1. 报告违规点（文件:行号 + 属于哪条红线）
2. 说明 Zynq 上的实际后果（缓存不一致丢数据 / 中断风暴 / 启动挂死 / 两核抢外设）
3. 给出修正后的代码或配置
4. 机械性修改（宏名、对齐、flush 位置）直接改

**缓存一致性、外设归属、启动链的正确性，优先于代码风格与实现便利。**
