# 测试记录

> 唯一回答：怎么证明它工作？
> 更新时机：进行正式、可复现的验证时。

## TEST-20260906-01：开发工具链可用性

- 目标：确认 M0 计划采用的命令行工具可执行。
- 环境：Windows PowerShell，STM32CubeCLT 1.22.0。
- 方法：查询工具路径并执行版本命令。
- 实际结果：
  - Git 2.54.0.windows.1
  - STM32CubeMX 6.11.1
  - CMake 4.3.1
  - Ninja 1.13.2
  - GNU Arm GCC 14.3.1
  - GNU assembler 2.44.0.20250616
  - GNU ld 2.44.0.20250616
  - 找到 STM32CubeProgrammer CLI 和 ST-LINK GDB Server
- 结论：通过。
- 边界：本测试只证明工具可启动，不证明任何固件能够编译或运行。

## TEST-20260906-02：Git 仓库初始化

- 目标：确认仓库建立在指定目录且初始分支正确。
- 方法：执行 `git rev-parse --show-toplevel`、`git branch --show-current` 和 `git status --short --branch`。
- 预期：仓库根目录为 `STM32F407_Industrial_Platform`，分支为 `main`，尚无提交。
- 实际结果：与预期一致。
- 结论：通过。

## TEST-20260906-03：Git 忽略规则

- 目标：确认构建产物被忽略，工程输入不被误忽略。
- 方法：使用 `git check-ignore -v --no-index` 检查示例路径。
- 实际结果：
  - `build/probe.txt` 命中 `/build/`。
  - `cmake-build-debug/probe.txt` 命中 `/cmake-build-*/`。
  - `firmware.elf` 命中 `*.elf`。
- `Core/Src/main.c`、`Project.ioc` 和 `CMakeLists.txt` 未命中忽略规则。
- 结论：通过。

## TEST-20260906-04：GitHub 远程同步

- 目标：证明第一次稳定提交已存在于 GitHub 远程 `main`。
- 方法：比较本地 `HEAD`、本地远程跟踪引用 `origin/main`，并使用 `git ls-remote --heads origin main` 直接查询 GitHub。
- 预期：三者指向同一完整提交哈希。
- 实际结果：三者均指向 `8bc8d98f36bf73577daaf4e3d70656f15b18b5db`。
- 结论：通过。
- 边界：Git 引用查询不能证明仓库可见性；Private 属性由 GitHub 仓库设置确认。

## TEST-20260908-01：M1 硬件配置输入核对

- 目标：在生成 CubeMX 工程前确认 MCU、时钟、LED、UART、SWD 和供电配置。
- 方法：交叉检查开发板原理图、引脚分配图、厂商资料、STM32F407 数据手册及用户确认的实物连接。
- 实际结果：
  - 目标 MCU 为 STM32F407VGT6，LQFP-100。
  - HSE 为 8 MHz，LSE 为 32.768 kHz。
  - PB2/BOOT1 经 LED 和限流电阻接地，高电平点亮，并有 10 kΩ 下拉。
  - PD5/PD6 分别支持 USART2_TX/USART2_RX。
  - ST-LINK V2 使用 SWD，并连接 NRST。
  - 板端使用降压后的稳定 5 V 输入，不直接接入 12 V。
- 结论：通过，可作为 CubeMX 配置输入。
- 边界：本次只完成文档与连接信息核对，尚未证明时钟、GPIO、UART、下载或复位在实物上工作。

## TEST-20260915-01：CubeMX 最小裸机工程配置核对

- 目标：确认实际生成的 CubeMX 工程仍然符合已经确认的 M1 硬件基线。
- 方法：检查 .ioc、生成的 GPIO、USART 和时钟相关配置。
- 实际结果：
  - 目标器件为 STM32F407VGT6，LQFP-100。
  - HSE 配置值为 8 MHz。
  - PLL 使用 HSE 作为输入，SYSCLK/HCLK 为 168 MHz。
  - APB1 为 42 MHz，APB2 为 84 MHz。
  - PB2 配置为 GPIO 输出，标签为 USER_LED。
  - PD5/PD6 分别配置为 USART2_TX/USART2_RX。
  - USART2 配置为 115200、8 数据位、1 停止位、无校验、收发模式。
- 结论：通过，当前生成工程与 M1 已确认硬件输入一致。
- 边界：本测试只验证生成配置和源码内容，不证明这些配置已经在实物硬件上正确工作。

## TEST-20260915-02：M1 CMake + Ninja + GCC 构建基线
- 目标：证明 CubeMX 生成的 STM32F407VGT6 裸机工程可以通过项目规定的命令行工具链完整构建。
- 环境：Windows PowerShell，STM32CubeCLT 1.22.0，GNU Arm Toolchain，CMake，Ninja。
- 方法：使用 CMake Debug preset 配置工程，并通过 Ninja 详细构建输出检查 C 源码、启动汇编、链接和固件产物生成过程。
- 实际结果：
  - CMake 能够正确使用项目 CMake 配置。
  - Ninja 能够启动并执行完整构建任务。
  - arm-none-eabi-gcc 能够完成 STM32F407xx HAL 工程源码编译。
  - 工程能够成功完成链接。
  - 成功生成 STM32F407_Industrial_Platform.elf。
  - 成功生成对应 .hex 和 .bin 固件产物。
  - build/ 被 Git 忽略，不进入源码版本历史。
- 结论：通过。当前工程已经达到“可构建”状态。
- 边界：本测试只能证明源代码和构建系统能够产生固件映像，不证明固件已成功下载，也不证明系统时钟、LED、USART2 或其他外设已经在目标板上正常工作。

## TEST-20260917-01：PB2 LED 心跳板级验证

- 目标：证明当前 STM32F407VGT6 裸机固件能够成功下载、启动，并在真实硬件上驱动 PB2 USER_LED 周期翻转。
- 环境：STM32F407VGT6 开发板，ST-LINK V2，当前 `feature/m1-bare-metal-baseline` 分支，CMake + Ninja + GNU Arm GCC。
- 方法：
  - 在 CubeMX 保留区域中加入 PB2 LED 最小心跳逻辑。
  - 使用 `cmake --build --preset Debug` 构建固件。
  - 使用 ST-LINK 将固件下载到目标板。
  - 观察 PB2 USER_LED 是否按照程序设定每 500 ms 翻转一次。
  - 连续执行 3 次 NRST，检查程序是否能够恢复正常运行。
- 实际结果：
  - 固件构建成功。
  - 固件成功下载到 STM32F407VGT6。
  - PB2 USER_LED 能够按照设定的 500 ms 延时周期稳定翻转。
  - 连续 3 次 NRST 后，LED 心跳均能够重新正常运行。
- 结论：通过。当前固件已经证明能够在目标 STM32F407VGT6 上启动运行，PB2 GPIO 输出链路和 HAL 基础时基可以支持当前最小心跳功能。
- 边界：
  - 500 ms 为软件设定延时值，未使用示波器或逻辑分析仪测量实际翻转时间，因此不能证明其精确时序。
  - 本测试只证明 PB2 相关 GPIO 输出路径有效，不代表其他 GPIO 配置全部通过验证。

## TEST-20260917-02：USART2 TX 板级验证

- 目标：证明当前裸机固件能够通过 USART2 从 STM32F407VGT6 向 PC 稳定发送调试信息。
- 环境：STM32F407VGT6 开发板，3.3 V USB-TTL，PC 串口终端，USART2 配置为 115200、8N1、无硬件流控。
- 方法：
  - USART2_TX 使用 PD5。
  - 开发板 PD5/TX 连接 USB-TTL RX，双方 GND 共地。
  - 在 `MX_USART2_UART_Init()` 完成后，通过 `HAL_UART_Transmit()` 阻塞发送一次 `USART2 TX OK\r\n`。
  - PC 串口终端配置为 115200 8N1、无流控。
  - 连续执行 3 次 NRST，检查每次复位后是否均能收到启动信息，同时观察 PB2 heartbeat 是否继续正常运行。
- 实际结果：
  - PC 串口终端成功收到 `USART2 TX OK`。
  - 连续 3 次 NRST 后，每次均能够重新收到启动字符串。
  - USART2 TX 工作期间 PB2 LED heartbeat 保持正常。
- 结论：通过。USART2 TX、PD5 输出、USB-TTL 和 PC 串口终端组成的发送链路已经通过真实硬件验证。
- 边界：
  - 本次只验证 USART2 TX。
  - USART2 RX 尚未进行实际接收测试，因此不能宣称 USART2 双向通信已经验证。

## TEST-20260917-03：复位与断电重启稳定性验证

- 目标：验证当前裸机基线在 NRST 和完全断电重新上电后能够重复恢复到正常运行状态。
- 方法：
  - 在 LED heartbeat 和 USART2 TX 均已验证的固件上连续执行 3 次 NRST。
  - 完全断开开发板供电并重新上电，共执行 3 次。
  - 每次启动后同时检查 PB2 LED heartbeat 和 USART2 TX 启动信息。
- 预期：
  - 每次复位或重新上电后程序均能够重新启动。
  - PB2 heartbeat 恢复正常。
  - USART2 TX 能重新发送启动信息。
- 实际结果：
  - NRST 连续 3 次均正常恢复运行。
  - 完全断电重新上电连续 3 次均正常恢复运行。
  - 每次启动后 PB2 heartbeat 和 USART2 TX 均正常。
- 结论：通过。当前 M1 裸机固件已经具备基本的可重复启动和可观测运行能力。
- 边界：本测试只验证当前短周期人工复位和断电重启场景，不代表已经完成长时间运行、异常恢复或可靠性测试。

## TEST-20260920-01：FreeRTOS 单任务调度基线验证

- 目标：验证 FreeRTOS 能够在 STM32F407VGT6 上正常启动 scheduler 并运行最小 HeartbeatTask。
- 配置：
  - CMSIS-RTOS2
  - FreeRTOS Tick：1000 Hz
  - HAL Timebase：TIM6
  - HeartbeatTask：osPriorityNormal，Stack 128 Words
- 方法：
  - HeartbeatTask 周期翻转 PB2 USER_LED。
  - 使用 `osDelay(500U)` 阻塞任务。
  - USART2 在 scheduler 启动前发送一次 `USART2 TX OK`。
- 实际结果：
  - CMake/Ninja 构建成功。
  - ELF/HEX/BIN 均生成。
  - 固件成功烧录。
  - 上电/复位后 USART2 启动信息正常。
  - HeartbeatTask 能持续运行，PB2 LED 按设定约 500 ms 翻转。
  - NRST ×3 通过。
  - 完全断电重新上电 ×3 通过。
- 结论：通过。FreeRTOS scheduler、单用户任务运行及阻塞延时路径已在真实硬件上验证。
- 边界：
  - 尚未验证两个用户任务之间的调度。
  - 尚未验证任务优先级、抢占、同步与通信。
  - 500 ms 为软件设定值，未进行精密时序测量。

## TEST-20260920-02：FreeRTOS 双用户任务调度基线验证

- 目标：验证两个同优先级 FreeRTOS 用户任务能够在 STM32F407VGT6 上稳定共存运行。
- 配置：
  - HeartbeatTask：osPriorityNormal，使用 `osDelay(500U)`。
  - UARTTask：osPriorityNormal，使用 `osDelay(1000U)`。
  - FreeRTOS Tick：1000 Hz。
  - HAL Timebase：TIM6。
- 方法：
  - HeartbeatTask 周期翻转 PB2 USER_LED。
  - UARTTask 周期通过 USART2 发送测试字符串。
  - 同时观察 LED 与串口输出。
  - 连续执行 3 次 NRST。
  - 连续执行 3 次完全断电重新上电。
- 实际结果：
  - LED heartbeat 持续正常。
  - UART 周期输出持续正常。
  - 两个用户任务能够同时长期运行。
  - NRST ×3 均正常恢复。
  - Power-cycle ×3 均正常恢复。
- 结论：通过。两个同优先级用户任务已在真实硬件上完成稳定运行验证，FreeRTOS 基本多任务调度能力成立。
- 边界：
  - 尚未单独验证不同优先级之间的抢占行为。
  - 尚未验证时间片轮转的精确切换时刻。
  - 尚未验证任务间同步、通信和共享资源竞争。

### TEST-20260922-01 — FreeRTOS 不同优先级抢占验证

- 目标：验证 FreeRTOS 抢占式调度：当低优先级任务持续运行且不主动阻塞或让出 CPU 时，高优先级任务从 Blocked 状态恢复为 Ready 后能够抢占低优先级任务运行。
- 配置：
  - HeartbeatTask：osPriorityNormal，无 `osDelay()`、`osThreadYield()`和其他主动阻塞操作。
  - UARTTask：osPriorityAboveNorma，每轮使用 `osDelay(1000U)`。
  - `low_counter`：volatile uint32_t。
- 方法：
  - HeartbeatTask：持续执行 `low_counter++`。
  - UARTTask：周期打印 `low_counter`和`USART2 TX OK`，同时翻转 USER_LED。
  - `low_counter`：HeartbeatTask 写入后 UARTTask 读取。
  - 连续执行 3 次 NRST。
  - 连续执行 3 次完全断电重新上电。
- 实际结果：
  - 连续运行时 UARTTask 能够稳定周期执行，LED 正常翻转，UART 正常输出。
  - 部分串口数据：
      ```text
      USART2 TX OK  low_counter = 234449906
      USART2 TX OK  low_counter = 251196147
      USART2 TX OK  low_counter = 267942352
      USART2 TX OK  low_counter = 284688672
      USART2 TX OK  low_counter = 301434957
      USART2 TX OK  low_counter = 318181206
      USART2 TX OK  low_counter = 334927430
      USART2 TX OK  low_counter = 351673758
      ```
      相邻采样之间 `low_counter` 大约增加 1674 万，表明 UARTTask 处于 Blocked 状态时 HeartbeatTask 持续获得 CPU 运行。
  - 两个用户任务能够同时长期运行。
  - NRST ×3 均正常恢复。
  - 复位后的典型输出：
      ```text
      USART2 TX OK  low_counter = 0
      USART2 TX OK  low_counter = 16741181
      USART2 TX OK  low_counter = 33488882
      USART2 TX OK  low_counter = 50236544
      ```
  - Power-cycle ×3 均正常恢复。
- 结论：通过，不同优先级的两个任务持续运行正常，高优先级成功抢占CPU，FreeRTOS 抢占式优先级调度行为成功实现。
- 边界：
  - 未验证同优先级任务时间片轮转；
  - 未实现UART 多任务并发访问；
  - 未接入 Mutex / Semaphore / Queue；
  - 未确认 Task Stack 是否具有足够长期安全余量；
  - 未确认 FreeRTOS Heap 长期使用情况。

## TEST-20260922-02：FreeRTOS Task Stack 运行时余量验证

- 目标：
  - 验证 FreeRTOS 用户任务的运行时 Stack 历史最小剩余空间能够被观测。
  - 评估 HeartbeatTask 和 UARTTask 当前 Stack 配置是否具有合理余量。
  - 对 UARTTask 初始 Stack 余量不足问题进行调整并重新验证。

- 配置：
  - HeartbeatTask：
    - Priority：`osPriorityNormal`
    - Stack：128 Words（512 B）
  - UARTTask：
    - Priority：`osPriorityAboveNormal`
    - 初始 Stack：128 Words（512 B）
  - HeartbeatTask 持续执行 `low_counter++`，不主动阻塞或让出 CPU。
  - UARTTask 周期执行格式化输出、USART2 发送、LED 翻转及 `osDelay(1000U)`。
  - 使用 `osThreadGetStackSpace()` 获取任务历史最小剩余 Stack 空间。

- 方法：
  - 保持已验证的不同优先级抢占任务结构。
  - UARTTask 启动后先运行多个周期，使实际函数调用路径得到执行。
  - 周期读取 HeartbeatTask 和 UARTTask 的历史最小剩余 Stack。
  - 首先测量 UARTTask 为 512 B Stack 时的运行余量。
  - 根据首次测试结果，将 UARTTask Stack 从 128 Words（512 B）增加至 256 Words（1024 B）。
  - 重新构建、烧录并连续运行，验证调整后的 Stack 余量。

- 初始测试结果：
  - HeartbeatTask：
    - 配置 Stack：512 B
    - 历史最小剩余：432 B
    - 历史峰值使用约：80 B
    - 峰值使用率约：15.6%
  - UARTTask：
    - 配置 Stack：512 B
    - 历史最小剩余：64 B
    - 历史峰值使用约：448 B
    - 峰值使用率约：87.5%
  - UARTTask 仅剩 64 B 历史最小余量，不适合作为后续功能扩展的稳定 Stack 配置。

- 调整：
  - 将 UARTTask Stack 从 128 Words（512 B）增加至 256 Words（1024 B）。
  - HeartbeatTask Stack 保持 128 Words（512 B）不变。

- 调整后实际结果：
  - HeartbeatTask 历史最小剩余 Stack 稳定为 432 B。
  - UARTTask 在仅启用 Stack 观测时历史最小剩余 Stack 稳定为 576 B。
  - 加入 Heap 观测路径后，UARTTask 历史最小剩余 Stack 稳定为 560 B。
  - UARTTask 当前完整测试路径历史峰值 Stack 使用量约为：
    - 1024 B - 560 B = 464 B
    - 峰值使用率约 45.3%
  - 新增 Heap 观测调用路径后，UARTTask 峰值 Stack 使用量相比仅进行 Stack 观测时增加约 16 B。
  - HeartbeatTask 当前完整测试路径历史峰值 Stack 使用量仍约为 80 B。
  - 连续多轮运行期间 Stack 数据稳定。

