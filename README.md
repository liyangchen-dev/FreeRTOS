# FreeRTOS 学习记录（STM32F103）

基于 STM32F103 + CubeMX + HAL + FreeRTOS（CMSIS-RTOS v2）的递进式练习，按「任务 → 队列 → 信号量」三个实验逐步理解实时操作系统的核心机制。

## 三个实验

### freeRTOS_test1 —— 多任务创建与调度

- 创建两个任务：
  - `LEDTask`：每 2 秒翻转一次 LED
  - `UsartTask`：每 1 秒通过 USART1 打印一次 `Hello World!`
- 验证任务独立运行、`osDelay` 让出 CPU、优先级调度
- 任务优先级：`LEDTask` 为 Normal，`UsartTask` 为 Low

### freeRTOS_test2 —— 消息队列

- 在 test1 基础上增加消息队列 `myQueue01`
- `osMessageQueueNew(16, sizeof(uint32_t))`：深度 16、元素为 32 位整型
- 用于练习任务间数据传递，避免共享变量直接访问

### freeRTOS_test3 —— 二值信号量

- 在 test2 基础上增加二值信号量 `myBinarySem01`
- `osSemaphoreNew(1, 0)`：最大计数 1、初始为 0
- 用于练习任务同步（如中断通知任务）

## 软件结构

```
freeRTOS_test1/   Core/Src/main.c       HAL 初始化、时钟、外设
                  Core/Src/freertos.c   任务创建与任务函数
                  Core/Inc/FreeRTOSConfig.h
                  MDK-ARM/*.uvprojx     Keil 工程
freeRTOS_test2/   同上，增加消息队列
freeRTOS_test3/   同上，增加二值信号量
```

## 关键技术点

- CMSIS-RTOS v2 接口：`osThreadNew` / `osDelay` / `osMessageQueueNew` / `osSemaphoreNew`
- 任务栈大小统一 128 × 4 字节
- 使用 CubeMX 配置 FreeRTOS 组件，再在 `freertos.c` 的 USER CODE 区补业务逻辑
- HAL 库驱动 GPIO 与 USART

## 编译与烧录

三个工程相互独立，分别用 Keil MDK 5 打开对应目录下的 `.uvprojx`：

- `freeRTOS_test1/MDK-ARM/freeRTOS_test1.uvprojx`
- `freeRTOS_test2/MDK-ARM/freeRTOS_test2.uvprojx`
- `freeRTOS_test3/MDK-ARM/freeRTOS_test3.uvprojx`

目标芯片：STM32F103ZE，串口波特率 115200。

## 说明

- 本项目为 FreeRTOS 学习阶段的练习工程，重点在理解任务、队列、信号量的基本用法
- test2 / test3 的任务函数保留了框架代码，队列与信号量的收发逻辑可按需补充
