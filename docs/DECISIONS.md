# 决策记录

> 唯一回答：为什么这么设计？
> 更新时机：发生会影响后续实现的重要决策时。已生效的决策不静默改写；需要变化时新增决策并说明替代关系。

## DEC-20260906-01：确定仓库根目录

- 状态：已接受
- 决策：以 `STM32F407_Industrial_Platform/` 作为 Git 仓库根目录。
- 原因：使固件项目及其文档形成独立、边界清晰的版本库。
- 影响：外层 `My_Project/` 不纳入本仓库历史。

## DEC-20260906-02：采用命令行构建工具链

- 状态：已接受
- 决策：使用 STM32CubeMX 生成工程，CMake 配置构建，Ninja 执行构建，GNU Arm Toolchain 编译，STM32CubeProgrammer/ST-LINK 烧录与调试。
- 原因：构建流程清晰、可复现，减少对单一 IDE 工程文件的依赖。
- 影响：后续必须验证 CubeMX 生成结果、CMake 配置和命令行构建，而不能只验证 IDE 内构建。

## DEC-20260906-03：固件层只使用 STM32 HAL

- 状态：已接受
- 决策：STM32 外设代码必须使用 HAL；不使用 SPL，除非明确要求否则不使用 LL。
- 原因：统一硬件抽象方式，避免多套外设库混用造成维护和学习成本。
- 影响：不直接修改 HAL 源码，优先使用 HAL 标准回调与用户模块扩展。

## DEC-20260906-04：先建立裸机基线再引入 FreeRTOS

- 状态：已接受
- 决策：M1 先验证时钟、基础 GPIO、UART 和下载运行链路，M2 再引入 FreeRTOS。
- 原因：先建立 Known Good Baseline，可减少 RTOS bring-up 时的变量数量。
- 影响：M1 不实现正式 RTOS 业务任务。

## DEC-20260906-05：项目管理文档单一职责

- 状态：已接受
- 决策：路线、状态、周计划、每日事实、决策、错误、测试和知识缺口分别记录在独立文件中。
- 原因：避免同一事实散落和相互冲突，便于按更新时机维护。
- 影响：新增内容前先判断它回答哪个唯一问题。

## DEC-20260906-06：保留首次提交的原作者邮箱

- 状态：已接受
- 决策：不重写已推送的首次提交；该提交保留原邮箱，后续提交使用当前全局配置的 Gmail 地址。
- 原因：已有提交内容与作者身份有效，没有必要为了邮箱变化重写公开的 Git 历史。
- 影响：首次提交与后续提交的作者邮箱不同，但提交者名称保持 `wwu`；不执行 amend 或强制推送。

## DEC-20260908-01：以天空星 STM32F407VGT6 高配版作为硬件基线

- 状态：已接受
- 决策：项目目标 MCU 使用 STM32F407VGT6、LQFP-100；HSE 为 8 MHz，LSE 为 32.768 kHz；用户 LED 使用 PB2/BOOT1 且高电平点亮；调试串口使用 USART2 的 PD5/PD6；ST-LINK V2 通过 SWD 和 NRST 调试。
- 原因：以上配置已经通过开发板原理图、引脚分配图、厂商资料、MCU 数据手册和实物信息交叉核对。
- 影响：原先文档中的 STM32F407ZGT6 假设被本决策替代；CubeMX 必须选择 STM32F407VGT6，不得沿用 LQFP-144 器件配置。
- 供电约束：外部 12 V 必须先降压为稳定 5 V 后接入板端 5 V，设备共地，不同时由 USB 或 ST-LINK 供电。

## DEC-20260920-01：FreeRTOS 与 HAL 使用独立系统时基

- 状态：已接受
- 决策：进入 M2 后，将 STM32 HAL Timebase 从 SysTick 迁移到 TIM6；SysTick 专门用于 FreeRTOS Kernel Tick。
- 原因：FreeRTOS 需要 SysTick 支持任务延时、超时和调度时间基准；将 HAL 1 ms Tick 独立到 TIM6，可以避免 HAL 时基与 RTOS Tick 职责混杂，并保持 HAL 超时与时间函数正常工作。
- 影响：后续必须保留 TIM6 作为 HAL Timebase，不能将其随意分配给普通业务功能；SysTick、PendSV 和 SVC 的实现应以 FreeRTOS/CMSIS-RTOS2 port 为准，不手工重复定义。

## DEC-20260920-02：M2 采用 CMSIS-RTOS2 并分阶段建立调度基线