- 构建结果：
  - RAM：21024 B / 128 KB，16.04%
  - FLASH：24712 B / 1 MB，2.36%

- 结论：
  - PASS。
  - `osThreadGetStackSpace()` 能够稳定观测任务历史最小剩余 Stack。
  - HeartbeatTask 当前 512 B Stack 具有充足余量。
  - UARTTask 原 512 B Stack 余量偏小。
  - UARTTask 调整至 1024 B 后，在当前完整测试路径下历史最小剩余约 560 B，具备明显更合理的开发余量。
  - Task Stack 使用量会随实际调用路径变化，后续增加功能后仍需重新测量。

- 边界：
  - 当前结果仅覆盖 M2 当前实际执行路径。
  - 尚未包含 Queue、Mutex、Task Notification、ADC/DMA、协议处理及后续业务任务带来的 Stack 消耗。
  - 当前测试不能证明未来完整系统中 1024 B UARTTask Stack 永久足够。
  - 后续重要功能加入后应重新检查 Stack High Water Mark。

## TEST-20260922-03：FreeRTOS Heap 运行时余量验证

- 目标：
  - 验证当前 M2 系统中 FreeRTOS Heap 的运行时占用情况。
  - 获取当前剩余 Heap 和系统启动以来历史最小剩余 Heap。
  - 验证系统连续运行及 NRST 重启后 Heap 状态是否稳定、可重复。

- 配置：
  - `configTOTAL_HEAP_SIZE`：15360 B。
  - HeartbeatTask：
    - Priority：`osPriorityNormal`
    - Stack：512 B
  - UARTTask：
    - Priority：`osPriorityAboveNormal`
    - Stack：1024 B
  - 使用 `xPortGetFreeHeapSize()` 获取当前剩余 FreeRTOS Heap。
  - 使用 `xPortGetMinimumEverFreeHeapSize()` 获取历史最小剩余 FreeRTOS Heap。
  - 同时继续使用 `osThreadGetStackSpace()` 观测两个用户任务的 Stack 余量。

- 方法：
  - 保持当前抢占调度和 Stack 观测任务结构不变。
  - UARTTask 周期读取当前 FreeRTOS Heap 剩余量和历史最低剩余量。
  - 通过 USART2 周期输出 Heap 和 Task Stack 数据。
  - 连续运行多个周期观察数值稳定性。
  - 执行 NRST 三次，验证每次重新启动后的资源状态是否可重复。

- 实际结果：
  - FreeRTOS Heap 总大小：15360 B。
  - Current Free Heap：13592 B。
  - Minimum Ever Free Heap：13592 B。
  - 当前 FreeRTOS Heap 已使用约：
    - 15360 B - 13592 B = 1768 B
    - 使用率约 11.51%
  - 当前 FreeRTOS Heap 剩余约：
    - 13592 B
    - 剩余率约 88.49%
  - 连续运行期间 `Heap` 与 `MinHeap` 始终稳定为 13592 B。
  - HeartbeatTask 历史最小剩余 Stack 稳定为 432 B。
  - UARTTask 历史最小剩余 Stack 稳定为 560 B。
  - UARTTask 当前完整测试路径历史峰值 Stack 使用量约为：
    - 1024 B - 560 B = 464 B
    - 峰值使用率约 45.3%
  - 执行 NRST 三次后：
    - Current Free Heap 均重新稳定为 13592 B。
    - Minimum Ever Free Heap 均重新稳定为 13592 B。
    - HeartbeatTask 历史最小剩余 Stack 均为 432 B。
    - UARTTask 历史最小剩余 Stack 均为 560 B。
  - 三次重启后的资源状态具有一致性和可重复性。

- 构建结果：
  - RAM：21024 B / 128 KB，16.04%
  - FLASH：24712 B / 1 MB，2.36%

- 结论：
  - PASS。
  - `xPortGetFreeHeapSize()` 与 `xPortGetMinimumEverFreeHeapSize()` 能够稳定观测当前 FreeRTOS Heap 状态。
  - 当前 M2 基线中 FreeRTOS Heap 已使用约 1768 B，约占总 Heap 的 11.51%。
  - 当前剩余 Heap 约 13592 B，占总 Heap 的约 88.49%。
  - 当前测试期间 Current Free Heap 与 Minimum Ever Free Heap 一致，未观察到系统启动完成后进一步降低历史最低 Heap 的动态分配行为。
  - NRST 三次后的 Heap 与 Stack 数据均能够恢复到相同稳定值。
  - 当前 M2 系统具有较充足的 FreeRTOS Heap 余量。

- 边界：
  - 当前 Heap 使用情况仅代表 M2 当前任务和 RTOS 对象配置。
  - 尚未加入 Queue、Mutex、Semaphore、Task Notification、ADC/DMA 及后续业务任务。
  - 后续创建新的 RTOS 对象后，应重新检查 Current Free Heap 和 Minimum Ever Free Heap。
  - 当前 88.49% 的剩余 Heap 不代表完整系统阶段仍会保持相同余量。

## TEST-20260924-01：FreeRTOS 同优先级时间片调度验证

- 目标：
  - 验证两个相同优先级、持续处于 Ready 状态且不主动阻塞或 yield 的任务能够持续获得 CPU 执行机会。
  - 验证当前工程实际启用了 FreeRTOS 抢占式时间片调度。
  - 同时确认更高优先级任务从 Blocked 恢复为 Ready 后仍能够正常抢占同优先级 Busy Task。

- 配置：
  - `configUSE_PREEMPTION = 1`，由 `FreeRTOSConfig.h` 显式定义。
  - `configUSE_TIME_SLICING = 1`，当前 `FreeRTOSConfig.h` 未显式定义，由 FreeRTOS 默认配置提供。
  - BusyTaskA：
    - Priority：`osPriorityNormal`
    - Stack：512 B
    - 持续执行 `busy_counter_a++`
    - 不调用 `osDelay()` 或 `osThreadYield()`
  - BusyTaskB：
    - Priority：`osPriorityNormal`
    - Stack：512 B
    - 持续执行 `busy_counter_b++`
    - 不调用 `osDelay()` 或 `osThreadYield()`
  - UARTTask：
    - Priority：`osPriorityAboveNormal`
    - Stack：1024 B
    - 周期读取并输出两个 Busy Task 的计数器
    - 每轮调用 `osDelay(1000U)`

- 方法：
  - 使用 `git grep` 核对 `configUSE_PREEMPTION` 和 `configUSE_TIME_SLICING` 的最终有效配置。
  - 创建两个相同优先级的 Busy Task，使二者始终保持 Ready/Running 竞争状态。
  - UARTTask 以更高优先级每约 1000 ms 唤醒一次，输出两个计数器后重新进入 Blocked。
  - 观察两个计数器是否均持续增长。
  - 连续执行 3 次 NRST，检查调度行为能否稳定重复。

- 实际结果：
  - Scheduler 启动后的首次串口输出为：
    ```text
    busy_counter_a = 0 busy_counter_b = 0
    ```
    与 UARTTask 优先级最高、首先获得 CPU 的预期一致。
  - 后续部分输出：
    ```text
    busy_counter_a = 8358950 busy_counter_b = 8366245
    busy_counter_a = 16717052 busy_counter_b = 16732490
    busy_counter_a = 25072256 busy_counter_b = 25098735
    busy_counter_a = 33427487 busy_counter_b = 33464980
    busy_counter_a = 41782744 busy_counter_b = 41831225
    busy_counter_a = 50138018 busy_counter_b = 50197470
    ```
  - BusyTaskA 和 BusyTaskB 的计数器均持续增长。
  - 两个计数器数值接近但不要求完全相等。
  - UARTTask 能够持续周期唤醒并输出数据，说明更高优先级 Ready Task 仍能够正常抢占 BusyTaskA/BusyTaskB。
  - 连续 3 次 NRST 后均重新从 `0 / 0` 开始，并再次出现两个计数器持续增长的相同行为。
  - 未观察到 HardFault、任务卡死或某一个 Busy Task 长期得不到执行机会。

- 构建结果：
  - RAM：20992 B / 128 KB，16.02%
  - FLASH：24364 B / 1 MB，2.32%

- 结论：
  - PASS。
  - 当前工程最终有效配置满足 `configUSE_PREEMPTION = 1` 和 `configUSE_TIME_SLICING = 1`。
  - 两个相同优先级、持续 Ready 的任务均能够持续获得 CPU 执行机会，实际行为与 FreeRTOS 同优先级时间片调度机制一致。
  - 更高优先级 UARTTask 从 Blocked 恢复为 Ready 后能够正常抢占两个 Normal 优先级 Busy Task。
  - 本实验同时进一步验证了同优先级时间片调度和不同优先级抢占行为。

- 边界：
  - 本实验只证明两个同优先级 Ready Task 均持续获得执行机会，不证明两个任务精确各获得 50% CPU 时间。
  - 未使用 GPIO、逻辑分析仪或 Trace 工具测量具体时间片长度和上下文切换时刻。
  - BusyTaskA/BusyTaskB 为调度验证用临时代码，不作为最终 M2 工程基线保留。

## TEST-20260924-02：M2 FreeRTOS 最终基线稳定性验证

- 目标：
  - 将 M2 调度实验代码恢复为正常周期任务结构。
  - 验证最终 FreeRTOS baseline 的 HeartBeatTask、UARTTask、Task Stack 和 FreeRTOS Heap 监测能够稳定工作。
  - 验证最终 baseline 在 NRST 和完全断电重新上电后具有可重复运行能力。

- 配置：
  - HeartBeatTask：
    - Priority：`osPriorityNormal`
    - Stack：512 B
    - 周期翻转 PB2 USER_LED
    - 使用 `osDelay(500U)`
  - UARTTask：
    - Priority：`osPriorityNormal`
    - Stack：1024 B
    - 周期输出 `USART2 TX OK`
    - 使用 `osDelay(1000U)`
  - UARTTask 在前几个运行周期后开始周期读取：
    - `osThreadGetStackSpace()`
    - `xPortGetFreeHeapSize()`
    - `xPortGetMinimumEverFreeHeapSize()`

- 方法：
  - 删除 BusyTaskA、BusyTaskB 和调度实验计数器。
  - 恢复 HeartBeatTask 正常 PB2 heartbeat。
  - 将 UARTTask 恢复为 `osPriorityNormal`。
  - 保留经过验证的 UARTTask 1024 B Stack 配置。
  - 保留 Task Stack 与 FreeRTOS Heap 运行时监测。
  - 重新构建、烧录并观察 LED、UART 和资源数据。
  - 连续执行 3 次 NRST。
  - 连续执行 3 次完全断电重新上电。

- 实际结果：
  - PB2 USER_LED heartbeat 持续正常。
  - USART2 能够持续周期输出 `USART2 TX OK`。
  - 稳定运行后资源数据为：
    ```text
    HeartFree = 384 B
    UARTFree = 560 B
    Heap = 13592 B
    MinHeap = 13592 B
    ```
  - HeartBeatTask：
    - 配置 Stack：512 B
    - 历史最小剩余：384 B
    - 历史峰值使用约：128 B
  - UARTTask：
    - 配置 Stack：1024 B
    - 第一次正式资源采样时可观察到约 816 B 剩余
    - 首次执行后续 `snprintf()` 格式化输出路径后，历史最小剩余更新为 560 B
    - 后续持续稳定为 560 B
    - 历史峰值使用约：464 B
  - `txt_buff` 为 `static` 局部数组，不位于 UARTTask Stack；UARTFree 从 816 B 更新为 560 B 的原因是首次执行 `snprintf()` 等调用路径后产生了更深的历史 Stack 使用，而不是字符串缓冲区从空变为有数据。
  - Current Free Heap 持续为 13592 B。
  - Minimum Ever Free Heap 持续为 13592 B。
  - 连续运行期间未观察到 Heap 持续下降。
  - NRST ×3 均正常恢复。
  - Power-cycle ×3 均正常恢复。
  - 每次完全重新启动后资源观测过程均能重复出现。
  - 未观察到 HardFault、Hang 或任务异常停止。

- 结论：
  - PASS。
  - M2 调度实验代码已成功恢复为正常周期任务 baseline。
  - HeartBeatTask 与 UARTTask 均能够稳定运行并主动进入 Blocked 状态。
  - 当前 Task Stack 配置具有充足的 M2 开发余量。
  - 当前 FreeRTOS Heap 状态稳定。
  - M2 最终代码基线已经达到可构建、可烧录、可运行、可观测和可重复启动的验收状态。
  - 最终功能 checkpoint 为 `9c7333b`：`feat: finalize FreeRTOS scheduling baseline`。

- 边界：
  - 当前 Stack 与 Heap 数据只代表 M2 当前执行路径。
  - 尚未加入 Queue、Mutex、Task Notification、ADC/DMA、USART RX、RS485、Modbus 等后续功能。
  - 当前测试不能证明未来完整系统中现有 Stack 和 Heap 配置永久足够。
  - 后续新增重要任务或 RTOS 对象后必须重新检查 Stack High Water Mark 和 FreeRTOS Heap。

## TEST-20260927-01：M3 调试日志基础设施与编译期全局裁剪验证

- 目标：
  - 建立统一的 UART 调试日志模块。
  - 验证 DEBUG_LOG_ENABLE 能够在编译期关闭日志调用和相关实现。
  - 测量完整日志调用链启用与关闭时的 Flash 和静态 RAM 差异。

- 配置：
  - 日志后端：USART2。
  - UART Handle 通过 DebugLog_Init(&huart2) 注入。
  - 日志缓冲区：128 B 静态共享 buffer。
  - 线程安全：CMSIS-RTOS2 Mutex。
  - UART 阻塞发送 timeout：100 ms。
  - Mutex timeout：100 Kernel Ticks。
  - 默认日志等级：INFO。
  - FreeRTOS 业务日志通过 LOG_INFO() 统一调用。

- 方法：
  - 建立 debug_log.h / debug_log.c。
  - 将日志模块加入 CMake 构建。
  - 将 UARTTask 中的直接 HAL_UART_Transmit() 和 snprintf() 日志路径迁移到 LOG_INFO()。
  - 使用 cmake --build --preset Debug --clean-first 分别构建：
    - DEBUG_LOG_ENABLE = 1
    - DEBUG_LOG_ENABLE = 0
  - 比较 linker size 输出。

- 实际结果：
  - DEBUG_LOG_ENABLE = 1：
    - RAM：21056 B / 128 KB，16.06%。
    - FLASH：27424 B / 1 MB，2.62%。
    - text：27320 B。
    - data：96 B。
    - bss：20960 B。
  - DEBUG_LOG_ENABLE = 0：
    - RAM：20512 B / 128 KB，15.65%。
    - FLASH：21316 B / 1 MB，2.03%。
    - text：21292 B。
    - data：16 B。
    - bss：20496 B。
  - 差值：
    - FLASH：6108 B。
    - text：6028 B。
    - data：80 B。
    - bss：464 B。
    - 总静态 RAM：544 B。

- 结论：
  - PASS。
  - DEBUG_LOG_ENABLE 能够控制完整日志调用链是否进入最终固件。
  - 当前完整同步 UART 格式化日志在实际业务调用存在时产生约 6108 B Flash 和 544 B 静态 RAM 构建差值。
  - 日志关闭后 FreeRTOS 业务代码不需要恢复原始直接 UART 输出路径。

- 边界：
  - 6108 B Flash 和 544 B RAM 是当前整个链接结果的实测差值，不能简单全部归因于 debug_log.c 本身。
  - vsnprintf() / snprintf() 及其 libc 依赖会影响最终 Flash 和静态资源。
  - 当前没有进一步使用 Map 文件拆分各依赖的精确占用。
  - 本测试不包含运行时 FreeRTOS Heap 和 Task Stack 成本，该部分在后续测试中单独记录。

## TEST-20260927-02：M3 日志等级编译期过滤验证

- 目标：
  - 验证 DEBUG、INFO、WARN、ERROR 四级日志能够根据 DEBUG_LOG_LEVEL 在编译期正确过滤。
  - 验证业务 INFO 日志在 WARN / ERROR 等级下同样能够被统一裁剪。

- 配置：
  - 临时在 UARTTask 中各调用一次：
    - LOG_DEBUG("TEST", ...)
    - LOG_INFO("TEST", ...)
    - LOG_WARN("TEST", ...)
    - LOG_ERROR("TEST", ...)
  - 每轮修改 DEBUG_LOG_LEVEL 后均执行 clean build、烧录并观察实际 USART2 输出。

- 方法：
- 分别构建如下宏，烧录并检查各级输出。
  - DEBUG_LOG_LEVEL_VALUE_DEBUG
  - DEBUG_LOG_LEVEL_VALUE_INFO
  - DEBUG_LOG_LEVEL_VALUE_WARN
  - DEBUG_LOG_LEVEL_VALUE_ERROR


- 实际结果：
  - DEBUG：
    - [D][TEST] DEBUG level message
    - [I][TEST] INFO level message
    - [W][TEST] WARN level message
    - [E][TEST] ERROR level message
  - INFO：
    - [I][TEST] INFO level message
    - [W][TEST] WARN level message
    - [E][TEST] ERROR level message
  - WARN：
    - [W][TEST] WARN level message
    - [E][TEST] ERROR level message
  - ERROR：
    - [E][TEST] ERROR level message
  - 四轮串口实际输出均与预期一致。

- 结论：
  - PASS。
  - DEBUG / INFO / WARN / ERROR 四级日志过滤逻辑在实际构建和目标板运行中均正确。
  - 低于当前阈值的日志调用能够在预处理阶段转换为空操作。

- 边界：
  - 本测试只验证当前四级静态日志等级。
  - 尚未实现运行时动态修改日志等级。
  - 等级测试代码为临时验证逻辑，测试完成后已经删除，不进入 Final Baseline。

## TEST-20260927-03：M3 双任务线程安全 UART 日志压力验证

- 目标：
  - 验证两个 FreeRTOS Task 高频并发使用统一日志模块时，共享静态日志 buffer 和 USART2 输出不会出现可观察到的交叉破坏。
  - 验证 CMSIS-RTOS2 Mutex 能够保护当前日志临界区。

- 配置：
- HeartBeatTask：
  - Priority：osPriorityNormal
  - 临时约每 10 ms 输出一条长 A 日志及计数器。
- UARTTask：
  - Priority：osPriorityNormal
  - 临时约每 10 ms 输出一条长 B 日志及计数器。
- 两个 Task 共同使用：
  - 同一个 128 B 静态日志 buffer。
  - 同一个 USART2。
  - 同一个 CMSIS-RTOS2 Mutex。

- 方法：
- 使用长 A/B 字符串扩大格式化与 UART 发送临界区。
- 两个同优先级 Task 高频调用 LOG_INFO()。
- 连续观察大量 USART2 输出。
- 检查：
  - 是否出现半行插入。
  - 是否出现 A/B 内容混在同一日志。
  - 是否出现乱码。
  - 是否出现 Hang 或 HardFault。

- 实际结果：
  - 部分输出：
    - [I][MTB] BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB COUNT=0
    - [I][MTA] AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA COUNT=0
    - [I][MTB] BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB COUNT=1
    - [I][MTA] AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA COUNT=1
    - [I][MTB] BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB COUNT=2
    - [I][MTA] AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA COUNT=2
  - 连续压力输出期间：
    - 未观察到日志半行交叉。
    - 未观察到 A/B payload 混入同一条日志。
    - 未观察到乱码。
    - 未观察到日志异常停止。
    - 未观察到 Hang。
    - 未观察到 HardFault。

- 结论：
  - PASS。
  - 在当前双任务、同优先级、约 10 ms 高频长日志压力条件下，未观察到共享日志 buffer 或 USART2 输出交叉破坏。
  - 当前 Mutex 临界区能够保护“共享 buffer 格式化 + UART 阻塞发送”的完整日志事务。

- 边界：
  - 本实验不能证明所有未来并发场景都绝对安全。
  - Mutex 保证共享资源互斥，不保证两个任务必须按照固定 A/B 顺序运行。
  - 当前 LOG_xxx() 设计仅用于正常 Task / Thread 上下文，不作为 ISR-safe API。
  - 压力测试代码测试完成后已删除，不进入 Final Baseline。

## TEST-20260927-04：M3 调试基础设施最终基线稳定性验证

- 目标：
  - 验证完成日志模块和 FreeRTOS 输出迁移后的 M3 Final Baseline 能够稳定运行。
  - 重新测量日志基础设施对 Task Stack 和 FreeRTOS Heap 的运行时影响。
  - 验证 NRST 和完全断电重新上电后的可重复启动能力。

- 配置：
  - DEBUG_LOG_ENABLE = 1
  - DEBUG_LOG_LEVEL = DEBUG_LOG_LEVEL_VALUE_INFO
  - HeartBeatTask：
    - Priority：osPriorityNormal
    - Stack：512 B
    - osDelay(500U)
  - UARTTask：
    - Priority：osPriorityNormal
    - Stack：1024 B
    - osDelay(1000U)
- 日志：
  - USART2
  - 128 B static shared buffer
  - CMSIS-RTOS2 Mutex

- 方法：
  - 删除日志等级和并发压力临时代码。
  - 恢复正常 HeartBeatTask + UARTTask 周期结构。
  - clean build、烧录。
  - 连续观察 UART、Stack 和 Heap 数据。
  - 执行 NRST ×3。
  - 执行完全断电重新上电 ×3。

- 实际结果：
  - 正常运行日志：
  - [I][UART] USART2 TX OK
  - [I][SYS] HeartFree = 384 B  UARTFree = 512 B Heap = 13504 B MinHeap = 13504 B
  - 资源数据：
    - HeartBeatTask Stack：
      - 配置：512 B。
      - 历史最小剩余：384 B。
      - 历史峰值使用约 128 B。
    - UARTTask Stack：
      - 配置：1024 B。
      - 历史最小剩余：512 B。
      - 历史峰值使用约 512 B。
    - FreeRTOS Heap：
      - Total：15360 B。
      - Current Free：13504 B。
      - Minimum Ever Free：13504 B。
  - 与 M2 Final Baseline 对比：
    - HeartBeatTask 最小剩余 Stack：384 B → 384 B。
    - UARTTask 最小剩余 Stack：560 B → 512 B。
    - UARTTask 历史峰值使用量增加约 48 B。
    - Current Free Heap：13592 B → 13504 B。
    - FreeRTOS Heap 额外消耗约 88 B。
  - 稳定性：
    - NRST ×3：全部 PASS。
    - Power-cycle ×3：全部 PASS。
    - 六次重新启动后日志、Heartbeat 和资源数据均能恢复正常。
    - 未观察到 Heap 持续下降。
    - 未观察到 Hang。
    - 未观察到 HardFault。

- 结论：
  - PASS。
  - M3 Final Baseline 已达到可构建、可烧录、可运行、可观测和可重复启动状态。
  - 线程安全日志基础设施已经完成当前 M3 范围内的功能和稳定性验证。
  - 当前运行时资源成本仍具有足够开发余量。

- 边界：
  - 当前 Stack / Heap 数据只代表 M3 当前同步 UART 日志执行路径。
  - 后续新增 Queue、Task Notification、Ring Buffer、ADC/DMA、通信协议或其他任务后必须重新测量。
  - 当前测试不代表已经完成长时间可靠性、异常恢复、ISR 日志或异步日志验证。

## TEST-20260930-01：M4 Queue Producer / Consumer 正常通信基线验证

- 目标：
  - 验证两个 FreeRTOS Task 能够通过 CMSIS-RTOS2 Message Queue 传递结构化数据。
  - 验证小型结构体按值复制的数据所有权行为。
  - 验证 Consumer 在 Queue 为空时能够阻塞等待，而不是持续轮询。
  - 验证 M3 HeartBeatTask、UARTTask 和 Debug Logger 在新增 Queue 与两个 Task 后仍能正常运行。

- 配置：
  - Queue：
    - Name：`M4DataQueue`
    - Length：8
    - Item：`M4QueueMessage_t`
    - Item Size：12 B
  - `M4QueueMessage_t`：
    - `uint32_t sequence`
    - `uint32_t value`
    - `uint32_t tick`
  - M4ProducerTask：
    - Priority：`osPriorityNormal`
    - 初始 Stack：512 B
    - Period：200 ms
    - Queue Put Timeout：0
  - M4ConsumerTask：
    - Priority：`osPriorityNormal`
    - Stack：1024 B
    - Queue Get Timeout：`osWaitForever`

- 方法：
  - Producer 周期生成 `M4QueueMessage_t`。
  - `sequence` 每轮递增。
  - `value = sequence × 10`。
  - `tick = osKernelGetTickCount()`。
  - 使用 `osMessageQueuePut()` 将结构体复制进入 Queue。
  - Consumer 使用 `osMessageQueueGet(..., osWaitForever)` 阻塞等待。
  - Consumer 检查 Sequence 连续性并通过 Debug Logger 输出接收结果。
  - 同时观察 HeartBeatTask、UARTTask、Task Stack 和 FreeRTOS Heap。

- 构建结果：
  - RAM：21072 B / 128 KB，16.08%。
  - FLASH：29252 B / 1 MB，2.79%。
  - text：29148 B。
  - data：96 B。
  - bss：20976 B。

- 实际结果：
  - 连续观察到：
    ```text
    [I][M4Q] rx seq=1 value=10 tick=1 count=0
    [I][M4Q] rx seq=2 value=20 tick=201 count=0
    [I][M4Q] rx seq=3 value=30 tick=401 count=0
    [I][M4Q] rx seq=4 value=40 tick=601 count=0
    ```
  - Sequence 保持连续。
  - `value` 与 `sequence × 10` 一致。
  - 相邻 Producer Tick 基本相差 200。
  - Consumer Get 后 Queue Count 持续为 0。
  - 未观察到 Queue Full。
  - 未观察到 Sequence Gap。
  - HeartBeatTask 和 UARTTask 保持正常。
  - 初始资源数据：
    ```text
    HeartFree=384 B
    UARTFree=496 B
    M4ProdFree=296 B
    M4ConsFree=496 B
    Heap=11560 B
    MinHeap=11560 B
    ```

- 结论：
  - PASS。
  - 两个 Task 已能够通过 Queue 正确传递结构化数据。
  - 当前 Queue 消息采用按值复制，Producer 局部对象与 Queue 内部数据副本具有清晰所有权边界。
  - Consumer 在没有数据时通过阻塞等待释放 CPU。
  - M3 基础功能在加入 Queue 和两个 M4 Task 后仍能够正常运行。

- 边界：
  - 本测试只验证 Task → Task Queue。
  - 未验证 ISR → Queue。
  - 未使用指针消息。
  - 未验证 Queue Full 和长期 Producer / Consumer 速率失衡，该部分单独进行压力测试。
  - 当前 200 ms 软件周期仅用于 M4 Queue 教学，不代表后续 M5 ADC 实时采集架构。

## TEST-20260930-02：M4 Queue Full、Backpressure 与 Producer Stack 压力验证

- 目标：
  - 人工制造 Producer 长期快于 Consumer 的条件。
  - 验证有限长度 Queue 的积压、Queue Full、Put Failure、Drop 和 Sequence Gap 行为。
  - 验证异常日志路径对 M4ProducerTask Stack 的最坏情况影响。
  - 根据实际 Stack Watermark 修正任务 Stack 配置。

- 压力配置：
  - Queue Length：8。
  - Producer Period：约 50 ms。
  - Consumer 人工处理延迟：约 500 ms。
  - Queue Put Timeout：0。
  - Producer 初始 Stack：512 B。
  - Consumer Stack：1024 B。

- 方法：
  - 让 Producer 长期生产速度显著高于 Consumer。
  - 观察 Queue Count。
  - Put 失败时增加 `drop_count`。
  - 首次 Drop 及每累计一定数量 Drop 输出 Queue Full Warning。
  - Consumer 使用 `expected_sequence` 检查接收序号缺口。
  - 周期测量所有主要 Task Stack 和 FreeRTOS Heap。
  - 当发现 Stack 风险后增加 Producer Stack，并在相同压力条件下重新测试。

- 实际结果：
  - Queue Count 实际达到 8。
  - Queue Full 后观察到：
    ```text
    [W][M4Q] queue full: drop=1 seq=10 count=8
    ```
  - 后续 Drop Count 持续增加。
  - Queue Full 后 Consumer 仍继续接收到此前已经成功入队的：
    ```text
    seq=2
    seq=3
    ...
    seq=9
    ```
  - 说明新的 Put Failure 不会破坏 Queue 中已有消息。
  - 当旧库存逐步消费后开始观察到：
    ```text
    [W][M4Q] sequence gap: expected=10 actual=12
    ```
  - 后续继续观察到：
    ```text
    expected=13 actual=22
    expected=23 actual=32
    expected=33 actual=42
    ```
  - 证明 Drop 最终能够由 Consumer 的 Sequence Gap 检测出来。
  - 初始 Producer Stack = 512 B 时，压力路径观察到：
    ```text
    M4ProdFree=0 B
    ```
  - 正常路径下相同初始 Stack 曾观察到：
    ```text
    M4ProdFree=296 B
    ```
  - 说明 Queue Full 后的错误日志和格式化路径显著增加 Producer 历史峰值 Stack 使用。
  - 将 Producer Stack 调整为 1024 B。
  - 相同压力条件重新验证后稳定资源数据为：
    ```text
    HeartFree=384 B
    UARTFree=496 B
    M4ProdFree=512 B
    M4ConsFree=496 B
    Heap=11048 B
    MinHeap=11048 B
    ```
  - Producer Stack 增加 512 B 后 FreeRTOS Free Heap 从 11560 B 降至 11048 B，差值同样为 512 B。

- Final Baseline 恢复：
  - Producer Period 恢复为 200 ms。
  - 删除 Consumer 人工 500 ms Delay。
  - Queue Length 保持 8。
  - Producer Stack 保持 1024 B。
  - Consumer Stack 保持 1024 B。
  - Put Timeout 保持 0。
  - Consumer 保持 `osWaitForever`。
  - 恢复后的稳定性测试通过。
  - 未观察到正常 baseline 下的 Queue Full 或 Sequence Gap。

- 结论：
  - PASS。
  - 固定长度 Queue 能够吸收短时间突发，但不能解决长期 Producer Throughput 大于 Consumer Throughput 的问题。
  - Queue Full 时 timeout = 0 能够立即暴露 Backpressure，而不是阻塞 Producer。
  - Queue 已存在的数据不会被新的 Put Failure 破坏。
  - Drop 会在旧库存消费后体现为 Consumer Sequence Gap。
  - Task Stack 必须按照最坏执行路径测量。
  - 初始 512 B Producer Stack 对当前压力错误日志路径缺少安全余量。
  - 1024 B Producer Stack 在相同压力路径下保留约 512 B 历史最小余量，因此作为当前 Final Baseline 配置。

- 边界：
  - 本测试使用人工构造的 Producer / Consumer 速率失衡。
  - 同步 Debug Logger 会对具体任务时序产生扰动。
  - 当前结果不能代表后续 ADC DMA 实际吞吐能力。
  - 尚未验证 ISR → Task Queue 或 Task Notification。

## TEST-20261005-01：M4 Task → Task Thread Flags 正常通知基线验证

- 目标：
  - 验证 CMSIS-RTOS2 Thread Flags 能够完成最小 Task → Task 事件通知。
  - 验证 Work 在没有事件时可以阻塞等待。
  - 验证事件到达后 Work 能够正常被唤醒。
  - 验证 Thread Flags 与已经存在的 Queue 链路能够同时稳定运行。
  - 重新测量新增两个 Task 后的 Task Stack 和 FreeRTOS Heap。

- 配置：
  - Event Flag：
    - `M4_EVENT_WORK_READY = (1UL << 0)`
  - M4EventProducerTask：
    - Priority：`osPriorityNormal`
    - Stack：1024 B
    - Period：1000 ms
  - M4WorkTask：
    - Priority：`osPriorityNormal`
    - Stack：1024 B
    - Wait：`osThreadFlagsWait(M4_EVENT_WORK_READY, osFlagsWaitAny, osWaitForever)`
  - 原 M4 Queue baseline 保持：
    - Producer Period：200 ms
    - Queue Length：8
    - Queue Put Timeout：0
    - Consumer：`osWaitForever`

- 方法：
  - M4EventProducerTask 每 1000 ms 调用一次 `osThreadFlagsSet()`。
  - M4WorkTask 使用 `osThreadFlagsWait(..., osWaitForever)` 等待事件。
  - 分别记录 Set Count 和 Receive Count。
  - 同时观察原有 M4 Queue Sequence、Queue Count、Heartbeat、UART、Task Stack 和 FreeRTOS Heap。

- 实际结果：
  - 连续观察到：
    ```text
    [I][M4F] set event, count=1 flags=0x00000001
    [I][M4F] event received, count=1 flags=0x00000001

    [I][M4F] set event, count=2 flags=0x00000001
    [I][M4F] event received, count=2 flags=0x00000001
    ```
  - 正常路径持续至：
    ```text
    Set Count = 11
    Receive Count = 11
    ```
  - 正常路径保持 11 Sets → 11 Receives。
  - Work 在没有事件时通过 `osThreadFlagsWait(..., osWaitForever)` 阻塞等待。
  - 原 M4 Queue 同时持续正常运行。
  - Queue Sequence 保持连续。
  - Queue Count 正常回到 0。
  - 未观察到 Queue Full 或 Sequence Gap。
  - Final Baseline 资源数据：
    ```text
    HeartFree=384 B
    UARTFree=504 B
    M4ProdFree=808 B
    M4ConsFree=496 B
    M4EvtFree=528 B
    M4WorkFree=528 B
    Heap=8776 B
    MinHeap=8776 B
    ```
  - 相比 M4.1 Final Baseline：
    ```text
    Free Heap: 11048 B -> 8776 B
    ```
  - 新增两个 1024 B Task 后 FreeRTOS Heap 额外减少 2272 B，其中包括任务 Stack 和对应的 RTOS Task 管理开销。
  - Current Free Heap 与 Minimum Ever Free Heap 保持一致，没有观察到持续下降。

- 结论：
  - PASS。
  - CMSIS-RTOS2 Thread Flags 已能够完成稳定的 Task → Task 轻量事件通知。
  - Work 可以在无事件期间阻塞，在事件到达后恢复执行。
  - 当前正常低速通知条件下 Set 和 Receive 保持 1:1。
  - Thread Flags 与 Queue 可以在当前 M4 应用模块中并行稳定工作。
  - Queue 继续负责结构化数据传递，Thread Flags 用于轻量事件通知，两者职责已经能够明确区分。

- 边界：
  - 本测试只验证 Task → Task Thread Flags。
  - 本测试只使用一个 Flag bit。
  - 未验证 ISR → Task。
  - 未验证多个不同 Flag bit 同时 Pending。
  - 正常路径 1:1 不代表重复同一 Flag bit 时事件次数一定能够保留，该行为由单独压力实验验证。
  - Debug Logger 输出只能作为功能证据，不代表 RTOS 内核精确调度时间线。