- 状态：已接受
- 决策：FreeRTOS 应用层接口使用 CMSIS-RTOS2；M2 按“单任务验证 → 双任务验证 → 优先级与资源验证 → 通信与同步”的顺序推进。
- 原因：分阶段引入功能可以控制变量数量，使每个 Git checkpoint 都对应一个经过真实硬件验证的工程状态；CMSIS-RTOS2 与当前 CubeMX 生成方式一致，并提供统一的任务管理接口。
- 影响：在完成基础调度、优先级、Task Stack 和 heap 验证前，不提前引入 Queue、Mutex、DMA、ADC、RS485 或 Modbus 等功能。

## DEC-20260927-01：M3 采用统一同步 UART 日志模块和 Mutex 保护策略

- 状态：已接受
- 决策：
    - 应用 Task 的调试输出统一通过 debug_log 模块和 LOG_DEBUG / LOG_INFO / LOG_WARN / LOG_ERROR 接口。
    - 日志模块通过初始化参数获取 UART Handle，使用静态共享日志 buffer，并使用 CMSIS-RTOS2 Mutex 保护“日志格式化 + UART 阻塞发送”的完整事务。
    - 日志全局开关和等级过滤采用编译期预处理裁剪。
    - M3 暂不引入独立 LogTask、Queue、DMA 或异步日志。
- 原因：
    - 多个 Task 直接调用同一个 UART 和共享格式化资源会产生共享资源竞争。
    - 统一日志入口可以隔离业务任务与底层 UART 实现，同时便于统一日志等级、错误处理、资源裁剪和后续替换输出后端。
    - M3 保持同步阻塞实现可以控制变量数量，在进入更复杂任务间通信和异步机制前先建立可验证的稳定基础。
- 影响：
    - 后续业务 Task 不应为了普通调试输出继续散落直接调用 HAL_UART_Transmit()。
    - 当前日志模块负责 UART 调试输出的格式化和互斥访问。
    - 当前 LOG_xxx() 仅用于正常 Task / Thread context，不作为 ISR-safe API。
    - 后续若引入异步 LogTask、Queue、UART DMA 或其他日志后端，应建立新的设计决策并说明对本决策的扩展或替代关系。
    - 新增重要日志调用路径后仍需重新检查 Task Stack、FreeRTOS Heap、Flash 和静态 RAM 成本。

## DEC-20260929-01：扩展为 M0～M15 的数据采集与多总线通信路线

- 状态：已接受
- 决策：
    - 项目长期定位调整为“基于 STM32F407VGT6 + FreeRTOS 的工业实时数据采集与多总线通信平台”。
    - M0～M3 已完成历史保持不变，M4 成为当前阶段。
    - M5 升级为 ADC + Timer + DMA 数据采集子系统。
    - 新增 M10 CAN、M11 Bootloader / IAP、M12 Watchdog / Reset Cause / Fault Diagnostics。
    - 原 M10 上位机链路、M11 系统联调、M12 项目收尾依次顺延为 M13、M14、M15。
    - 后续严格按 M4 → M5 → M6 → M7 → M8 → M9 → M10 → M11 → M12 → M13～M15 的依赖顺序推进。
- 原因：先建立 RTOS 数据传递和 ISR/Task 边界，再逐步增加实时采集、串行通信、多总线、升级和可靠性能力，能够控制变量数量，使每个阶段保持可运行、可验证和可解释。
- 影响：
    - 当前不实现 CAN、Bootloader、ADC DMA、Watchdog 或 HardFault Diagnostic，只记录后续目标、依赖和验收标准。
    - 不预设 ADC/CAN/RS485 引脚、采样通道、Timer、Flash 分区或未确认的外部硬件。
    - CAN 当前只规划 CAN 2.0 / bxCAN 基础，不加入 CAN FD、UDS、J1939 或 CANopen。
    - 第一版 Bootloader 不加入 Secure Boot、加密、数字签名、双 Bank、A/B Firmware 或网络 OTA。
    - Linux 只作为两年内逐步补充的开发与用户态基础能力，不进入 STM32 项目里程碑，也不加入 Linux Kernel 源码学习。

## DEC-20260930-01：M4 应用层 IPC 独立模块化并优先使用按值 Queue

- 状态：已接受
- 决策：
    - M4 Task 间通信与同步实验集中在独立 `m4_ipc` 应用模块中，不继续将具体通信逻辑堆入 CubeMX 生成的 `freertos.c`。
    - `freertos.c` 主要负责 RTOS 初始化入口和调用 `M4Ipc_Init()`。
    - M4 应用层 RTOS 对象优先使用 CMSIS-RTOS2 API 在用户模块中程序化创建。
    - 用户模块源码通过根目录 `CMakeLists.txt` 加入构建，不将用户源码长期维护在 CubeMX 生成的 `cmake/stm32cubemx/CMakeLists.txt` 中。
    - 第一版结构化 Queue 使用小型结构体按值传递，不使用指针消息。
- 原因：
    - 随着 Queue、Notification、Semaphore、Ring Buffer 以及后续采集任务增加，如果所有实现继续堆入 `freertos.c`，应用层职责会迅速混杂。
    - 独立模块能够保持 CubeMX 生成代码与用户业务逻辑边界清晰。
    - 程序化创建 RTOS 对象便于直接理解和控制 CMSIS-RTOS2 对象属性。
    - 第一版 Queue 使用按值结构体能够避免过早引入 Buffer 生命周期和指针所有权问题。
- 影响：
    - M4 后续 Notification 和 Semaphore 实验继续优先保持在应用模块边界内。
    - Ring Buffer 作为通用数据结构应进一步独立为单独模块，而不是与 RTOS IPC 实现耦合。
    - 后续如果 M5/M6 出现新的长期业务模块，可继续按照“生成代码负责硬件/RTOS入口，用户模块负责业务逻辑”的方式扩展。
    - 当确实需要传递大型 Buffer 指针时，必须重新建立明确的 Buffer 生命周期和所有权规则，不能直接套用当前按值 Queue 假设。

## DEC-20261016-01：M4 Ring Buffer 采用固定容量、预留空槽和满时拒绝写入策略

- 状态：已接受
- 决策：
    - M4 Ring Buffer 作为独立通用模块实现。
    - 模块文件为 `Inc/ring_buffer.h` 和 `Src/ring_buffer.c`。
    - Ring Buffer 核心实现不依赖 HAL 或 FreeRTOS。
    - 第一版使用固定容量静态数组，不使用动态内存。
    - 物理数组长度为 8 B，实际有效容量为 7 B。
    - 使用 head 和 tail 两个数组索引。
    - 使用预留一个空槽区分 Empty 和 Full。
    - Empty 时拒绝读取，不修改输出变量。
    - Full 时拒绝新数据写入，不覆盖已有数据。
    - Full 写入失败时增加 overflow_count。
    - 第一版使用单字节读写 API。
    - ISR / Task 并发安全不作为当前基础版本已完成的能力。
- 原因：
    - 固定容量和静态存储使内存使用边界明确。
    - 预留空槽可以减少状态管理复杂度。
    - 满时拒绝写入可以避免破坏已经缓存的数据。
    - overflow_count 使数据丢失具有可观测性。
    - 独立模块便于基础逻辑测试及后续业务复用。
    - ISR / Task 并发访问涉及额外的索引所有权和同步要求，需要单独验证。
- 验证：
    - Empty / Full / Full Read / Wrap Write / Wrap Read 均已通过真实板级测试。
    - overflow_count 在测试中从 0 增加至 1。
    - 最终 head=1、tail=1。
    - 功能 checkpoint 为 `f8c3e52`。
- 影响：
    - M4 Ring Buffer 基础功能可以作为后续 ISR → Task 实验的数据结构起点。
    - 后续不得仅因基础功能测试通过就假设其具备并发安全性。
    - 如果需要覆盖旧数据，必须重新分析 tail 所有权和并发访问策略。
    - 如果需要无损工业采样，应另行进行生产 / 消费吞吐量、缓存容量和数据丢失预算设计。
    - M5 ADC + Timer + DMA 不直接假设当前单字节 Ring Buffer 能够满足 DMA 数据块所有权要求。
    - 如果后续改变 Full 策略或并发模型，应新增设计决策并说明替代关系。


## DEC-20261018-01：M4.5 采用 TIM7 作为独立 ISR → Task 事件源

- 状态：已接受，基础功能已板级验证。
- 决策：保留 TIM6 作为 HAL 1 ms Timebase、SysTick 作为 FreeRTOS Kernel Tick；为 M4.5 单独使用 TIM7（PSC=8399、ARR=999、定时器时钟 84 MHz），每 100 ms 产生更新事件。
- 决策：TIM7 NVIC Priority 使用 5，在 4 位抢占优先级分组、`configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY=5` 前提下，通过 CMSIS-RTOS2 ISR-safe `osThreadFlagsSet()` 通知 Worker。
- 决策：使用 `Inc/m4_isr.h` / `Src/m4_isr.c` 独立封装 ISR 通知与 Worker；Worker 以 `osThreadFlagsWait(..., osWaitForever)` 阻塞；在 Worker 运行后启动 TIM7。
- 决策：只在 `main.c` 现有 `HAL_TIM_PeriodElapsedCallback()` 的 USER CODE 区域处理 TIM7 分支，不重定义同名 HAL 回调；`HAL_IncTick()` 仅在 TIM6 分支执行。
- 原因：真实硬件中断可控、频率低、易观测，便于单独验证上下文和优先级规则，避免挪用 HAL 时基。
- 验证：`irq=30/40/50/60` 对应 `received=30/40/50/60`、`errors=0`；用户确认持续运行测试通过，功能 checkpoint 为 `adf5d5e`。
- 影响：这只验证事件通知基线，不证明同一 Flag bit 无损累计，也不证明 Ring Buffer ISR/Task 数据并发安全。