## TEST-20261005-02：M4 Thread Flag 重复事件合并与 Final Baseline 稳定性验证

- 目标：
  - 验证同一个 Thread Flag bit 在 Work 获得执行机会前被重复 Set 时的实际行为。
  - 确认 Thread Flags 是否能够像 Queue 一样累计多个相同事件。
  - 明确 Thread Flags 与 Queue 在事件状态和消息计数语义上的差异。
  - 恢复正常配置后验证 M4.2 Final Baseline 的复位和断电启动稳定性。

- 压力配置：
  - M4EventProducerTask：
    - 临时 Priority：`osPriorityAboveNormal`
    - Stack：1024 B
  - M4WorkTask：
    - Priority：`osPriorityNormal`
    - Stack：1024 B
  - 每个 Burst：
    - 连续调用 3 次 `osThreadFlagsSet(M4_EVENT_WORK_READY)`。
    - 3 次 Set 之间不主动阻塞。
  - Producer 完成一轮 Burst 后才重新进入 Delay。

- 方法：
  - 临时提高 M4EventProducerTask Priority，使第一次 Set 将 Work 唤醒为 Ready 后，Event Producer 仍能够继续执行。
  - 在 Work 真正获得 CPU 前连续设置三次相同的 `M4_EVENT_WORK_READY` bit。
  - 分别累计 `total_set` 和 Work `receive_count`。
  - 同时观察 Queue、Stack 和 Heap。
  - 实验结束后删除 Burst 逻辑并恢复两个 Event Task 为正常优先级。

- 实际结果：
  - 实际观察到：
    ```text
    [I][M4F] burst=1 total_set=3
    [I][M4F] event received, count=1 flags=0x00000001

    [I][M4F] burst=2 total_set=6
    [I][M4F] event received, count=2 flags=0x00000001

    ...

    [I][M4F] burst=10 total_set=30
    [I][M4F] event received, count=10 flags=0x00000001

    [I][M4F] burst=11 total_set=33
    [I][M4F] event received, count=11 flags=0x00000001
    ```
  - 最终实际关系：
    ```text
    Total Set = 33
    Receive   = 11
    ```
  - 每轮三个相同 Flag Set 最终只形成一次 Work 的有效事件消费。
  - Burst 压力路径资源稳定为：
    ```text
    HeartFree=384 B
    UARTFree=504 B
    M4ProdFree=808 B
    M4ConsFree=496 B
    M4EvtFree=520 B
    M4WorkFree=528 B
    Heap=8776 B
    MinHeap=8776 B
    ```
  - Burst 路径相比正常路径，M4EventProducerTask 历史最小剩余 Stack 从 528 B 降至 520 B。
  - Heap 与 MinHeap 仍保持 8776 B。
  - 原 M4 Queue 在整个实验中继续正常运行。
  - 未观察到 Queue Full、Sequence Gap、Hang 或 HardFault。

- Final Baseline 恢复：
  - M4EventProducerTask Priority 恢复为 `osPriorityNormal`。
  - 删除每轮连续 3 次 Set 的 Burst 测试逻辑。
  - 恢复每 1000 ms 单次 Set。
  - Final Baseline 稳定资源恢复为：
    ```text
    HeartFree=384 B
    UARTFree=504 B
    M4ProdFree=808 B
    M4ConsFree=496 B
    M4EvtFree=528 B
    M4WorkFree=528 B
    Heap=8776 B
    MinHeap=8776 B
    ```
  - NRST ×3：全部 PASS。
  - Power-cycle ×3：全部 PASS。
  - 六次重新启动后 Queue、Thread Flags、Heartbeat、UART、Stack 和 Heap 均正常恢复。

- 结论：
  - PASS。
  - 同一个 Thread Flag bit 在被 Work 清除 / 消费之前重复 Set，不会形成多个独立排队事件。
  - Thread Flags 表达的是 Pending Event State，而不是无损 Event Count。
  - Thread Flags 适合通知“某项工作需要处理”，但不能在需要保存每一次同类事件次数时直接替代 Queue 或计数型同步机制。
  - 后续 M5 ADC DMA 设计不能假设多个相同 DMA 事件通过单一 Flag bit 能够无损累计。
  - M4.2 Final Baseline 已通过重复复位和完全断电重新启动验证。

- 边界：
  - 本实验只验证相同单一 Flag bit 的重复 Set。
  - 尚未验证多个不同 Flag bit 同时 Pending。
  - 尚未验证 ISR context 中设置 Thread Flags。
  - 当前测试使用人为优先级关系确保事件合并现象可稳定复现。
  - 本测试用于验证 RTOS 语义，不代表后续 ADC DMA 的最终生产架构。

## TEST-20261007-01：M4 Binary Semaphore Task → Task 同步基线验证

- 目标：
  - 验证 CMSIS-RTOS2 Binary Semaphore 的 Task → Task 基本同步行为。
  - 验证 Semaphore 初始不可用时 Consumer 能够阻塞等待。
  - 验证 Producer Release 后 Consumer 能够被唤醒。
  - 验证 Binary Semaphore 与既有 Queue、Thread Flags 能够同时运行。

- 配置：
  - Semaphore：`SyncSem`
  - Maximum Count：1。
  - Initial Count：0 / Depleted。
  - Producer：`SemProducerTask`
  - Consumer：`SemConsumerTask`
  - Producer Period：约 2000 ms。
  - Consumer Wait：`osSemaphoreAcquire(..., osWaitForever)`。

- 观察：
  - 系统启动后首先观察到：

```text
[I][SEM] Consumer Waiting
```

  - 在 Producer Release 前没有观察到 Consumer Acquired。
  - Producer 周期 Release 后观察到：

```text
[I][SYS] Producer Released
[I][SEM] Consumer Acquired
[I][SEM] Consumer Waiting
```

  - 上述过程能够周期重复。
  - Consumer Acquire 成功后重新进入 Waiting。
  - 原 Queue Sequence 持续连续。
  - 原 Thread Flags Set / Receive 持续对应。
  - 未观察到 HardFault、Hang 或同步死锁。

- 初次独立 Semaphore Baseline 资源观察：

```text
RAM=21088 B
FLASH=33044 B
Heap=7440 B
MinHeap=7440 B
```

- 结论：
  - PASS。
  - Binary Semaphore 可以用于当前 Task → Task 同步。
  - Count = 0 时 Consumer 可以阻塞等待，不需要 Busy Polling。
  - Producer Release 后等待任务能够恢复运行。
  - Binary Semaphore 当前用于同步信号，不用于共享资源所有权保护。

- 功能 checkpoint：
  - `435ba4f`：`feat: establish RTOS semaphore synchronization baseline`

- 边界：
  - 当前未验证 Counting Semaphore。
  - 当前未验证 ISR → Task Semaphore。
  - 当前未验证重复 Release 的所有边界行为。
  - 当前结果不代表 Binary Semaphore 可以替代 Mutex。


## TEST-20261007-02：M4 Mutex 共享数据保护与临界区顺序验证

- 目标：
  - 验证 CMSIS-RTOS2 Mutex 能够保护两个 Task 共享访问的数据。
  - 验证 Read-Modify-Write 临界区不会发生旧值覆盖。
  - 区分临界区实际执行顺序和 UART 日志打印顺序。
  - 与 Binary Semaphore 建立职责边界。

- 配置：
  - Mutex：`SharedDataMutex`
  - Task：
    - `MutexTaskA`
    - `MutexTaskB`
  - 共享数据：`shared_value`
  - MutexTaskA：每次 `shared_value + 1`
  - MutexTaskB：每次 `shared_value + 10`
  - 两 Task 均通过 `osMutexAcquire(..., osWaitForever)` 获取 Mutex。
  - 共享数据修改完成后立即 `osMutexRelease()`。
  - `LOG_INFO()` 放在 Mutex Release 后。
  - 增加 `shared_op_seq`，在临界区内生成真实操作序号。

- 初始观察：
  - 共享数据能够连续更新。
  - 曾观察到日志输出顺序与数据操作顺序不同，例如较晚的操作日志可能较早打印。
  - 该现象不能直接证明 Mutex 失败，因为 Logger 位于 Mutex 临界区外。

- 增加 `shared_op_seq` 后实际观察：

```text
[I][M4M] seq=37 A value=198->199
[I][M4M] seq=38 B value=199->209

[I][M4M] seq=39 A value=209->210
[I][M4M] seq=40 B value=210->220

[I][M4M] seq=43 A value=231->232
[I][M4M] seq=44 B value=232->242
```

- 验证结果：
  - `shared_op_seq` 连续。
  - 按 seq 顺序检查时，前一次 `after` 与下一次 `before` 连续。
  - 未观察到两个 Task 同时基于同一个旧值完成更新。
  - 未观察到共享数据丢失更新。
  - 未观察到 Mutex 死锁。
  - Queue、Thread Flags、Semaphore 同时继续运行。

- 结论：
  - PASS。
  - Mutex 能够正确保护当前共享数据 Read-Modify-Write 临界区。
  - UART 日志顺序不能作为临界区实际调度顺序证据。
  - `shared_op_seq` 能够提供比日志打印顺序更可靠的操作顺序观测。
  - Mutex 用于共享资源互斥 / 所有权保护，与 Binary Semaphore 的任务同步职责不同。
  - 当前保持“临界区尽量短”的实现原则。

- 功能 checkpoint：
  - `c5bc54a`：`feat: establish RTOS mutex protection baseline`

- 边界：
  - 当前未专门验证 Priority Inheritance。
  - 当前未构造 Priority Inversion 场景。
  - 当前共享资源实验为软件变量，不代表所有复杂外设共享场景。


## TEST-20261007-03：M4 同步任务 Stack 调优与联合长期运行验证

- 目标：
  - 在 Queue、Thread Flags、Binary Semaphore、Mutex 同时运行条件下检查运行时资源。
  - 测量新增 Semaphore / Mutex Task 历史最小剩余 Stack。
  - 根据实测结果修正 Stack 安全余量。
  - 检查调整后的 FreeRTOS Heap 与长期运行稳定性。

- 初始同步任务 Stack 配置：
  - SemProducerTask：约 512 B。
  - SemConsumerTask：约 512 B。
  - MutexTaskA：约 512 B。
  - MutexTaskB：约 512 B。

- 初始长期运行测量：

```text
SemProFree=32 B
SemConFree=32 B
MutexAFree=8 B
MutexBFree=8 B
Heap=6104 B
MinHeap=6104 B
```

- 判断：
  - 32 B Semaphore Task Stack 余量过低。
  - 8 B Mutex Task Stack 余量不足以作为稳定工程 baseline。
  - 当前没有观察到 Stack Overflow，但配置缺少合理安全余量。

- 调整：
  - SemProducerTask：
    - CubeMX Stack Size：128 → 192。
    - 实际约 512 B → 768 B。
  - SemConsumerTask：
    - CubeMX Stack Size：128 → 192。
    - 实际约 512 B → 768 B。
  - MutexTaskA：
    - CubeMX Stack Size：128 → 256。
    - 实际约 512 B → 1024 B。
  - MutexTaskB：
    - CubeMX Stack Size：128 → 256。
    - 实际约 512 B → 1024 B。

- 调整后长期运行资源：

```text
HeartFree=384 B
UARTFree=488 B
M4ProdFree=808 B
M4ConsFree=496 B
M4EvtFree=528 B
M4WorkFree=528 B

SemProFree=288 B
SemConFree=288 B
MutexAFree=488 B
MutexBFree=520 B

Heap=4568 B
MinHeap=4568 B
```

- Heap 对比：
  - 调整前：6104 B。
  - 调整后：4568 B。
  - 差值：1536 B。
  - 四个 Task 新增 Stack 总量约为 1536 B。
  - Heap 实际变化与 Stack 配置变化一致。

- 联合运行观察：
  - Queue Sequence 持续连续。
  - Queue Count 正常保持为 0。
  - Thread Flags Set / Receive 持续对应。
  - Semaphore Producer / Consumer 周期同步持续正常。
  - Mutex `shared_op_seq` 和 `shared_value` 持续连续。
  - Current Free Heap 与 Minimum Ever Free Heap 保持一致。
  - 未观察到 Heap 持续下降。
  - 未观察到 HardFault。
  - 未观察到 Hang。
  - 未观察到不可解释 Reset。
  - 用户长期运行测试通过。

- 最终构建结果：

```text
RAM=21112 B / 128 KB = 16.11%
FLASH=33724 B / 1 MB = 3.22%

text=33620
data=96
bss=21016
dec=54732
```

- 结论：
  - PASS。
  - 初始同步 Task Stack 配置虽然能够运行，但安全余量不足。
  - 经过基于 High Water Mark 的 Stack 调优后，四个新增同步 Task 均恢复合理余量。
  - FreeRTOS Heap 变化与 Stack 增量一致。
  - Queue、Thread Flags、Semaphore、Mutex 当前能够长期联合稳定运行。
  - 当前 M4 同步机制阶段具备继续进入 Ring Buffer 的条件。

- 修复 checkpoint：
  - `c84fed8`：`fix: increase M4 synchronization task stack margins`

## TEST-20261016-01：M4 Ring Buffer Empty、Full、Wrap-around 确定性板级验证

- 目标：
  - 验证独立 Ring Buffer 的基本读写功能。
  - 验证 Empty 状态和空读返回行为。
  - 验证 Full 状态和满时拒绝写入行为。
  - 验证 Full 时已有数据及读写索引不会被破坏。
  - 验证 Read / Write Index 循环回绕。
  - 验证 FIFO 数据读取顺序。
  - 验证 `overflow_count` 累计溢出统计。

- 测试环境：
  - MCU：STM32F407VGT6。
  - RTOS：FreeRTOS + CMSIS-RTOS2。
  - 构建工具：CMake + Ninja + GNU Arm GCC。
  - 调试日志：USART2 + `debug_log`。
  - 当前分支：`feature/m4-rtos-communication-baseline`。
  - 功能 checkpoint：`f8c3e52`。
  - 测试方式：真实开发板运行。
  - 测试任务：临时复用 `SemProducerTask` 和 `SemConsumerTask`。

- Ring Buffer 配置：
  - 模块：`Inc/ring_buffer.h`、`Src/ring_buffer.c`。
  - 固定数组长度：8 B。
  - 有效数据容量：7 B。
  - 数据类型：`uint8_t`。
  - Read Index：`tail`。
  - Write Index：`head`。
  - Empty 条件：`head == tail`。
  - Full 条件：`(head + 1U) % RING_BUFF_SIZE == tail`。
  - 使用预留一个空槽的设计。
  - Full 时拒绝新数据写入。
  - Full 写入失败时增加 `overflow_count`。
  - Empty 读取失败时不修改输出数据。
  - 不使用动态内存。
  - Ring Buffer 核心模块不依赖 HAL / FreeRTOS。

- 测试组织：
  - 使用两个已有 Task 执行确定性测试。
  - 使用 CMSIS-RTOS2 Thread Flags 控制测试阶段。
  - 通过通知顺序避免生产者与消费者在同一测试阶段同时操作 Ring Buffer。
  - 测试完成后两个 Task 进入周期 Delay。
  - 该测试用于验证基础数据结构逻辑，不作为并发安全验收。

- Empty 测试：
  - 初始化 Ring Buffer。
  - 确认 `head = 0`、`tail = 0`。
  - 将输出变量预先设置为 `0xA5`。
  - 尝试从空缓冲区读取。
  - 期望返回 `RING_BUFF_ERROR_EMPTY`。
  - 期望输出变量保持 `0xA5`。
  - 期望 `RingBuffer_IsEmpty()` 返回 true。
  - 实际输出：

```text
[I][RBTEST] EMPTY PASS
```

- 结论：
  - PASS。
  - Empty 判断符合预期。
  - 空读没有错误修改调用者输出数据。

- Full 测试：
  - 连续写入 `0～6` 共 7 个字节。
  - 前 7 次写入期望全部成功。
  - 第 8 次尝试写入 `7`。
  - 期望返回 `RING_BUFF_ERROR_FULL`。
  - 期望 `overflow_count` 从 0 增加至 1。
  - 期望 Full 时 `head` 和 `tail` 保持不变。
  - 期望 `RingBuffer_IsFull()` 返回 true。
  - 实际输出：

```text
[I][RBTEST] FULL PASS, overflow=1
```

- 结论：
  - PASS。
  - Ring Buffer 能够正确识别 Full。
  - Full 时不会覆盖已有数据。
  - 溢出计数符合预期。

- Full 后读取验证：
  - Consumer 连续读取两个字节。
  - 期望依次获得 `0`、`1`。
  - 期望读取后 `head = 7`、`tail = 2`。
  - 实际输出：

```text
[I][RBTEST] FULL READ PASS
```

- 结论：
  - PASS。
  - 满缓冲区拒绝写入没有破坏原有 FIFO 数据。
  - 读取后能够释放缓冲区空间。

- Wrap-around 写入验证：
  - 在 `head = 7`、`tail = 2` 的条件下继续写入。
  - 写入数据 `7`、`8`。
  - 两次写入期望全部成功。
  - 写入索引预期变化：`7 → 0 → 1`。
  - 期望最终 `head = 1`、`tail = 2`。
  - 期望重新进入 Full 状态。
  - 期望 `overflow_count` 保持为 1。
  - 实际输出：

```text
[I][RBTEST] WRAP WRITE PASS, head=1 tail=2
```

- 结论：
  - PASS。
  - Write Index 能够正确循环回绕。
  - 回绕后 Full 判断正确。