## DEC-20261020-01：新增用户模块采用专属枚举状态码

- 状态：已接受。
- 决策：自定义且需要报告操作结果的初始化/启动/停止 API 优先返回模块专属 `Status_t` 枚举，例如 `M4IsrStatus_t`；不再以 `bool` 仅表示成功/失败。
- 决策：确实无需返回结果的回调继续使用 `void`；查询值接口如 `uint32_t M4ISR_GetWorkerStackFree(void)` 保持返回实际数据，无需因规范改成枚举；HAL / CMSIS-RTOS2 原生 API 保持原签名。
- 原因：明确区分重复初始化、线程创建失败、定时器启动失败等故障，提高错误定位与模块一致性。
- 影响：新模块沿用该规范；已验收的历史模块不做无关的批量重构。`M4ISR_Init()` 创建 Worker 成功不代表异步的 TIM7 启动一定成功。

## DEC-20261023-01：CubeMX 重新生成代码后定向恢复 LF 并保留功能差异

- 状态：已接受，实践验证有效。
- 决策：保持仓库现有 `text eol=lf` 规则和 `core.autocrlf=false`；CubeMX 生成 CRLF 后先备份，再只对需要 LF 的文件做字节级 CRLF → LF，审核普通 Diff / 忽略行尾 Diff 与 `git diff --check`。
- 原因：本次 Generate Code 曾使大量 FreeRTOS 中间件文件显示为修改，但归一化后真实变化只集中在 TIM7 配置与接入文件。
- 影响：不得使用 `git reset --hard`、不审查就 `git add .`、或全库 `git add --renormalize .` 来清理本次工作区；重新生成后先确认 `.ioc` 的 TIM7.Period 与 `Src/tim.c` 的 ARR 一致。
- 资料一致性待办：既有 Ring Buffer 文档写成 `uint8_t` / 有效 7 B，而 2026-10-17 早期源码快照 `ring_buffer.h` 出现 `uint32_t buffer[8]` / 有效 7 个元素。


## DEC-20261027-01：Ring Buffer Task ↔ Task SPSC 使用 C11 原子索引及独立压力验证

- 状态：已接受；STM32F407 + FreeRTOS 单生产者单消费者专项测试通过。
- 决策：保持 `Inc/ring_buffer.h`、`Src/ring_buffer.c` 与 HAL/RTOS 解耦，数据元素为 `uint32_t`，物理数组 `buffer[8]`、有效容量 7 个元素（有效 28 B，而非旧文档所称 7 B）。保留一空槽、Full 拒绝写入、不覆盖待消费元素。
- 决策：`head` / `tail` 使用 C11 `_Atomic uint32_t`；发布写入后使用 release 存储 `head`，消费侧使用 acquire 读取 `head`；消费完成后对 `tail` release，生产侧 acquire 观察 `tail`。只允许 Producer 推进 head、Consumer 推进 tail。
- 决策：`overflow_count` 在本实现中计数 Full 写入尝试失败次数；当上层重试同一元素成功时，不把 Full 次数直接解释为丢失的数据个数。
- 决策：新增 `m4_spsc_test` 两个独立测试任务与 CMake `M4_ENABLE_SPSC_TEST` 可选开关（默认 OFF），不复用 Semaphore Task 的生产/消费职责；测试接口需要状态结果时沿用模块专属枚举规范。
- 原因：先前 Ring Buffer 的 Thread Flags 分阶段测试证明 Empty/Full/Wrap，但不证明两个任务真正并发下的内存可见性、顺序与完整性；原子 acquire/release 能建立正确的数据发布/消费次序。
- 板级证据：`PASS sent=50000 recv=50000 full=7064 empty=7419`，`overflow=7064 elapsedTicks=7501`；SPSC Producer/Consumer 历史最小剩余栈分别 `876 B / 444 B`，Heap/MinHeap `3432 B`（采样窗口）。
- Git：`d93665e`（`feature/m4-spsc-concurrency-verification`，已推送远程）；是否通过 PR 合入 M4 主开发分支尚未确认。
- 影响/边界：这项决策**补充并部分修正** `DEC-20261016-01` 的旧字节宽度口径和“并发未验收”的历史状态，不重写 10 月 16 日已发生的测试事实。仅覆盖 Task ↔ Task SPSC，不宣称 ISR ↔ Task、DMA Cache/Buffer Ownership、多个生产者或可覆盖旧数据的并发安全。