- Wrap-around 读取验证：
  - 连续读取剩余 7 个字节。
  - 期望读取顺序为 `2、3、4、5、6、7、8`。
  - 期望 Read Index 正确循环回绕。
  - 期望最终 `head = 1`、`tail = 1`。
  - 期望 Ring Buffer 恢复 Empty。
  - 再次空读应返回 `RING_BUFF_ERROR_EMPTY`。
  - 实际输出：

```text
[I][RBTEST] WRAP READ PASS, head=1 tail=1
[I][RBTEST] Consumer test finished
[I][RBTEST] Producer test finished
```

- 结论：
  - PASS。
  - FIFO 数据顺序正确。
  - Read Index 回绕正确。
  - 读写索引最终一致。
  - 缓冲区正确恢复 Empty。

- 综合验收：

```text
EMPTY       PASS
FULL        PASS
FULL READ   PASS
WRAP WRITE  PASS
WRAP READ   PASS

overflow_count = 1
Final head     = 1
Final tail     = 1
```

- 最终结论：
  - PASS。
  - Ring Buffer 基本读写通过确定性板级验证。
  - Empty / Full / Wrap-around 全部通过。
  - FIFO 数据完整性在本次测试序列中符合预期。
  - 满时拒绝写入和溢出计数符合预期。
  - 可以将 M4 Ring Buffer 基础功能标记为已完成。

- 边界：
  - 当前采用单字节读写 API。
  - 当前测试使用 Thread Flags 串行协调读写阶段。
  - 未验证真正同时发生的 Producer / Consumer 数据访问。
  - 未验证 ISR → Task 并发访问。
  - 未验证内存可见性和原子访问条件。
  - 未验证覆盖旧数据模式。
  - 未验证 DMA Buffer Ownership。
  - 当前结果不代表已经实现线程安全或 ISR-safe Ring Buffer。
  - 当前测试不能代表 M4 Final Baseline 已完成。

- 功能 checkpoint：
  - `f8c3e52`：`feat: establish M4 ring buffer baseline`。
  - 已推送至 `origin/feature/m4-rtos-communication-baseline`。


## TEST-20261016-02：M4 Ring Buffer 测试期间多模块运行与资源观察

- 目标：
  - 观察 Ring Buffer 测试完成后其他 M4 模块的运行情况。
  - 测量 FreeRTOS Task Stack High Water Mark。
  - 检查 Current Free Heap 和 Minimum Ever Free Heap。
  - 检查是否出现明显的任务异常或资源持续下降。

- 测试条件：
  - 使用已经通过 Empty / Full / Wrap-around 的固件。
  - Ring Buffer 测试任务完成后保持存活并进入 Delay。
  - M4 Queue、Thread Flags、Mutex 和 UART 继续运行。
  - 当前 Semaphore 两个 Task 临时用于 Ring Buffer 测试。
  - 因此本次不能代表原 Binary Semaphore 行为已重新完成回归。

- 观察：
  - Ring Buffer 五项检查均输出 PASS。
  - Queue 接收序号从 1 连续增长至 46。
  - Queue 当前日志中未观察到 Sequence Gap。
  - Queue Get 后 Count 持续为 0。
  - Thread Flags Set / Receive 计数持续对应。
  - Thread Flags 当前事件位为 `0x00000001`。
  - Mutex A / B 共享数据更新连续。
  - UART 周期输出 `USART2 TX OK`。

- 实际日志：

```text
[I][M4Q] rx seq=46 value=460 tick=9002 count=0
[I][M4M] seq=11 A value=55->56
[I][M4M] seq=12 B value=56->66
[I][M4F] set event, count=9 flags=0x00000001
[I][M4F] event received, count=9 flags=0x00000001
[I][UART] USART2 TX OK
```

- 实际资源观察：

```text
HeartFree=384 B
UARTFree=488 B
M4ProdFree=808 B
M4ConsFree=496 B
M4EvtFree=504 B
M4WorkFree=528 B

SemProFree=248 B
SemConFree=256 B
MutexAFree=520 B
MutexBFree=520 B

Heap=4568 B
MinHeap=4568 B
```

- 资源分析：
  - 当前观察窗口中 Heap 与 MinHeap 均为 4568 B。
  - 与 M4.3 同步任务 Stack 调优后的 Heap 记录一致。
  - 未观察到 FreeRTOS Heap 进一步下降。
  - SemProducerTask 剩余 Stack 为 248 B。
  - SemConsumerTask 剩余 Stack 为 256 B。
  - 两个临时测试任务需要继续关注最坏路径 Stack 余量。
  - 当前没有重新测量新增代码的 Flash / RAM 构建大小，不沿用旧数据作为新版本结果。

- 稳定性观察：
  - 日志覆盖约 9 秒的运行窗口。
  - 当前窗口内未观察到 HardFault。
  - 未观察到 Hang。
  - 未观察到 Queue Sequence Gap。
  - 未观察到 Thread Flags 正常周期通知异常。
  - 未观察到 Mutex 共享数据覆盖。
  - 未观察到 Heap 持续下降。

- 结论：
  - PASS，针对本次短时多模块运行观察。
  - Ring Buffer 确定性测试完成后，Queue、Thread Flags、Mutex 和 UART 仍继续正常输出。
  - FreeRTOS Heap 当前观察值保持稳定。
  - 本次未执行完整长期稳定性与复位恢复验收。

- 未覆盖：
  - 原 Binary Semaphore 功能的本轮回归。
  - ISR → Task 通信。
  - Ring Buffer 并发安全。
  - M4 Final Baseline 长期运行。
  - NRST ×3。
  - Power-cycle ×3。
  - 新版本完整 Flash / RAM 占用对比。

- 功能 checkpoint：
  - `f8c3e52`：`feat: establish M4 ring buffer baseline`。


## TEST-20261018-01：M4 Semaphore 恢复及原通信模块回归验证

- 目标：
  - 将 M4.4 Ring Buffer 临时测试与原 `SyncSem` 同步路径隔离。
  - 恢复 `SemProducerTask` Release、`SemConsumerTask` Acquire 的行为。
  - 验证 Queue、原 Thread Flags、Mutex、UART 和运行时资源没有回归异常。

- 测试环境：
  - MCU：STM32F407VGT6。
  - FreeRTOS + CMSIS-RTOS2，USART2 + `debug_log`。
  - Branch：`feature/m4-rtos-communication-baseline`。
  - 修改位置：`Src/freertos.c`。
  - 关联功能 checkpoint：`c4c0721`：`fix: restore M4 semaphore task baseline`。

- 实施：
  - 保留已验证 Ring Buffer 的测试代码/记录，以编译开关隔离临时测试入口。
  - 恢复 Semaphore Producer / Consumer 的正确 Release / Acquire 角色，并使任务维持长期循环，不从任务入口返回。
  - 执行 Debug 构建、板级串口观察及 Stack / Heap 监控。

- 实际日志（节选）：

```text
[I][SEM] Consumer Waiting
[I][SYS] Producer Released
[I][SEM] Consumer Acquired
[I][SEM] Consumer Waiting
[I][M4Q] rx seq=16 value=160 tick=3002 count=0
[I][M4M] seq=3 A value=11->12
[I][M4M] seq=4 B value=12->22
[I][M4F] set event, count=3 flags=0x00000001
[I][M4F] event received, count=3 flags=0x00000001
```

- 实际资源采样：

```text
HeartFree=384 B    UARTFree=488 B
M4ProdFree=808 B   M4ConsFree=496 B
M4EvtFree=528 B    M4WorkFree=528 B
SemProFree=288 B   SemConFree=288 B
MutexAFree=520 B  MutexBFree=520 B
Heap=4568 B       MinHeap=4568 B
```

- 构建记录（Semaphore 恢复时）：FLASH=33724 B / 1 MB（3.22%）；RAM=21112 B / 128 KB（16.11%）。
- 验收：
  - Semaphore 连续等待/释放/获取：PASS。
  - Queue Sequence 连续、Mutex 共享数据连续、Task Flags 正常、UART 正常：PASS（提供的观察窗口）。
  - Stack/Heap 有有效实测值，观察中未出现 HardFault / Hang：PASS（测试窗口内）。
  - `git status` 和远程同步在 `c4c0721` 提交后确认 clean：PASS。

- 边界：
  - 此项测试专门验证 Semaphore 恢复，不等同于 M4 Final Integration。
  - Ring Buffer 的基础测试仍有效，但未在此轮声称重新执行并发安全实验。
  - 后续 M4ISR 新增 Worker 后必须重新测量 Heap 和 Stack。

## TEST-20261020-01：M4.5 TIM7 ISR → Thread Flags → Worker Task 板级功能验证

- 目标：
  - 建立真实硬件定时器中断到 FreeRTOS Worker 的最小通知链路。
  - 验证 TIM6 HAL Tick 不受 TIM7 影响。
  - 核对 NVIC 与 FreeRTOS ISR-safe API 约束。
  - 观察 `irq_count`、`received_count`、`notify_errors`。

- 测试环境：
  - STM32F407VGT6，FreeRTOS + CMSIS-RTOS2，USART2 debug logger。
  - Branch：`feature/m4-rtos-communication-baseline`。
  - 新增模块：`Inc/m4_isr.h`、`Src/m4_isr.c`。
  - TIM7 自动生成：`Inc/tim.h`、`Src/tim.c`、IRQ Handler 和 HAL 回调集成。
  - TIM6 作为 HAL 1 ms Timebase；SysTick 作为 FreeRTOS Kernel Tick。
  - `TIM7` Timer Clock=84 MHz，Prescaler=8399，ARR=999，更新间隔 100 ms。
  - TIM7 NVIC 抢占优先级 5；`configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY=5`；`configPRIO_BITS=4`；NVIC Grouping=4-bit 抢占优先级。

- 关键路径：

```text
TIM7 update IRQ
  -> TIM7_IRQHandler() / HAL_TIM_IRQHandler(&htim7)
  -> HAL_TIM_PeriodElapsedCallback() / TIM7
  -> M4ISR_OnTim7ElapsedFromISR()
  -> osThreadFlagsSet(worker_handle, M4_ISR_TIM7_FLAG)
  -> M4IsrWorkerTask / osThreadFlagsWait(osWaitForever)
  -> Worker 计数和 Task Context 日志
```

- 设计约束：
  - ISR 不调用同步 `LOG_xxx()`、`osDelay()` 或阻塞 API。
  - `HAL_IncTick()` 仅位于 TIM6 分支；TIM7 回调不影响 HAL Tick。
  - 新模块初始化及内部启动结果采用专属枚举状态码；统计查询接口 `uint32_t M4ISR_GetWorkerStackFree(void)` 返回数据值。
  - Worker 配置 Stack=1024 B，创建后由 Worker 在正常 Task context 中启动 TIM7。

- 构建：
  - `cmake --build --preset Debug --clean-first` 完成 43/43，ELF / HEX / BIN 成功生成。
  - FLASH=34748 B（3.31%）；静态 RAM=21192 B（16.17%）。
  - `git diff --check` 无输出。

- 实际板级日志：

```text
[I][M4ISR] irq=30 received=30 errors=0
[I][M4ISR] irq=40 received=40 errors=0
[I][M4ISR] irq=50 received=50 errors=0
[I][M4ISR] irq=60 received=60 errors=0
```

- 实际结果：
  - TIM7 每 100 ms 产生事件的配置满足 10 Hz 目标；日志中计数持续增长，未见通知错误。
  - 截取的四个统计采样点中 IRQ 数与 Worker 接收数相等。
  - 原 M4Q 观察 `seq=12..31` 连续，Count=0；M4F 正常对应；Semaphore 持续唤醒；Mutex 共享值连续；UART 周期输出正常。

- 验收：
  - TIM7 ISR → CMSIS-RTOS2 Thread Flags → Worker 基础功能：PASS。
  - 原有 M4 模块在所提供窗口内无明显回归：PASS。
  - IRQ-safe API 优先级约束源码/配置检查：PASS。

- 边界：
  - Thread Flags 可能合并重复 Set；低负载 `irq == received` 不证明所有负载都能无损计数。
  - 事件通知实现不代表 Ring Buffer ISR / Task 共享数据已验证。
  - 不在此记录中声称测得精确中断服务延迟或最坏响应时间。

- 功能 checkpoint：`adf5d5e`：`feat: establish M4 ISR to task notification baseline`（用户确认已推送远程）。

## TEST-20261020-02：M4.5 持续运行与 FreeRTOS Stack / Heap 观察

- 目标：
  - 在 ISR Worker 与 Queue、原 Thread Flags、Semaphore、Mutex、UART 并行运行的状态下检查持续通知和系统资源。
  - 记录 Worker Task High Water Mark、Current Free Heap 和 Minimum Ever Free Heap。

- 测试条件：
  - TIM7 IRQ 10 Hz，M4ISR Worker Stack 配置 1024 B。
  - 使用 SYS 任务周期资源监测日志。
  - 用户后续明确确认“运行测试均通过”；当前对话未附最终运行分钟数和结束时的完整 IRQ/Heap 日志，不补写未经提供的精确值。

- 中间窗口资源采样（连续两轮一致）：

```text
[I][SYS] HeartFree=384 B UARTFree=480 B M4ProdFree=808 B M4ConsFree=496 B
[I][SYS] M4EvtFree=528 B M4WorkFree=528 B Heap=3432 B MinHeap=3432 B
[I][SYS] SemProFree=288 B SemConFree=288 B MutexAFree=520 B MutexBFree=520 B
[I][SYS] ISRWorkerFree=520 B
```

- 前后资源对比：
  - M4ISR 增加前（Semaphore 恢复阶段）：Free Heap=4568 B。
  - M4ISR 增加后（本轮采样）：Free Heap=3432 B、Minimum Ever Free Heap=3432 B。
  - 差值：1136 B。与 Worker 1024 B Stack + 对象及分配开销方向一致，但尚不逐字节拆分 RTOS 对象成本。
  - Worker 历史最小剩余 Stack=520 B，Semaphore 两 Task 最小剩余均为 288 B，需要持续观察后续异常路径。

- 运行结论：
  - 用户报告后续持续运行测试全部通过；当前已提供的日志采样没有观察到异常复位、HardFault、Hang 或 Heap 降低。
  - 现有日志支持所示时段资源稳定，不外推为系统级所有场景的长期可靠性证明。
  - 该项可作为 M4.5 基线验收依据，不替代 M4 Final Integration。

- 未覆盖 / 未附证据：
  - 长期运行结束时的准确 `irq/received/errors` 最终记录。
  - M4 完整联合最终 NRST ×3 / Power-cycle ×3。
  - Ring Buffer SPSC 真正并发访问测试。
  - 高负载条件下同一 Thread Flag bit 合并量化。

- 功能 checkpoint：`adf5d5e`。


## TEST-20261027-01：M4 Ring Buffer 基础测试与通信模块同机联合验证

- 目标：
  - 验证此前独立通过的 Ring Buffer Empty/Full/Wrap-around/FIFO 基础测试能与 M4 Queue、Thread Flags、Semaphore、Mutex 和 TIM7 ISR → Task 链路在同一固件中运行。
  - 检查临时集成模式下 Ring Buffer 阶段测试完成后，原 Semaphore Task 能继续稳定工作。

- 测试环境：
  - STM32F407VGT6；FreeRTOS + CMSIS-RTOS2；USART2 调试日志。
  - 本轮采用**临时修改的 `Src/freertos.c`**：在 Semaphore Producer/Consumer Task 入口先执行 Ring Buffer 分阶段测试，通过后分别进入原 `SyncSem` Release/Acquire 无限循环。
  - 此临时结构仅用于联合验证，**不是建议长期保留的正式任务职责划分**；不将其等同于下一个测试中的无阶段同步 SPSC。

- 执行与真实日志（节选）：

```text
[I][M4ISR] TIM7 started
[I][RBTEST] EMPTY PASS
[I][RBTEST] FULL PASS, overflow=1
[I][RBTEST] FULL READ PASS
[I][RBTEST] WRAP WRITE PASS, head=1 tail=2
[I][RBTEST] WRAP READ PASS, head=1 tail=1
[I][RBTEST] Consumer test finished
[I][SEM] Consumer Waiting
[I][RBTEST] Producer test finished
[I][SYS] Producer Released
[I][SEM] Consumer Acquired
[I][M4ISR] irq=120 received=120 errors=0
[I][M4Q] rx seq=65 value=650 tick=12801 count=0
```

- 模块回归：
  - Ring Buffer：Empty、Full、Full Read、Wrap Write、Wrap Read 五项 PASS；Full 后 `overflow_count=1`，Final head/tail 均为 1。
  - Semaphore：进入永久 Release / Acquire 循环后保持正常。
  - Queue：提供的窗口中 `seq=1..65` 连续，`value=seq×10`，`count=0`。
  - Task Flags：`set event` 和 `event received` 对应；输出先后顺序可能受调度和日志机制影响，不以串口行序证明真实调度因果顺序。
  - Mutex：共享值 `0 -> 1 -> 11 -> ...`，至 `seq=16` 可见 `value=88`，每次 A:+1、B:+10。
  - TIM7：至 `irq=120 received=120 errors=0`，该统计窗口没有观察到通知错误。

- 连续 SYS 采样：

```text
HeartFree=384 B    UARTFree=480 B
M4ProdFree=808 B   M4ConsFree=496 B
M4EvtFree=528 B    M4WorkFree=528 B
SemProFree=248 B   SemConFree=256 B
MutexAFree=520 B  MutexBFree=520 B
ISRWorkerFree=520 B
Heap=3432 B        MinHeap=3432 B
```

- 测试结论：
  - **PASS：** Ring Buffer 基础自检与其他已完成的 M4 任务在同一运行中正常执行，用户明确确认长期运行测试通过。
  - 日志展示至 12.8 秒左右的计数窗口，但用户未附长期运行终点的准确分钟数/最终日志；不凭此窗口计算长期验收时长。
  - 此处不证明两个任务无阶段同步地同时读写 Ring Buffer；真正并发测试证据见 `TEST-20261027-02`。
  - 不替代最终正式固件（取消临时测试入口）的回归、NRST ×3 或 Power-cycle ×3。

## TEST-20261027-02：M4 Ring Buffer Task ↔ Task SPSC 50,000 元素并发专项验证

- 目标：
  - 补齐 M4 关闭前 Ring Buffer 真正 **Single Producer / Single Consumer** 并发数据传输验证。
  - 在不使用逐元素 Thread Flags/Mutex 串行握手的情况下，验证 FIFO 严格顺序、数据完整性、满载重试、空缓冲重试和环形索引回绕。
  - 检查新增并发测试对原 M4 模块、FreeRTOS Stack 和 Heap 的影响。

- 测试环境与实现：
  - STM32F407VGT6 + FreeRTOS/CMSIS-RTOS2，`feature/m4-spsc-concurrency-verification`。
  - 修改 `Inc/ring_buffer.h`、`Src/ring_buffer.c` 使用 C11 `_Atomic` `head/tail` 索引和 acquire/release 读写；`buffer[8]` 的元素类型为 `uint32_t`，有效容量 7 元素（28 B）。
  - 新增 `Inc/m4_spsc_test.h`、`Src/m4_spsc_test.c` 两个独立 SPSC Task；CMake 构建开关 `M4_ENABLE_SPSC_TEST` 默认 OFF，本轮压力测试明确以测试固件启用该功能。
  - Producer 连续发送递增序号 1..50000；Consumer 逐项验证；Full 时重试**当前同一元素**，不覆盖缓冲区中的有效数据；无数据可读时 Empty 重试。
  - Heap 仍为 3432 B，与 SPSC 任务采用静态分配设计相符；该采样本身不能替代源码级动态/静态分配审查。

- 真实启动和最终日志：

```text
[I][M4ISR] TIM7 started
[I][SPSC] START total=50000 capacity=7 elements
[I][SPSC] PASS sent=50000 recv=50000 full=7064 empty=7419
[I][SPSC] overflow=7064 elapsedTicks=7501
```

- 并发专项统计：

| 指标 | 实测值 | 判读 |
| --- | ---: | --- |
| 成功发送元素数 | 50000 | 全部递增元素发送成功 |
| 成功接收元素数 | 50000 | 与发送数一致，程序序列校验 PASS |
| Full 写入拒绝/重试次数 | 7064 | 正常背压，测试选择重试而非丢样 |
| Empty 读取重试次数 | 7419 | Consumer 实际遇到空缓冲 |
| `overflow_count` | 7064 | 与失败写入尝试次数一致 |
| 耗时 | 7501 OS ticks | 本项目 1 kHz Tick 下约 7.501 s；非硬实时性能保证 |
| 目标环容量 | 7 × `uint32_t` | 物理 8 槽，空出一槽 |

- 关键判断：`full=7064` 不是“最终丢失 7064 个数据”，因为 Producer 保留被拒绝的当前值并在可用时重试；`sent=recv=50000` 且有 PASS 序列校验结果。若改成不重试/覆盖策略，需另外定义真实业务丢样统计。

- 与其他 M4 任务共同运行的串口观察（截取）：

```text
[I][M4Q] rx seq=1 value=10 tick=1 count=0
[I][M4ISR] irq=10 received=10 errors=0
[I][M4F] set event, count=1 flags=0x00000001
[I][M4F] event received, count=1 flags=0x00000001
[I][M4M] seq=1 A value=0->1
[I][M4M] seq=2 B value=1->11
[I][M4ISR] irq=70 received=70 errors=0
[I][M4Q] rx seq=40 value=400 tick=7802 count=0
[I][SYS] Producer Released
[I][SEM] Consumer Acquired
```

- SYS 运行时观测（测试前后所展示的连续采样值一致）：

```text
[I][SYS] HeartFree=384 B UARTFree=480 B M4ProdFree=808 B M4ConsFree=496 B
[I][SYS] M4EvtFree=528 B M4WorkFree=528 B Heap=3432 B MinHeap=3432 B
[I][SYS] SemProFree=288 B SemConFree=288 B MutexAFree=520 B MutexBFree=520 B
[I][SYS] ISRWorkerFree=520 B
[I][SYS] SpscPFree=876 B SpscCFree=444 B
```

- Git 记录：
  - 用户开始测试前从干净工作区创建 `feature/m4-spsc-concurrency-verification` 分支。
  - 修改 4 个已跟踪文件 `CMakeLists.txt`、`Inc/ring_buffer.h`、`Src/ring_buffer.c`、`Src/freertos.c`，新增 2 个测试文件；`git diff --check` 无输出。
  - 2026-10-27 用户确认 `d93665e (HEAD, origin/feature/m4-spsc-concurrency-verification)`，提交说明 `feat: verify M4 ring buffer SPSC concurrency baseline`，工作区 clean。
  - 父 M4 分支最新已知 `405b9ab`（M4.5 文档 checkpoint）；尚未收到 SPSC → M4 PR 已合并的结果。

- 验收：
  - Task ↔ Task SPSC 50,000 元素顺序与完整性：**PASS（一次可见板级运行）**。
  - Full / Empty 负载场景与 Overflow 计数一致性：**PASS**。
  - 同机 M4 Queue、Semaphore、Mutex、Thread Flags、TIM7 ISR 在可见观察窗口运行正常：**PASS（该窗口）**。
  - 资源采样：Heap / MinHeap 稳定，SPSC P/C Stack 均有剩余；不能据此保证全部未来异常路径安全。

- 未覆盖：
  - 该记录未提供 SPSC 专项 NRST ×3 和 Power-cycle ×3 的三次逐次结果。
  - 该记录未提供 SPSC 测试 OFF 时正式固件的独立 clean build/烧录回归证据。
  - 该记录不证明 ISR ↔ Task 数据流、DMA Buffer Ownership、MPSC/MPMC、极限高频吞吐或最坏端到端延迟。
  - `7501 ticks` 是本次单次传输耗时，不能据此宣称长期稳定性测试耗时就是 7.5 秒。

## TEST-20261027-03：M4 最终正式固件关闭检查

- 目标：确认 SPSC 专项固件和最终正式固件不会混淆，并为 M4 → main 合并建立可复现退出条件。
- 前置：`d93665e` 已提交并推送独立 SPSC 分支；M4 父分支最近已知为 `405b9ab`，没有收到合并成功的用户反馈。
- 步骤：
  1. 如尚未执行，在 `M4_ENABLE_SPSC_TEST=ON` 下 NRST ×3 / 完全断电上电 ×3，每次确认 SPSC PASS 和核心任务正常。
  2. 显式配置 `cmake --preset Debug -DM4_ENABLE_SPSC_TEST=OFF` 并 `cmake --build --preset Debug --clean-first`。
  3. 烧录正式固件，确保不出现 `[SPSC] START`，Queue/Flags/Semaphore/Mutex/TIM7 ISR 正常，记录新的 Stack / Heap。
  4. 审查 SPSC 分支的六个文件并经 PR 合入 M4；更新本地 M4 分支，再 clean build / 板级回归。
  5. 整理文档与 Git checkpoint，待 M4 关闭验收确实完成后再通过 PR 合入 main。


## TEST-20261028-01：M5-P0 清理前后 30 秒 UART 与 FreeRTOS 资源对比

- 目标：验证移除 M4 演示任务后，正式 UART 输出量和 FreeRTOS 动态 Heap 占用确实下降，并保存可复核的前后对比。
- 硬件与环境：STM32F407VGT6 + FreeRTOS/CMSIS-RTOS2；USART2 同步日志；清理前 Git 起点 `e793039`，M5 分支 `feature/m5-adc-timer-dma-baseline`。
- 方法：清理前后分别采集约 30 秒 USART2 日志，读取 `osThreadGetStackSpace()`、`xPortGetFreeHeapSize()` 和 `xPortGetMinimumEverFreeHeapSize()`；不将 ELF RAM 大小误记为 FreeRTOS Heap。
- 清理前日志证据（2026-10-28 用户提供的原始 30 秒记录，882 行）：

```text
[I][M4Q] rx seq=1 value=10 tick=1 count=0
[I][M4ISR] TIM7 started
[I][SPSC] START total=50000 capacity=7 elements
[I][SPSC] PASS sent=50000 recv=50000 full=7064 empty=7419
[I][SYS] HeartFree=384 B UARTFree=480 B M4ProdFree=808 B M4ConsFree=496 B
[I][SYS] M4EvtFree=528 B M4WorkFree=528 B Heap=3432 B MinHeap=3432 B
```

- 清理后完整 30 秒日志（用户提供，共 9 行）：

```text
[I][UART] USART2 TX OK
[I][SYS] HeartFree=384 B UARTFree=872 B
[I][SYS] Heap=13504 B MinHeap=13504 B
[I][UART] USART2 TX OK
[I][SYS] HeartFree=384 B UARTFree=520 B
[I][SYS] Heap=13504 B MinHeap=13504 B
[I][UART] USART2 TX OK
[I][SYS] HeartFree=384 B UARTFree=520 B
[I][SYS] Heap=13504 B MinHeap=13504 B
```

- 对比数据：

| 指标 | 清理前 | 清理后 | 变化 |
| --- | ---: | ---: | --- |
| UART 日志行数（约 30 秒） | 882 | 9 | 减少 873 行，约 98.98% |
| 平均 UART 日志行数/s | 29.4 | 0.3 | 降低约 98.98% |
| FreeRTOS Current Free Heap | 3432 B | 13504 B | 增加 10072 B |
| Minimum Ever Free Heap（记录窗口） | 3432 B | 13504 B | 增加 10072 B |
| HeartBeat 栈剩余 | 384 B | 384 B | 保持一致 |
| UART 栈剩余 | 480 B（旧窗口） | 最低可见 520 B | 两次不同固件窗口 |
| M4 演示日志 | 大量存在 | 未出现 | 清理后观测为 0 |

- 任务数量：用户明确确认清理后实际应用任务为 2（`HeartBeatTask`、`UARTTask`）；不把 FreeRTOS Idle / Timer Service Task 混入该数量。
- 验收：**PASS（30 秒观察窗口）**；输出量显著下降，运行时 Free Heap 增加，系统未出现原 M4 演示日志。
- 边界：旧固件观察中 `[SPSC] START/PASS` 表明当次烧录的是启动 SPSC 专项的固件；新固件不出现 SPSC 日志仅证明观察窗口未执行该测试，不取代单独的 `ON/OFF` 双配置重建与任务检查；30 秒测试不证明长期内存无泄漏、ADC DMA 实时性或极限负载安全。

## TEST-20261028-02：M5-P0 Debug 构建与生成代码差异审查

- 目标：验证删除实验任务后代码能够编译链接，同时控制 CubeMX 重新生成引起的无关 EOL Diff。
- 起点：`e793039`，分支 `feature/m5-adc-timer-dma-baseline`；修改范围为 `.ioc`、`freertos.c`、`main.c`、`m4_ipc` 和 `m4_isr` 相关文件。
- 实际命令：`cmake --build --preset Debug`；构建输出 `[2/2] Linking C executable ...; Generating HEX/BIN files and printing firmware size`，未见编译或链接报错。
- 固件大小：RAM `21128 B / 128 KB = 16.12%`，FLASH `27916 B / 1 MB = 2.66%`，CCMRAM `0 B / 64 KB`；ELF `text=27812`、`data=96`、`bss=21032`、`dec=48940`。
- `.ioc` 真实修改：`FREERTOS.Tasks01` 从 6 个应用任务减少至 HeartBeat / UART 两项；移除 `SyncSem` 与 `SharedDataMutex`。
- Git Diff 审查：CubeMX 生成后曾有 57 个修改文件；恢复第三方 FreeRTOS 源文件和确认的 EOL-only 变化后，用户给出的 `git status --short` 还剩 11 个修改文件；`git diff --ignore-space-at-eol --stat` 显示 7 个文件存在非行尾空白差异（28 行新增 / 938 行删除）；`git -c core.safecrlf=false diff --check` 无输出。
- TIM6/TIM7：`Inc/tim.h`、`Src/tim.c`、`Src/stm32f4xx_hal_timebase_tim.c` 忽略行尾空白后无 Diff；不能据此宣称 TIM7 `.ioc` 配置已删除，HAL TIM6 时基的最终行为以板级运行回归为补充证据。
- 验收：**PASS（当前增量 Debug 构建 / 静态 Diff 审查）**。
- 未覆盖：没有 `--clean-first` 独立构建输出；尚未收到最终仅保留 7 个修改文件的 Git 状态、暂存区审查及功能 Commit / Push 记录。`core.safecrlf=false` 在此仅用于单条 Diff 检查，不作为仓库永久配置调整。

## TEST-20261028-03：M5-P0 双任务正式运行态 NRST 与 Power-cycle 回归

- 目标：确认移除 M4 实验任务后，双应用任务固件可在复位与完全断电后稳定恢复，并持续提供 UART / FreeRTOS 资源监控。
- 条件：已烧录 M5-P0 清理后的 Debug 固件；USART2 输出 `[UART] USART2 TX OK` 和 `[SYS] HeartFree/UARTFree/Heap/MinHeap`；用户确认实际应用任务数为 2。
- 测试操作：
  1. NRST 连续 3 次。
  2. 完全断电重新上电 Power-cycle 连续 3 次。
- 提供的重启窗口日志节选：

```text
[I][UART] USART2 TX OK
[I][SYS] HeartFree=384 B UARTFree=872 B
[I][SYS] Heap=13504 B MinHeap=13504 B
[I][UART] USART2 TX OK
[I][SYS] HeartFree=384 B UARTFree=520 B
[I][SYS] Heap=13504 B MinHeap=13504 B
```

- 运行指标：HeartBeat 栈剩余 384 B；UART 栈高水位日志先出现 872 B、部分后续采样为 520 B；Heap / MinHeap 均为 13504 B。用户确认六次启动输出正常，未报告 M4 演示日志、Hang 或 HardFault。
- 观察说明：原始粘贴文本个别复位日志前有 `€` 字符，之后 UART 行完整；该现象不足以单独证实固件错误，也没有按六次测试逐次附加完整起止时间戳。不凭片段计算每次上电耗时。
- 验收：6 次复位/断电回归，不外推为连续长时间工业级可靠性或 DMA 采集验证。
- Git/归档：功能与文档提交尚无新 Hash；待导入更新文档并执行暂存审核、Commit、Push。

## TEST-20261028-04：M5-P0 功能与文档 Git 归档确认

- 目标：验证 M5-P0 运行时任务清理与对应文档形成可回溯且远程同步的独立提交。
- 用户实际命令：`git status`、`git log -5 --oneline --decorate`、`git branch -vv`。
- 结果：`942fcc3 refactor: remove legacy M4 demo tasks and simplify runtime logging`；`e7f525c docs: record M5-P0 runtime cleanup verification`；`feature/m5-adc-timer-dma-baseline` 与 `origin/feature/m5-adc-timer-dma-baseline` 同为 `e7f525c`，工作区 `nothing to commit, working tree clean`。
- 对照：清理前 `m5-pre-cleanup-20261028` 标签及 main 均在 `e793039`。
- 结论：**PASS（M5-P0 Git 功能/文档归档）**。
- 边界：此为当时的 Git 状态快照，不表示其后 ADC 开发的工作区仍然干净。

## TEST-20261028-05：M5-P1～P2 ADC/TIM2 TRGO/DMA 基础链路与全量程电压变化

- 目标：验证 TIM2 硬件周期触发 ADC1 Regular Conversion，DMA Circular 依次写入缓冲区，Half/Full 回调通知 FreeRTOS 采集任务，UART 输出电位器电压变化。
- 硬件：STM32F407VGT6；10 kΩ 电位器连接 3.3 V/GND，滑动端连接 PA1（ADC1_IN1），避免 PA0/WKUP 复用冲突；未提供同步万用表读数。
- 关键配置：HCLK 168 MHz，APB1 Timer Clock 84 MHz；TIM2 内部时钟、Slave Mode Disable、TRGO Update Event、PSC=8399、ARR=199，设计更新 50 Hz / 20 ms；ADC1 Channel1、12-bit、External Trigger TIM2 TRGO Rising、Continuous Conversion Disabled；ADC Clock 配置 21 MHz、Sampling Time 84 Cycles；DMA2 Stream0、Peripheral-to-Memory、Circular、Half Word / Half Word、Memory Increment Enabled、FIFO Disabled、DMA IRQ 优先级 5 / Sub 0。
- 代码链：在 `StartAcquisitionTask()` 先 `HAL_ADC_Start_DMA()`，再 `HAL_TIM_Base_Start()`，Buffer 为 `uint16_t adc_buffer[20]`；HAL ADC Half/Full Callback 计数并设置 Thread Flags，采集任务分别对 10 个样本求平均，按 3300 mV 假定参考值换算；UART 每约 10 秒摘要输出。
- 第一次有效窗口：电压 `1438 → 619 → 1441 → 1987 mV`，Half / Full 分别由 `23/22`、`48/47` 至 `73/72`，Error 始终 0；另一段计数重新从 `23/22` 开始，属于不同启动窗口，不能合并做单次累计。
- 全量程旋钮测试九条采样：`2, 612, 1065, 1451, 2250, 2974, 3287, 3285, 3286 mV`；最大端三点波动范围 2 mV。Half 从 23 增至 223，Full 从 22 增至 222，每相邻约 10 秒报告分别增加 25 次，Error 皆 0。
- 频率核对：同一种 Half（或 Full）事件每完成一个 20 元素循环才再次产生，理论间隔约 400 ms；日志间增量 +25 与约 10 秒的监控周期、设计 50 Hz 一致。用户口述平均输出约 9 秒，且没有精确时间戳，**不能单凭该日志声明计时精度已精密标定**。
- 实验期间构建：`cmake --build --preset Debug` 成功；RAM `21432 B (16.35%)`、FLASH `35404 B (3.38%)`、CCMRAM `0`。短时 `Heap=MinHeap=12368 B`、HeartFree `384 B`、UARTFree 最低 `512 B`。
- 结论：**PASS（硬件触发、DMA 回调、FreeRTOS 通知与模拟电压变化的基础功能）**。
- 边界：未测量 PA1 实际输入电压 / ADC 绝对精度；未证明全部原始样本绝对不丢失或最坏情况下无覆盖。