## DEC-20261027-02：M4 SPSC 压力测试保留为默认关闭的可选构建

- 状态：已接受（代码设计和单次板级压力测试已验证；正式 OFF 模式已回归）。
- 决策：保留可复现专项测试源文件，通过 `-DM4_ENABLE_SPSC_TEST=ON/OFF` 控制测试任务构建/创建；M4 正式使用的 Ring Buffer 原子并发修正应始终保留，不能因关闭专项测试而回退。
- 原因：便于未来 M5/M14 持续回归，同时避免默认固件永久运行 50,000 元素压力任务、污染资源与时序指标。
- 验证要求：显式设置 OFF 并重新配置 CMake、Clean Build、烧录，确认无 `[SPSC] START` 且其他 M4 模块仍正常；本要求目前未附明确验收记录。
- 合并策略：先从独立 SPSC 分支通过 PR 合入 M4 分支，完成系统级验收与文档，之后才考虑 M4 → `main`；不得仅凭独立分支 clean 就宣布 M4 已关闭。


## DEC-20261028-01：M5 正式运行态直接清理 M4 演示任务，复用模块与历史证据分离

- 状态：已接受；默认双任务模式通过板级验证。
- 决策：直接从 CubeMX / `freertos.c` 删除 M4 教学用 Semaphore、Mutex、Queue、Task Flags、ISR Worker 演示任务的默认创建及无业务用途的同步对象、全局变量，不为每个实验任务增加永久开关。保留经过验证的 Ring Buffer 与 Debug Logger；`m4_ipc`、`m4_isr` 仅保留有意义的接口 / 声明，默认不进行演示初始化。独立 SPSC 测试继续由 `M4_ENABLE_SPSC_TEST` 条件控制，不在正式运行态自动启动。
- 原因：实验已经有 M4 分支、PR、Git 提交及测试文档作为可回溯证据；让大量教学任务常驻正式固件会消耗 FreeRTOS Heap / Stack、调度时间、日志带宽，并干扰之后的 ADC 实时采集验证。
- 实现边界：在 `.ioc` 配置应用任务；`freertos.c` 管理入口和调用；较复杂采集/通信逻辑放到独立业务模块，不能把“任务定义分文件”一概视为坏设计。HAL TIM6 Timebase 必须保持，TIM7 的旧资源配置待 M5 规划时再审核。
- 验证：2026-10-28 用户确认实际应用任务为 2；30 秒日志 882 → 9 行、Free Heap 3432 → 13504 B，NRST ×3、Power-cycle ×3 均通过；当前 Debug 增量构建成功。
- 影响：替代 M4 开发阶段“所有实验任务在同一运行固件里常驻”的临时组织方式，不否定 `DEC-20261027-01` 和 `DEC-20261027-02` 的历史 SPSC 并发验证及可选测试机制。尚未产生本轮功能提交号。

## DEC-20261028-02：M5 运行状态使用低频 UART 摘要，先保存清理前后资源证据

- 状态：已接受，M5-P0 低频输出已实机观察。
- 决策：默认 `UARTTask` 每 10 次周期循环汇总一次 UART / Stack / Heap 状态，删除演示任务的逐事件输出；继续使用 `debug_log` 的互斥保护，而非在 ISR 中执行阻塞串口日志。
- 原因：原正式串口 30 秒内有 882 行（约 29.4 行/s），降低日志负荷有利于定位系统运行状态，并为后续定时采样和吞吐测试降低干扰。
- 证据：同样约 30 秒窗口的新固件只输出 9 行（约 0.3 行/s）；Current/Minimum Ever Free Heap 均观察为 13504 B，UART 栈最小可见剩余 520 B。
- 影响与限制：保留错误/告警输出能力；后续 ADC 不应逐样本同步 UART 输出。当前仅完成短时板级验证，未证明采集路径实时性或长期无内存泄漏。

## DEC-20261028-03：M5 采用 TIM2 TRGO 硬件定时触发 ADC1_IN1 + DMA Circular