## TEST-20261029-01：M5-P3 DMA 回调与采集任务处理计数对比、人工延时压力测试

- 目标：在现有双半区 DMA Circular + Thread Flags 基线上，观察采集任务处理是否跟上回调、简单 Late 检测是否对故意加大的处理延迟产生响应。
- 代码：保留 `adc_half_count` / `adc_full_count`、新增 Half/Full Processed 计数；在 DMA 回调记录各自 Tick、处理相应 Buffer 半区前比较 Tick 差，超过/达到 200 Tick 时累计 `adc_late_count`。人为 `osDelay()` 放在 `osThreadFlagsWait()` 成功返回后、实际读取 Buffer 之前。Tick 与毫秒的对应关系依赖工程 `configTICK_RATE_HZ`，日志未附该宏的直接输出。
- 条件：DMA 20 元素，单次 Half/Full 各 10 个，设计 50 Hz；用户使用 0、50、250 Tick 三组延迟测试。

| 组别 | 延时参数 | 最后 Half（Processed/Callback） | 最后 Full（Processed/Callback） | 最后 Late | ADC Error | 判定 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| A | 0 Tick | 73/73 | 72/72 | 0 | 0 | 正常负载下未观察到滞后 |
| B | 50 Tick | 72/73 | 72/72 | 0 | 0 | 轻度延迟未触发超时；瞬时 Half 差 1 |
| C | 250 Tick | 72/73 | 71/72 | 87 | 0 | 故意超时注入检出 Late 增长 |

- C 组 Late 依次记录 `27 → 57 → 87`；Half/Full 任务处理与回调计数仅差 0～1 次，未呈现持续扩大差距。不能据此认定发生了永久丢块；也不能以计数基本相等就认定未覆盖旧样本。
- 机制解释：Thread Flags 相同 bit 可合并；DMA Circular 不会等待任务读取完才覆盖旧半区；`ADC Error=0` 不代表软件数据完整性正常。当前 Tick 检测用的是最近一次对应回调的时间戳，重复回调可能更新 Tick，因此属于简化的超时风险观察，而非严格逐块可追踪验证。
- 资源：三组日志中的 Heap/MinHeap 均为 `12368 B`，HeartFree `384 B`、UARTFree 后续最低观测 `512 B`。
- 结论：**PASS（人工处理超时检测有效、正常/轻延时条件下本次未观察到超时）**；**不作逐样本无丢失或实际覆盖次数声明**。

## TEST-20261029-02：M5-P3 正常模式恢复、Debug 构建与 FreeRTOS 资源回归

- 目标：确认压力测试的 250 Tick 人为延时已移除，采集链回到正式运行态，DMA 回调、任务处理与超时统计恢复正常。
- 实际命令：`cmake --build --preset Debug`；输出 `[2/2] Linking C executable ...`，生成 ELF/HEX/BIN；无报告的编译/链接错误（增量构建，非 `--clean-first`）。
- 固件大小：RAM `21448 B / 128 KB = 16.36%`；FLASH `35680 B / 1 MB = 3.40%`；CCMRAM `0`；ELF `text=35576`、`data=96`、`bss=21352`、`dec=57024`。
- USART2 连续三次状态：

```text
[I][ADC] Voltage=3288 mV Error=0
[I][DMA] Half=23/23 Full=22/22
[I][DMA] Late=0
[I][ADC] Voltage=3284 mV Error=0
[I][DMA] Half=48/48 Full=47/47
[I][DMA] Late=0
[I][ADC] Voltage=3286 mV Error=0
[I][DMA] Half=73/73 Full=72/72
[I][DMA] Late=0
```

- 资源：`Heap=12368 B MinHeap=12368 B`（三次相同）；`HeartFree=384 B`；`UARTFree=824 B` 首次、后续 `512 B`。LED / UART 运行正常（用户实测）。
- 结论：**PASS（正常采集回归、增量 Debug 构建）**。
- 边界：这三次快照只能证明本轮观察窗口内无计数不匹配与 Late；不能证明所有强干扰情形下绝对无丢样。

## TEST-20261029-03：M5-P5 长时间运行与 NRST/Power-cycle 重启验证

- 目标：验证恢复无人工延时的基础采集固件，在用户执行的持续运行与复位操作后仍可正常工作。
- 实际操作与结果：明确确认长时间运行 **PASS**；NRST ×3 **PASS（3/3）**；完全断电后 Power-cycle ×3 **PASS（3/3）**。
- 已知板级状态：恢复常规采集的串口窗口 `Error=0`、`Late=0`，Half/Full 已处理次数与回调次数一致、Heap/MinHeap 均为 `12368 B`。用户未附长时间运行全过程的逐时日志，也未提供准确持续分钟数或全部六次复位逐次原始串口记录。
- 结论：**PASS（用户报告的既定长时间运行及六次复位回归）**。
- 边界：不得将该记录写为“精确 30 分钟测试”“全天无丢样”或工业级安全/可靠性认证；最坏场景的逐样本完整性仍需更严格证据。

## TEST-20261101-01：M6-P1 CubeMX RX DMA + IDLE 配置与 Git EOL 差异收敛

- 目标：在 `feature/m6-baseline` 上添加 USART2 RX DMA/IRQ，保证 M6 有效修改可审计，不混入 CubeMX 行尾噪音。
- 起点：用户已确认 `30b0072` 为 M5 PR #6 Merge HEAD，分支 `feature/m6-baseline` 初始与 `main`/对应远程引用同步且工作区 clean。
- 关键配置：USART2 PD5/TX、PD6/RX，115200/8N1；RX DMA1 Stream5 Channel4、Peripheral-to-Memory、Normal、Byte 对齐、Memory Increment；开启 USART2 与 DMA1 Stream5 IRQ。HAL Timebase/FreeRTOS 及既有资源不作为本阶段修改目标。
- 方法：CubeMX 生成后比较 `git diff --stat`、`git diff --ignore-space-at-eol --stat`、`git diff --check`、`git status -sb`；确认 HAL/FreeRTOS 等非目标变更属于 EOL/生成噪音并按备份/审核方式清理。
- 实际结果：最终仅 5 个预期修改文件：`Inc/stm32f4xx_it.h`、`STM32F407_Industrial_Platform.ioc`、`Src/dma.c`、`Src/stm32f4xx_it.c`、`Src/usart.c`；`5 files changed, 78 insertions(+), 1 deletion(-)`；`git diff --check` 无输出。
- 结论：**PASS（M6-P1 生成文件 Diff 收敛及基础配置证据）**。
- 边界：本条不是 M6-P2 完整功能 Git 提交/推送确认；没有本轮最终 Debug Clean Build 的直接命令输出，不标记其独立通过。

## TEST-20261101-02：M6-P2 Normal DMA + IDLE/TC 不定长接收与边界长度

- 目标：验证 USART2 RX DMA Normal + IDLE 完成事件、64 B TC 边界和 ISR → Queue → UARTTask 数据交接。
- 环境：STM32F407VGT6、USART2 115200/8N1、USB-TTL 3.3 V、DMA1 Stream5 Channel4 Normal、64 B RX Buffer；FreeRTOS CMSIS-RTOS2 消息队列按值传递。
- 方法：单独发送 HEX 数据并比对长度、事件类型及字节顺序；任务记录 `m6_last_size`、`m6_last_event`、`m6_last_data` 与接收次数。
- 实际结果：1 B (`01`)、4 B (`00 55 AA FF`)、6 B (`01 02 03 04 05 06`)、32 B (`00..1F`) 的短包/二进制数据显示完整，Event=2（IDLE）；64 B (`00..3F`) 内容顺序完整，Event=0（TC）。用户另外明确报告 31 B 和 63 B 测试通过，未提供独立原始日志片段。
- 基础观察：正常间隔收发阶段 `Drop=0`、`StartFail=0`；尚无严格逐字节发送/消费总量测量。
- 结论：**PASS（已测试长度与不定长 DMA RX 功能基线）**。
- 边界：本项不证明无间隔连续流的端到端零丢字节；Normal DMA 在 IDLE/TC 后需要重新启动，不等于 Circular DMA。

## TEST-20261101-03：M6-P2 错误统计修正及 11 次正常 ASCII 通信负向对照

- 目标：证明正常 RxEvent 不再误触发错误记录，排除软件 FE/ORE 自检对真实错误计数的污染。
- 修正前缺陷：错误记录函数误放进普通 RxEvent 回调，导致 `[RXE] Total` 与正常消息次数共同增长，`Last=0x00000000`。
- 修正：用户确认已将记录函数调用从普通接收路径移除；关闭模拟 FE/ORE 自检，烧录/重新启动进行正常收发。
- 方法：USART2 115200/8N1，串口助手 ASCII 模式发送文本 `01 02 03 04`（含 3 个空格，共 11 B）11 次；逐次检查接收内容和错误计数。
- 典型记录：

```text
[I][RXM] Size=11 Event=2 Count=11 Drop=0 StartFail=0
[I][RXE] Total=0 PE=0 NE=0 FE=0 ORE=0 DMA=0 Last=0x00000000
[I][RXM] 30 31 20 30 32 20 30 33
[I][RXM] 20 30 34
```

- 实际结果：11 次接收均按顺序完整显示 ASCII HEX 数据，`Count` 从 1 累加到 11，始终 `Drop=0 StartFail=0 Total=0`；未报告新增 FE/ORE/NE/PE/DMA 硬件错误。
- 结论：**PASS（正常收发与错误计数语义修正的负向对照）**。
- 边界：此测试只证明正常条件下未发生误计数，不是 FE/ORE 真实故障注入测试或 UART 错误后自动恢复验证。

## TEST-20261101-04：M6-P2 8 格与 64 格 Queue 连续 ASCII 压力对照

- 目标：用相同长文本发送模式量化消息队列入队失败与 RAM 开销，并确认此类软件丢弃与硬件 UART 错误统计应分别解读。
- 环境：USART2 115200/8N1、DMA1 Stream5 Normal、64 B Buffer、UARTTask 周期性日志；8 格与 64 格两组分别运行。PC 串口工具使用 ASCII 发送由 `01 02 ... 10` 重复构成的长字符串。
- 负载：两份原始日志各包含 13 次 `SEND ASCII`，每条记录正文 3599 字符，按日志文本统计总计 46787 字符/组。仅说明发送工具显示的有效文本规模，不等同于已证明 MCU 接收到全部字节；两组起始 `Count` 已非零，不可直接使用末次计数反推出准确漏字节数。

| 项目 | Queue 深度 8 | Queue 深度 64 |
| --- | ---: | ---: |
| 最后可见已处理 `Count` | 747 | 753 |
| 最后可见入队失败 `Drop` | 49 | 0 |
| `StartFail` | 0 | 0 |
| `[RXE] Total`/PE/NE/FE/ORE/DMA | 全部 0 | 全部 0 |
| Heap / MinHeap | 11704 / 11704 B | 7672 / 7672 B |
| UARTFree 最低可见值 | 344 B | 336 B |

- 对比：增加 56 个队列元素，Free Heap 减少 `11704−7672=4032 B`，即 `4032/56=72 B`/元素，符合一个携带 64 B 内容与元数据的队列项及其分配开销的预期量级。
- 主要发现：8 格组已确认软件入队失败；64 格组在同类可见负载中没有检测到 Queue Put 失败，表明扩容能缓解此阶段瞬时背压。两组 `StartFail=0` 和硬件错误计数全零，不等于 UART 连续流无丢字节。
- 结论：**PASS（背压/扩容因果对照与资源测量）**；**FAIL/未达标（若以 8 格队列的零丢弃或现阶段连续流端到端无损为目标）**。64 格只可写作本轮 Queue Drop=0，不能写成绝对零丢字节。
- 后续：M6-P3 引入 Circular DMA + 独立 `uint8_t` Ring Buffer；记录 DMA 回调报告字节数、缓存写入、消费和拒绝字节数；用已知总长度与序号/CRC 的原始二进制序列验证端到端完整性。

## TEST-20261112-01：M6-P3 Circular DMA 跨界和长流字节总量

- 归档日期：2026-11-12。计数验证依据 2026-11-11 的发送和板端日志。
- 目标：验证 256 B DMA 接收区跨界与连续输入下的发送、接收、缓存和消费总量。
- 环境：STM32F407VGT6，USART2 115200/8N1，DMA1 Stream5 Channel4 Circular，软件环 1024 格、有效 1023 B。
- 方法：手动分别发送两次 257 B。10 KiB 和 50 KiB 分别从零计数开始，以 HEX 模式或 PowerShell 串口脚本单次发送，停发后等待 `Pending=0`。
- 实际结果：257 B 两次累计 `0 → 257 → 514 B`。10 KiB 的发送记录解码为 10240 B，与测试文件一致。50 KiB 脚本报告发送 51200 B。两组最终 `Observed=Buffered=Consumed` 分别为 10240 和 51200，`Drop=Pending=StatsErrors=0`。
- 对照：早期 `SEND ASCII` 日志的 30719 B 对应带空格的 HEX 文本字符数。本条验收使用后续的 HEX/原始字节发送证据。
- 结论：**PASS（257 B 跨界与 10/50 KiB 单次长流计数）**。内容与顺序见 `TEST-20261112-02`。

## TEST-20261112-02：M6-P3 长流逐字节内容、顺序与单字节错误检出

- 目标：验证 UARTTask 按序消费测试数据，并检出指定位置的数据改变。
- 方法：使用种子 `0x13579BDF` 的 xorshift32 序列。每轮复位后发送一个文件，校验状态跨读取块持续推进。负向用例在 51200 B 副本中将第 65 字节由 `39` 改为 `38`。

| 用例 | Observed / Buffered / Consumed / CheckedBytes | MismatchBytes | Drop / Pending / StatsErrors |
| --- | ---: | ---: | ---: |
| `m6_stream_10240.bin` | 10240 B | 0 | 0 / 0 / 0 |
| `m6_stream_51200.bin` | 51200 B | 0 | 0 / 0 / 0 |
| `m6_stream_51200_flip_byte65.bin` | 51200 B | 1 | 0 / 0 / 0 |

- 资源：可见快照 HeartFree 384 B、UARTFree 480 B、Heap/MinHeap 12368 B。
- 结论：**PASS（两种原始长度的内容与顺序、单字节错误检出）**。
- 范围：以上为已发送文件及当次板级条件的结果。实际线路间隔、最坏回调时延与长期稳定性需单独测量。

## TEST-20261112-03：M6-P3 字节环溢出、旧数据保留及继续接收

- 目标：验证环满拒绝新字节、丢弃量准确、已缓存数据保持顺序，以及恢复消费后的继续接收。
- 方法：测试固件在第一次读环前等待首次接收，然后暂停消费约 2 s。发送 `m6_overflow_2048.bin`（原始序列前 2048 B），在消费前抓取 `[OVF]`，恢复后等待排空。保持同一次运行，发送 `m6_recovery_257.bin`（原始序列第 1024～1280 字节），沿用期望序列状态。

| 时点 | Observed | Buffered | Consumed / Checked | DropBytes | Pending | MismatchBytes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 满环，消费前 | 2048 | 1023 | 0 | 1025 | 1023 | — |
| 恢复消费后的中间快照 | 2048 | 1023 | 256 | 1025 | 767 | 0 |
| 首轮排空 | 2048 | 1023 | 1023 | 1025 | 0 | 0 |
| 恢复发送 257 B 后排空 | 2305 | 1280 | 1280 | 1025 | 0 | 0 |

- 实际结果：`2048 − 1023 = 1025 B` 与丢弃量一致。前 1023 B 比较全部通过。恢复段缓存、消费和校验各增加 257 B，新增丢弃 0 B，全部 `[DAR]` 快照 `StatsErrors=0`。
- 资源：恢复测试中 HeartFree 384 B、UARTFree 456 B、Heap/MinHeap 12368 B。
- 结论：**PASS（软件环满策略、丢弃记账与同次运行恢复接收）**。正式提交 `3136142` 的 `M6_OVERFLOW_TEST=0U`，用户确认关闭暂停后 Debug 构建通过。UART/DMA 硬件错误后的自动恢复属于后续验收。


## TEST-20261121-01：M6-P4 T08 恢复重试成功与耗尽的软件故障分支