- 状态：已接受；M5-P1/P2 板级采样与电压变化验证通过。
- 决策：选用 TIM2 内部计数、TRGO Update 硬件触发 ADC1 Regular Channel 1（PA1），不在 TIM2 更新中断内逐次软件启动 ADC。TIM2 时钟 84 MHz、PSC=8399、ARR=199，设计 50 Hz；单通道 12-bit ADC，Sampling Time 为 84 cycles、ADC 时钟 21 MHz；DMA2 Stream0 外设到内存、Half Word、Circular、FIFO Disabled，缓冲区为 20 个 `uint16_t`。
- 原因：PA0 同时具有 WKUP 功能，使用 PA1 减少引脚冲突；TIM2 TRGO 是本 MCU ADC 规则转换可用的外部触发路径，减少每个样本的软件定时抖动；DMA 自动写 SRAM 以降低 CPU 搬运负担。
- 验证：电位器（10 kΩ）从最低到最高端获得 `2～3287 mV` 的有效变化；Half/Full 回调按规律计数，ADC Error 为 0；频率由约 10 秒回调增量核对，不作为精密频率校准。
- 影响/边界：TIM6 保留 HAL Timebase；DMA buffer 必须放在 DMA 可访问的 SRAM（非 CCMRAM）。当前固定 3300 mV 换算属于估算，未通过外部校准或精确度验收。

## DEC-20261029-01：M5 初版只保留一个采集 Task 与轻量 Thread Flags 通知

- 状态：已接受；正常数据采集功能已实测。
- 决策：从 M5-P0 的 HeartBeat、UART 双任务状态新增 `AcquisitionTask`（保留当前源码生成命名），在此 Task 启动 ADC DMA 后启动 TIM2；DMA Half/Full 回调仅进行计数、Tick 记录及 `osThreadFlagsSet()`，Task 收到标志后各处理 10 个 ADC 样本并计算平均毫伏值；UART 每约 10 秒打印汇总，不在 ADC/DMA ISR 阻塞打印。
- 原因：将硬件数据采集与 FreeRTOS 业务处理职责分离，复用 M4 已验证的 Thread Flags 基础，优先打通最小完整采集链，不提前引入 Queue、额外处理任务或复杂软件多缓冲。
- 验证：正常模式 Half/Full 处理计数与回调计数对齐、Error=0、Late=0；FreeRTOS Heap/MinHeap `12368 B`，LED/UART 正常。
- 影响/边界：`Thread Flags` 相同 bit 会合并，计数相等与暂时无 Error 都不是逐样本绝对无丢失的证明。若后续确需更强完整性，再按需求增设序号/所有权管理，不在当前已完成功能上盲目扩展。

## DEC-20261029-02：以 0/50/250 Tick 人为延时和 Late 计数验证初步实时性边界

- 状态：已接受；压力注入与恢复验证已完成。
- 决策：在 `osThreadFlagsWait()` 返回后、读取 DMA 半区前临时加入 `osDelay()`，分别测试 0/50/250 Tick；增加 Callback 与 Processed 独立累计计数，以及基于各半区最近一次回调 Tick 的 Late 指标；测试结束恢复正常采集无人工延时版本。
- 原因：使用最少改动揭示任务处理及时性与 DMA 硬件运行独立性，不把 ADC Error 当作软件缓存数据完整性结论。
- 验证：0/50 Tick 时 Late=0；250 Tick 时 Late=`27→57→87`；正常模式恢复后 `Half=73/73 Full=72/72 Late=0 Error=0`。
- 影响/边界：Late 采用最近回调时间戳，重复通知可能覆盖时间戳；当前结果证明超时检测对人为延时有响应，不能确定准确的覆盖元素数量或证明最大负载无丢失。Tick=毫秒需依据 `configTICK_RATE_HZ` 校准。

## DEC-20261101-01：M6-P2 以 DMA Normal + IDLE 和按值消息队列建立最小接收基线

- 状态：已接受，基础功能板级验证通过；连续流无损不在本决策的已验收范围。
- 决策：USART2（PD5/PD6、115200/8N1）RX 配置 DMA1 Stream5 Channel4、Peripheral-to-Memory、Normal、Byte 对齐与 USART2/DMA1 Stream5 IRQ。应用使用 `HAL_UARTEx_ReceiveToIdle_DMA()`，64 B 接收区，区分 IDLE、TC 与 HT；以 CMSIS-RTOS2 非阻塞消息队列按值传递接收区间，由已有 UARTTask 消费；阻塞 Logger 仍仅在任务上下文使用。
- 原因：先验证从 UART DMA 中断到 FreeRTOS Task 的不定长收包、消息所有权和边界长度，避免直接引入 Circular DMA、多次回绕和协议解析等变量。
- 验证：1/4/6/31/32/63/64 B 与二进制数据通过；64 B TC=0、短数据 IDLE=2；11 次 ASCII 11 B 正常通信 `Count=11 Drop=0 StartFail=0`。
- 影响：此为 M6-P2 功能基线，不宣称传输报文必须一一对应 IDLE 事件；Normal DMA 每次结束后的重启窗口仍可能丢字节，不能据 `StartFail=0` 声明端到端无损。

## DEC-20261101-02：UART 正常接收事件与真实错误统计分离

- 状态：已接受，正常接收的错误计数误累加已修正并实测。
- 决策：`HAL_UARTEx_RxEventCallback()` 只处理接收长度/事件和数据流；错误统计由 `HAL_UART_ErrorCallback()` 在有非零 `HAL_UART_ERROR_*` 标志时更新。关闭临时 FE/ORE 软件注入后才进行正式正常通信统计；ISR 内不进行同步日志输出。
- 原因：曾将错误记录函数放在普通接收回调中，`TotalError` 随正常接收增加、LastError=0，造成误报。
- 验证：2026-11-01 正常 ASCII 测试 11 次，每次 `Size=11 Event=2`，`Total=0 PE=0 NE=0 FE=0 ORE=0 DMA=0 Last=0x00000000`；两组压力日志亦始终为零。
- 影响/边界：修正了正常工作时的错误统计语义；真实 FE/ORE 物理故障注入和 HAL/DMA 错误后自动恢复**尚未验收**。

## DEC-20261101-03：消息队列扩容仅作为吞吐诊断，M6-P3 改用持续接收结构

- 状态：已接受阶段性对照结论；M6-P3 目标结构待实现和板级验证。
- 决策：用 8 格与 64 格消息队列对照测试消费背压，不将无限增大队列当作最终连续流方案；后续拟采用 USART2 Circular DMA + 独立 `uint8_t` 字节 Ring Buffer + Task 消费与溢出计数。M4 的 `uint32_t[8]` Task↔Task SPSC 历史模块保留，不直接作为 UART 字节流缓冲实现。
- 原因：8 格组在 13 条长 ASCII 发送压力下已观察 `Drop=49`；64 格组 `Drop=0`，但额外占用 Free Heap 4032 B，Normal DMA 重启空窗未消除。
- 影响：M6-P3 必须分清 DMA 已报告字节、成功缓存字节、消费字节及队列/Ring Buffer 拒绝次数；连续输入、回绕与端到端字节顺序的验证独立进行。即使软件队列没有满，也不能直接据此证明端到端零丢字节。

## DEC-20261112-01：M6-P3 采用 Circular DMA 和独立字节环

- 状态：已接受，板级验收通过，代码 `3136142` 已推送 `feature/m6-baseline`。
- 决策：USART2 RX 采用 256 B Circular DMA。HT/TC/IDLE 统一以 DMA 当前位置差分搬运。软件环 1024 格，保留一格判满，生产者发布 `head`，消费者发布 `tail`，按 C11 release/acquire 同步。
- 满环策略：保留已缓存数据，拒绝放不下的新字节并按实际字节量累计 `DropBytes`。DMA 游标继续推进。UARTTask 在短临界区获取计数快照，在任务上下文打印和校验。
- 原因：延续 `DEC-20261101-03` 的背压诊断结果，减少 Normal DMA 每次接收结束后的重启空窗，并为连续字节流提供明确的缓存和丢弃语义。
- 验证：10/50 KiB 逐字节校验、单字节错误检出、2048 B 溢出和 257 B 恢复均通过。见 `TEST-20261112-01`～`TEST-20261112-03`。
- 后续：真实 UART/DMA 错误后的恢复和最坏响应时间由 M6-P4 验证。


## DEC-20261121-01：M6-P4 将错误恢复控制路径与接收数据完整性分开验收

- 状态：已接受（验收口径与本轮暂缓范围）；并非宣告 M6 全部功能最终关闭。
- 决策：对 UART RX DMA 恢复分别记录 `State/LastErr/Retry/StartOK/AttemptFail/Exhausted/Gap` 和 `Observed/Writed/Consumed/Checked/Drop/Pending/Mismatch`，只有对应阶段有直接数据时才宣布相应验收通过。将软件注入与真实物理故障明确区分，不把正常态 `Err=0` 的数据日志描述成故障发生日志。
- 验证依据：T08-A/B 两条重试分支分别回到 `State=0` 与进入 `State=4`；T09 ORE 错误分类及一次成功重启；T10-A NE 软件模拟分类与恢复；FE 故障阶段及后续 771 B PRBS32 数据回归按用户确认完成；正常态独立 771 B 校验 `Mismatch=Drop=0`。见 `TEST-20261121-01`～`TEST-20261121-05`。
- 范围控制：真实 NE 硬件注入不作为本轮已完成证据；按用户本轮要求暂缓 DMA 真实故障/异步 Abort 专项，T11-A 软件回调模拟仅归档观察、不作为 DMA 硬件路径 PASS。UART TX DMA、协议任务与最坏中断/恢复时延仍未验收。
- 影响：M6-P4 状态记为“UART 已测恢复分支通过、专项覆盖未完成”，而不是“全部硬件异常恢复完成”。正式固件关闭注入宏、Clean Build、烧录与最终独立回归需在 Git 收尾前按实际结果记录；尚无本轮完整证据，不能预填完成状态或提交哈希。