- 记录日期：2026-11-21；原始日志采集日期未单独提供。
- 目标：区分恢复重试中“先失败后成功”和“全部失败耗尽”的状态机分支，不以重试计数代替真实数据校验。
- 环境：M6 USART2 RX DMA 错误恢复测试固件；T08-A/T08-B 为软件受控故障模拟。
- 方法：分别控制恢复尝试结果，检查 `State/Err/LastErr/Retry/StartOK/AttemptFail/Exhausted` 和诊断计数。

| 用例 | State | Retry | StartOK | AttemptFail | Exhausted | 其他证据 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| T08-A 两次失败后成功 | 0 | 3 | 1 | 2 | 0 | `Err=1 LastErr=0x00000004 Gap=1 PreStart=1` |
| T08-B 三次失败耗尽 | 4 | 3 | 0 | 3 | 1 | `Err=1 LastErr=0x00000004 Gap=1 PreStart=0` |

- 结果：T08-A 最终返回运行态；T08-B 停在失败态，没有把耗尽当作成功。两轮诊断 `AbortWait=BusyWait=AbortRx=0`。
- 结论：**PASS（恢复控制状态机的两条软件模拟分支）**。
- 边界：该项不是硬件 FE/ORE/DMA 注入，也未单独验证恢复后的字节完整性。

## TEST-20261121-02：M6-P4 T09 ORE 错误分类与恢复启动

- 记录日期：2026-11-21；原始日志采集日期未单独提供。
- 目标：核对 ORE 错误标志、恢复尝试及最终接收状态。
- 方法：按此前 T09 ORE 故障测试流程触发并读取 `[M6RX]/[M6DIAG]/[M6ERR]` 快照。
- 实际结果：`State=0 Err=1 LastErr=0x00000008`；`Retry=1 StartOK=1 AttemptFail=0 Exhausted=0 Gap=1`；`PE=0 NE=0 FE=0 ORE=1 DMA=0`；`PreStart=1 UReady=1 DReady=1`。
- 故障轮数据统计：`ObservedByte=0 WritedByte=0 ConsumedByte=0 CheckedBytes=0 MismatchBytes=0`。
- 结论：**PASS（ORE 标志分类及恢复启动控制路径）**。
- 边界：本条独立日志没有故障后有效负载，不据此断言这一次 ORE 之后逐字节 771 B 无误。后续独立的正常数据回归见 `TEST-20261121-05`。

## TEST-20261121-03：M6-P4 T10-A NE 软件模拟错误分类及恢复

- 记录日期：2026-11-21；原始日志采集日期未单独提供。
- 目标：验证 NE 错误的**软件模拟**分类与自动恢复分支。
- 方法：执行 NE 软件故障用例，查看错误分类、恢复状态和 16 B 统计。
- 实际结果：`State=0 Err=1 LastErr=0x00000002`；`Retry=1 StartOK=1 AttemptFail=0 Exhausted=0 Gap=1`；`PE=0 NE=1 FE=0 ORE=0 DMA=0`；`PreStart=1 UReady=1 DReady=1`；`ConsumedByte=16 PendingByte=0 StatsErrors=0 CheckedBytes=16 MismatchBytes=16`。
- 结论：**PASS（NE 软件模拟的错误分类与恢复启动）**；**内容校验不作为本项通过证据**。
- 边界：尚未核实该 16 B 使用的发送文件及 PRBS32 checker 状态偏移，不能将 `MismatchBytes=16` 直接解释为 UART 硬件传输错误，也不能宣称其逐字节通过。用户明确暂不要求真实 NE 硬件注入。

## TEST-20261121-04：M6-P4 FE 连续错误恢复及后续数据校验

- 记录日期：2026-11-21；FE 故障及后续数据测试由用户确认完成，原始采集日期未单独提供。
- 目标：验证 FE 错误分类、发生后恢复启动，以及已知序列在恢复后的正确接收。
- 已有故障阶段证据：此前 FE 测试记录显示连续三次错误后 `Err=3 LastErr=0x00000004 Retry=3 StartOK=3 AttemptFail=0 Exhausted=0 Gap=3`；表明错误分类及该窗口内的三次启动成功，未发生耗尽。
- 已有数据阶段证据：用户确认 FE 恢复测试和随后的 PRBS32 数据校验完成；已提供过 771 B 回归 `ObservedByte=WritedByte=ConsumedByte=CheckedBytes=771`，`DropByte=PendingByte=StatsErrors=MismatchBytes=0`。
- 结论：**PASS（按用户已确认的 FE 恢复流程和 771 B 数据回归范围）**。
- 证据解释：FE 注入阶段的 `Err/Retry/StartOK` 与重启/新测试运行中的零错误数据快照是不同阶段证据，不宣称单个零错误快照出现了 FE；未提供物理波形、恢复耗时或最坏故障间隔的上界。

## TEST-20261121-05：M6 UART RX DMA 771 B PRBS32 正常数据回归

- 记录日期：2026-11-21；串口日志未附单独采集时间戳。
- 目标：以 3 × 257 B 的已知 PRBS32 数据检查 Circular DMA → 字节 Ring Buffer → UARTTask 的接收、写入、消费与内容校验闭环。
- 方法：发送分包数据，停止发送后观察多轮 `[DAR]/[M6RX]/[M6DIAG]/[M6ERR]` 与 FreeRTOS 资源摘要；每次快照均保持同一计数结果。

| 统计项 | 实际结果 |
| --- | ---: |
| `ObseredByte`（日志原拼写）/ `WritedByte` | 771 B / 771 B |
| `ConsumedByte` / `PendingByte` | 771 B / 0 B |
| `CheckedBytes` / `MismatchBytes` | 771 B / 0 B |
| `DropByte` / `StatsErrors` | 0 / 0 |
| `State` / `Err` / `LastErr` | 0 / 0 / `0x00000000` |
| `Retry` / `StartOK` / `AttemptFail` / `Exhausted` / `Gap` | 全为 0 |
| `PE` / `NE` / `FE` / `ORE` / `DMA` | 全为 0 |
| `HeartFree` / `UARTFree` | 384 B / 376 B |
| `Heap` / `MinHeap` | 12368 B / 12368 B |

- 结论：**PASS（本次正常态 771 B PRBS32 端到端计数和内容回归）**。观察窗口未出现新的数据不匹配或统计增长。
- 重要边界：`Err=0 Retry=0` 说明此日志处于无已计入错误的测试阶段，本项**本身**不是 FE/ORE 故障触发证据。`UReady=0 DReady=0 DMAR=0 DMA_EN=0` 与本轮成功收数并存，可能与诊断采样口径有关；仅凭快照无法判定真实 DMA 运行状态，需核对源码及采样时点。当前未提供关闭全部测试宏并烧录正式版后的最终独立回归日志。

## TEST-20261121-06：M6-P4 T11-A DMA 错误回调软件模拟（观察记录，专项暂缓）

- 记录日期：2026-11-21；此条不纳入本轮正式 DMA 故障验收。
- 既有观察：软件回调模拟中 `State=0 Err=1 LastErr=0x00000010`；`Retry=1 StartOK=1 AttemptFail=0 Exhausted=0 Gap=1`；`PE=0 NE=0 FE=0 ORE=0 DMA=1`；`AbortRx=1 PreStart=1`。16 B 测试片段的 `CheckedBytes=16 MismatchBytes=16`，没有核实输入向量与校验期望偏移。
- 当前决定：根据本轮要求，**DMA 专项测试暂缓，不评为 PASS**；仅保留上述已有软件路径观察，不能外推真实 DMA TE/DME/FE 中断、异步 Abort 完成竞态、再次接收完整性或最坏恢复时间。


## TEST-20261126-01：M7-P0 运行时清理、ByteRingBuffer 模块化与基础功能回归

- 记录日期：2026-11-26。
- 目标：验证从 `Src/freertos.c` 抽离 `byte_ring_buffer.c/.h`、移除 M6 临时测试/故障注入代码与 M4 死文件、收敛日志输出后，M1～M6 已建成的核心运行链路（LED、FreeRTOS 三任务、DebugLog、M5 ADC DMA、M6 USART2 Circular DMA 接收）保持正常且无回归。
- 环境：STM32F407VGT6，FreeRTOS + CMSIS-RTOS2，CMake + Ninja + GNU Arm GCC；分支 `feature/m7-baseline`，代码提交 `88c3712`（清理前标签 `m7-pre-cleanup-20261121`）。
- 构建验证：`cmake --build build/Debug --clean-first` 完成 `45/45`，0 warning / 0 error，生成 ELF/HEX/BIN：
  - RAM：`23000 B / 128 KB`（`17.55%`）
  - CCMRAM：`0 B / 64 KB`（`0.00%`）
  - FLASH：`42448 B / 1 MB`（`4.05%`，`text=42344 B`、`data=96 B`、`bss=22904 B`）
- 方法：烧录正式 Debug 固件后执行连续 3 次 NRST 复位观察：
  1. 首次启动（第一次复位前）：向 USART2 分 4 次发送共 16 B 数据（4 × 4 B），并旋转 PA1 电位器改变输入电压；
  2. 第一次复位后（第二次复位前）：向 USART2 分 2 次发送共 8 B 数据（2 × 4 B），保持电位器位置观察电压；
  3. 第二次复位后（第三次运行窗口）：不做外部输入，观察默认空载启动与 5 秒周期摘要。
- 实际结果（串口日志摘录）：

```text
[I][SYS] StackFree Heart=384 UART=640 Acq=816 B
[I][SYS] Heap=12368 B MinHeap=12368 B
[I][ADC] V=1 mV Late=0 Err=0
[I][RX] Obs=0 Con=0 Drop=0 State=0 Err=0
[I][RX] recv=4 B
[I][SYS] StackFree Heart=384 UART=328 Acq=816 B
[I][SYS] Heap=12368 B MinHeap=12368 B
[I][ADC] V=2060 mV Late=0 Err=0
[I][RX] Obs=16 Con=16 Drop=0 State=0 Err=0
```

| 观测项 | 实测结果 |
| --- | --- |
| 周期摘要输出 | 每 5 秒 4 行（`[SYS]`×2、`[ADC]`、`[RX]`），清晰无截断 |
| `HeartFree` / `UARTFree` / `AcqFree` | `384 B` / `328 B`（首条格式化前为 `640 B`，首次 `vsnprintf` 后稳定为 `328 B`） / `816 B` |
| `Heap` / `MinHeap` | `12368 B` / `12368 B`（三次运行全程稳定） |
| M5 ADC 电压变化与超时/错误 | `0～3 mV -> 1201/1197 mV -> 2059/2060 mV`，复位后持续读出 `2057～2059 mV`；全程 `Late=0 Err=0` |
| M6 USART2 接收与统计 | 轮 1：`4×4 B -> Obs=16 Con=16`；轮 2：`2×4 B -> Obs=8 Con=8`；轮 3：`Obs=0 Con=0`；全程 `Drop=0 State=0 Err=0` |
| NRST ×3 恢复 | 3 次复位后计数清零、三任务与外设均正常恢复 |

- 结论：**PASS（M7-P0 清理基线构建、日志收敛、ADC 采样、短包 UART DMA 接收与 NRST ×3 回归）**。
- 边界：本轮回归仅测试了 4 B 短包（累计 16 B / 8 B）与 NRST ×3，未重跑 257 B 跨界长流、软件环溢出恢复、硬件错误注入或完全断电重新上电 ×3；上述专项能力沿用 M6-P3/P4 历史验收结论，不在本条重复宣称。

## TEST-20261201-01：M7 USART3 RS485 短包内容与 Circular DMA 回绕验证

- 记录日期：2026-12-01。
- 环境：STM32F407VGT6 + MAX3485 + USB-RS485，USART3 115200/8N1，DMA1 Stream1 Channel 4 Circular 256 B。USART2 输出日志，十六进制诊断开启。
- 方法：短包用例发送四次 `55 AA 00 FF 01 23 45 67`。独立复位后启动跨界用例，连续两次发送 `00 01 … FE FF A5`（每次 257 B），两次之间不复位。
- 实际结果：

| 用例 | 字节内容核对 | 最终统计 |
| --- | --- | --- |
| 4 × 8 B | 偏移 0、8、16、24 均为原始 8 B | `Obs=32 Con=32 Drop=0 State=0 Err=0` |
| 2 × 257 B | 两轮均按序收到 `00…FF A5`。第一次在累计偏移 256 收到 `A5`。第二次在偏移 511/512/513 收到 `FE/FF/A5` | `Obs=514 Con=514 Drop=0 State=0 Err=0` |

- 两次 257 B 发送各出现 `m7_recv=256 B` 与 `m7_recv=1 B`。当前每轮任务最多消费 4 × 64 B，内容按累计偏移对齐。十六进制打印开启时 UARTTask 历史最小剩余栈 216 B，Heap/MinHeap 均为 12368 B。
- 结论：**PASS**。已验证这两种输入下的接收内容、顺序和 256 B DMA 回绕。

## TEST-20261203-01：M7 RS485 两轮换向与 3 B + 5 B 拆分回包

- 记录日期：2026-12-03。
- 环境：USART3 115200/8N1，MAX3485，PD15 控制 EN，USB-RS485 端对端收发，USART2 输出统计，十六进制打印关闭。UARTTask 每收齐 8 B 原样回发。
- 方法：复位后依次发送下面的两组完整输入并读取回包，再分两段发送第三组。首段到达后确认接收统计变化且尚无第三次发送日志。

| 输入 | PC USB-RS485 收到 | 观测 |
| --- | --- | --- |
| `55 AA 00 FF 01 23 45 67` | 同一组 8 B | `OK=1 Fail=0` |
| `10 32 54 76 98 BA DC FE` | 同一组 8 B | `OK=2 Fail=0`，累计 RX 16 B |
| `55 AA 00`，随后 `FF 01 23 45 67` | 仅在后 5 B 到齐后收到 `55 AA 00 FF 01 23 45 67` | 首段后 `Obs=19 Con=19`，后段到齐 `OK=3 Fail=0 Len=8` |

- 最终 `R7X Obs=24 Con=24 Drop=0 State=0 Err=0`，同一测试日志中 `R6X Err=0`、ADC `Late=0 Err=0`。任务历史最小剩余栈 Heart/UART/Acq = 384/280/816 B，Heap/MinHeap = 12368/12368 B。
- 结论：**PASS**。三次回包内容匹配，第二次请求验证了第一次发送后恢复接收。第三次验证 8 B 测试帧能跨任务循环累计。
- 边界：阶段为功能回包基线。精确 EN 时序、连续满速吞吐、1 Mbps、USART3 错误恢复及 Modbus RTU 另测。

## TEST-20261204-01：M7 USART2/USART3 共用 DMA RX 搬运回归

- 记录日期为 2026-12-04。测试分支为 `feature/m7-baseline`，使用 USART2 USB-TTL 和 USART3 MAX3485 + USB-RS485，两路均为 115200/8N1。
- `HAL_UARTEx_RxEventCallback()` 按串口读取各自的 DMA 写入位置，再调用 `UartDmaRx_Copy()`。两路各自维护 DMA 缓冲区、软件字节环、游标、接收计数和错误状态。

| 用例 | 实测结果 | 判定 |
| --- | --- | --- |
| USART2 短包 | 两轮 `2 × 4 B` 分别从 `Obs=Con=0` 累计到 `8`。独立复位后做 `4 × 4 B`，在同一次运行中得到 `0 → 4 → 8 → 12 → 16`。期间 `R7X Obs=Con=0`。 | PASS（接收与消费计数） |
| USART3 短包 `4 × 4 B` | `R7HEX` 偏移 `0、4、8、12` 均为 `01 02 03 04`，最终 `R7X Obs=Con=16`。期间 `R6X Obs=Con=0`。 | PASS |
| USART3 回绕 `2 × 257 B` | 两轮之间未复位，各收到 `00…FF A5`。累计 `Obs=Con` 先到 `257`，再到 `514`。按偏移比对 514 B，没有缺失、重复或不匹配。偏移 `255/256/257` 为 `FF/A5/00`，`511/512/513` 为 `FE/FF/A5`。该轮十六进制打印和 8 B 回包均开启。 | PASS |
| USART3 整包 `2 × 8 B` | PC 端依次收到 `55 AA 00 FF 01 23 45 67` 和 `10 32 54 76 98 BA DC FE`。板端 `Obs=Con` 依次为 `8、16`，`R7TX OK` 依次为 `1、2`。 | PASS |
| USART3 拆分 `3 B + 5 B` | 发出 `55 AA 00` 后，PC 接收区仍为前两帧共 16 B，板端 `Obs=Con=19`，没有新增 `R7TX`。补发 `FF 01 23 45 67` 后，PC 新增 `55 AA 00 FF 01 23 45 67`，累计 24 B。板端最终 `Obs=Con=24`，`R7TX OK=3 Fail=0 Len=8`。 | PASS |

- 各用例的接收摘要均记录 `Drop=0 State=0 Err=0`。ADC `Late=0 Err=0`，Heap/MinHeap 为 `12368 B`，回绕测试中 UARTTask 历史最小剩余栈为 `192 B`。
- 宿主验证通过。宿主 GCC 对当前 `freertos.c` 的语法检查通过。先前用实际搬运函数和字节环验证了 262144 组位置与剩余空间组合，并通过两路交替调用检查。
- 诊断配置下的板级功能回归为 **PASS**。USART2 短包以字节计数验收。USART3 接收错误恢复、持续满载与 EN 精确时序另测。

### 最终配置复测

- 恢复默认 `M7_RX_HEX_DUMP=0U`。用户确认本地 Debug 编译、烧录、USART2 短包以及 USART3 整包和拆分回包均通过。
- 最终配置的板级复测为 **PASS**。两轮 257 B 回绕的逐字节证据见上表的诊断配置测试。