## DEC-20261126-01：M7-P0 抽离依赖注入式 ByteRingBuffer 并收敛运行时日志

- 状态：已接受并完成板级回归，代码提交 `88c3712`（`feature/m7-baseline`，清理前保护标签 `m7-pre-cleanup-20261121`）。
- 决策：
  1. 从 CubeMX 管理的 `Src/freertos.c` 中抽离纯字节流环形缓冲为独立模块 `Inc/byte_ring_buffer.h` / `Src/byte_ring_buffer.c`；采用调用方注入静态数组指针与容量的 `ByteRingBuffer_Init(rb, storage, capacity)` 设计（`capacity >= 2`，无动态内存，C11 `_Atomic` acquire/release），与历史 M4 的 `uint32_t` `ring_buffer` 模块清晰解耦。
  2. 删除不再调用的历史 M4 空壳文件 `m4_ipc.*` / `m4_isr.*` 及 `main.c` 中 TIM7 空回调；将 `Src/ring_buffer.c` 移入 `CMakeLists.txt` 的 `if(M4_ENABLE_SPSC_TEST)` 条件块，保持 M4 SPSC 测试可复现但不进入默认构建。
  3. 删除 `Src/freertos.c` 中的 M6-P2 死变量、M6-P3/P4 临时测试/故障注入宏、硬编码 PRBS32 校验器与 P4 内部寄存器诊断变量；保留 M5 ADC1+TIM2+DMA2 采集与 M6 USART2 Circular DMA + 非阻塞错误分类/恢复状态机。
  4. 将原约 306 行/30 秒的刷屏输出收敛为：每 5 秒 4 行紧凑摘要（`[SYS]` 三任务 StackFree、`[SYS]` Heap/MinHeap、`[ADC]` V/Late/Err、`[RX]` Obs/Con/Drop/State/Err）、收到数据时单轮汇总 1 行 `[RX] recv=... B`，以及错误或恢复状态切换时事件触发 `[M6ERR]`。
- 原因：避免 CubeMX 管理的 `Src/freertos.c` 持续膨胀，提前为 M7 RS485 提供可复用的多实例字节环，并恢复串口日志的工程可读性与 M5/M6 状态可见性；同时暂不顺手大拆整套 M6 HAL 回调与 M5 ADC，严格控制改动边界。
- 验证：Debug Clean Build 45/45（RAM `23000 B` / FLASH `42448 B`）0 warning / 0 error；板级验证 PA1 电位器（`0～2060 mV`，`Late=0 Err=0`）、USART2 短包接收（`16 B` / `8 B`，`Drop=0 Err=0`）与 NRST ×3 全部通过（见 `TEST-20261126-01`）。
- 影响/边界：调用方必须保证传给 `ByteRingBuffer_Init()` 的存储区具有静态/全局生命周期，并在启动对应 DMA/ISR 前完成初始化；本轮未重跑 257 B 跨界长流或 Power-cycle ×3，后续 M7/M8 联调按需补充。

## DEC-20261203-01：USART3 承载 RS485，UARTTask 完成最小回包

- 日期：2026-12-03。
- 决策：保留 USART2 作为调试通道，USART3 采用 PD8/PD9 AF7、115200/8N1，PD15 拉高发送、拉低接收，并在 GPIO 初始化时置低。USART3 RX 使用 DMA1 Stream1 Channel 4 Circular 256 B，软件字节环独立分配。
- 原因：引脚和 DMA Stream 避开了现有采集及调试通道。单个 UARTTask 可先验证两路消费与半双工换向。
- 实现：累计 8 B，拉高 EN 后让驱动稳定，使用带 20 ms 超时的 HAL 阻塞发送。HAL 成功路径等待 USART TC 后返回，调用方随后将 EN 拉低，错误返回也释放总线。
- 影响：8 B 回包用于请求/应答联调。USART3 错误分类已接入回调，任务中的接收重启尚待实现。后续先抽取共用 DMA 接收搬运，再独立验证异常恢复，见 `TEST-20261203-01`。
