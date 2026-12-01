# Cortex‑M 上的多任务与中断设计
## 从一条数据的产生，到它在截止时间前被处理

适用环境是单核 MCU、固定优先级抢占式 RTOS。例子采用 STM32F407、FreeRTOS GCC ARM_CM4F 端口与 168 MHz 内核时钟。SPSC 表示单生产者单消费者，MPSC 表示多生产者单消费者。凡写作“预算”的周期数均为设计演算的输入。实际项目应替换为本板数据与可论证的上界。

**先记住一个判断方法。** 画出一份数据从产生到失效的过程，给每一次写、读、释放标上执行上下文，再标上“最晚何时做完”。此时才能回答该用 mutex、通知、队列、ring、DMA，还是直接在中断里完成。即便同时到达十次，一个通知位也只能表示“有事”；只要十份数据已安全留在 FIFO 里，这一个位就够了。反过来，即便发了十次计数通知，一个被覆盖十次的采样寄存器也恢复不了十个样点。

**按问题阅读**　想选方案看第 2–4 节；要实现多个 SPSC 汇聚和可靠唤醒看第 5 节；要做时序设计与板级测量看第 6–8 节。

## 1　从哪些作者和源码入手

下面四份教程各回答一个设计问题。第一份最适合已经会写 FreeRTOS 任务的人通读。

| 作者及公开教程 | 阅读位置 | 用来解决的问题 |
|---|---|---|
| Richard Barry，《Mastering the FreeRTOS Real Time Kernel》 | 第 7 章 §§7.2–7.8，第 8 章 §§8.2–8.4 | 从同步、计数、队列、延后处理，到临界区、优先级反转和设备所有者任务。适合先建立全貌。[中断管理](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch07.md) · [资源管理](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch08.md) |
| Miro Samek，EmbeddedRelated 讲座及 Arm 技术文章 | Active Object 设计；NVIC 的 urgency、分组和 BASEPRI | 用一个执行体串行修改自己的状态；再决定哪些中断能打断它、哪些可进入内核。[并发架构讲座](https://embeddedrelated.com/webinar/21/Modern_Embedded_Software_Goes_Beyond_the_RTOS.php) · [Cortex‑M 中断优先级](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/cutting-through-the-confusion-with-arm-cortex-m-interrupt-priorities) |
| Chris Coleman，Memfault Interrupt | Cortex‑M RTOS Context Switching 中的 PendSV 单步分析 | 看一次 ISR 唤醒如何变为任务切换，区分硬件压栈、端口保存寄存器、调度器选任务。[原文与调试过程](https://interrupt.memfault.com/blog/cortex-m-rtos-context-switching) |
| Joseph Yiu，Arm Community | Interrupt latency 表格、假设、tail chaining、jitter | 确定“12 个周期”从哪儿量到哪儿，理解总线等待与其他异常会怎样改变结果。[原文](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |

### 五条能沿函数走通的 GitHub 源码路径

| 项目与复核版本 | 实际调用路径与行为 | 对应用设计的启示 |
|---|---|---|
| FreeRTOS-Kernel，V11.2.0，GCC ARM_CM4F | 队列的 `xQueueGenericSendFromISR` 在受保护段复制队列项，有等待者且满足条件时使其就绪；`portYIELD_FROM_ISR` 按需挂起 PendSV；`xPortPendSVHandler` 保存任务寄存器、调用 `vTaskSwitchContext` 后恢复所选任务。浮点上下文有条件分支。 | 队列项越大，受保护段内复制的字节越多。“解除阻塞”和“开始执行”之间有可观测的间隔。[队列发送](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/queue.c#L1160) · [请求切换](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/portable/GCC/ARM_CM4F/portmacro.h#L88) · [PendSV](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/portable/GCC/ARM_CM4F/port.c#L504) |
| FreeRTOS+TCP，STM32 网口，b86ad086 | `HAL_ETH_RxCpltCallback` 用 `eSetBits` 通知 EMAC 任务；外层 `ETH_IRQHandler` 汇总唤醒结果再请求切换。任务循环调用 `HAL_ETH_ReadData`，把描述符逐条或按链交给 IP 任务；投递失败走释放路径。 | 多帧接收可以合并唤醒。帧的数量与所有权存在描述符里。下游投递失败也必须归还资源。[ISR](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/blob/b86ad086e9870099bb0ac18a75dcb7f6dd508cc7/source/portable/NetworkInterface/STM32/NetworkInterface.c#L1786) · [任务排空](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/blob/b86ad086e9870099bb0ac18a75dcb7f6dd508cc7/source/portable/NetworkInterface/STM32/NetworkInterface.c#L752) · [失败释放](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/blob/b86ad086e9870099bb0ac18a75dcb7f6dd508cc7/source/portable/NetworkInterface/STM32/NetworkInterface.c#L1644) |
| Zephyr，v4.2.0，CAN 公共驱动 | `can_add_rx_filter_msgq` 的实现把过滤器绑定至 `can_msgq_put`。收到匹配帧后在回调中调用 `k_msgq_put(..., K_NO_WAIT)`；队列满则本帧未入队，源码有溢出日志分支。 | CAN 接收适合保留帧边界。中断不能等任务腾空间；若需按 ID 统计损失或单独保护关键帧，可注册自己的回调并设计独立配额。[源码](https://github.com/zephyrproject-rtos/zephyr/blob/v4.2.0/drivers/can/can_common.c#L108) · [CAN API](https://docs.zephyrproject.org/latest/hardware/peripherals/can/controller.html) |
| STM32F4 HAL，v1.8.3，UART TX | `HAL_UART_Transmit_IT` 保存调用者的指针和剩余长度并使能 TXE；UART 中断逐字取数，最后一个字送入外设后转等 TC，TC 路径报告发送完成。 | 任务给一块不可改写的缓冲区也能驱动 ISR。可让一个 TX 任务独占 HAL 句柄并处理完成回调；调用返回后就复用缓冲区会破坏尚未发出的数据。[提交缓冲区](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/v1.8.3/Src/stm32f4xx_hal_uart.c#L1308) · [TXE 与 TC](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/v1.8.3/Src/stm32f4xx_hal_uart.c#L3529) |
| VESC 电调，8264240b，STM32 FOC | ADC 的 DMA stream 注册 `mcpwm_foc_adc_int_handler`；运行路径调用 `control_current`，相应分支更新 PWM 比较值。独立 `pid_thread` 按配置休眠、计算实际 dt，执行位置和速度 PID。 | 电流采样到 PWM 更新有相位要求，直接留在中断是合理的。速度与位置控制可以在线程运行。这份源码中二者在同一 PID 线程调用，不能据此推导二者固定相差五倍。[DMA 注册](https://github.com/vedderb/bldc/blob/8264240b82ad1b536dfaf3269bc507ac348435bc/motor/mcpwm_foc.c#L409) · [电流环调用](https://github.com/vedderb/bldc/blob/8264240b82ad1b536dfaf3269bc507ac348435bc/motor/mcpwm_foc.c#L3683) · [PID 线程](https://github.com/vedderb/bldc/blob/8264240b82ad1b536dfaf3269bc507ac348435bc/motor/mcpwm_foc.c#L4501) |

## 2　给一条数据路径写清六件事

以“CAN RX 中断把反馈帧交给控制任务”为例。设计文档里填完这六行，通常就知道应该用什么原语。

| 问题 | 对应设计决定 | 本例 |
|---|---|---|
| ① 什么必须保留？ | 最新值、一次边沿、次数、逐帧载荷、字节流、带所有权的块 | 若做状态显示，按 ID 保留最新反馈即可；若做逐帧记录，须保存每帧、ID、长度和采样时间 |
| ② 谁写、谁读、谁归还？ | 逐个列出任务、可相互嵌套的 ISR、DMA，标在具体对象上 | CAN RX 写环，控制任务读；若两个 CAN 控制器都写同一环，已经有两个生产者 |
| ③ 谁能打断谁？ | 写明 NVIC 抢占优先级、任务优先级、屏蔽门槛、是否允许等待 | ISR 不能等任务；一个高紧急度 IRQ 可能打断内核临界区；两个普通任务可被调度切换 |
| ④ 到来的最快速度和突发是多少？ | 定义最小到达间隔、最大同时积压、能否背压 | 下游忙时 CAN 外设仍会收帧；列明硬件 FIFO 和软件队列各自容量 |
| ⑤ 最晚完成的动作是什么？ | 分开写外设服务截止、任务完成截止、数据有效期，必要时写允许的抖动 | 读空硬件 FIFO 避免溢出、控制任务用到反馈、反馈到期后丢弃，三者各有时限 |
| ⑥ 满、超时和重启时谁收尾？ | 指定丢新、换旧、降级、背压、重同步、归还，以及要观测的计数器 | 记录硬件溢出与软件丢帧两个计数；无空闲描述符时有明确归属；超时后迟到完成不能误归还新请求的 buffer |

你的“互斥访问 + 同步”抓住了两个基础动作。产品里还要单列 **数据交接** 和 **时间约束**。互斥决定谁能改，通知决定谁醒来，所有权决定内存何时可复用，截止时间决定这条路径即使结果正确是否仍有用。

**把端到端分成两个独立的问题。** 以以太网 RX 为例，下面两条路径必须在同一消费者处汇合。如果数据路径上的 DMA 描述符被提前归还，任务即便准点醒来也会看到错误的数据；如果只有数据提交而从未唤醒，描述符最终会被占满。

```mermaid
flowchart TD
    A["网卡 DMA 收到帧"] --> B["完成描述符持有帧"]
    A --> C["RX 中断置通知位"]
    C --> D["EMAC 任务获得 CPU"]
    B --> E["任务取走已完成描述符"]
    D --> E
    E --> F["提交给 IP 任务"]
    F -->|成功| G["协议栈持有并按生命周期归还"]
    F -->|失败| H["驱动释放本次持有的缓冲"]
```

## 3　谁能打断谁，哪些操作合法

**单核并不消除竞争。** 任务执行 `count++`，若在 load 与 store 之间被 ISR 打断，ISR 的加一可能被覆盖。对齐的单字普通 RAM 读写与读改写、跨字段一致性是三件事。`volatile` 适合 MMIO；共享 RAM 的互斥、发布顺序和对象寿命要分别落实。

| 执行关系 | 可以怎样交接 | 必须界定的边界 |
|---|---|---|
| 任务 → 任务 | 队列、受 mutex 保护的共享对象、一个设备所有者任务；可设置阻塞超时 | 持锁时间与锁序；任务等待谁、最坏等多久；外设事务开始后能否中断 |
| ISR → 任务 | 小帧直接 FromISR 入队；大数据发块索引；单消费者可用通知位提示其排空 | IRQ 优先级允许内核调用；任务就绪后仍可能被高优先级任务、其他异常和已有工作推迟 |
| 任务 → ISR | 原子最新值；不可变块和完成回调；连续流用 SPSC；合法优先级下也可用非阻塞的 `xQueueReceiveFromISR` | ISR 空队列时马上返回或关闭服务源，生产端可重新启动它；已发布块在 ISR 完成前有效 |
| ISR → ISR | 用硬件触发、单写快照或 SPSC；更高紧急度 IRQ 可发布数据，再挂起一个允许调用 RTOS 的低紧急度软件 IRQ | 高紧急度 ISR 绝不能自旋等待被它抢占的低紧急度写者；一个 pending 位可以合并多次触发，逐件数据须另存 |
| DMA ⇄ CPU | 使用固定块或描述符，在硬件规定的位置交接所有权，完成后回收 | CPU 屏蔽 IRQ 时 DMA 仍在读写；总线可达性、描述符发布顺序和缓存一致性要独立处理 |

### 在 F407 上配置两套优先级

就绪表示任务具备运行资格。即使挂起 PendSV，更紧急的活动异常仍先完成；目标任务的优先级也必须足以赢得本次调度。对于周期性线程，使用绝对基准的周期唤醒可以避免把每轮执行时间累计进周期，但任务实际开始时刻仍会受抢占影响；对采样相位要求严格时，用 TIM 硬件触发采样。

举例，假设 4 个已实现优先级位全部用于抢占，`configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY = 5`，端口使用的 `configMAX_SYSCALL_INTERRUPT_PRIORITY = 5 << 4 = 0x50`。此时 CMSIS 的 `NVIC_SetPriority(irq, 5)` 传 **5**。外部 IRQ 的逻辑值 **0–4** 可以抢占受这个 BASEPRI 门槛覆盖的代码，只能操作自有硬件或经验证的共享通道；**5–15** 的 IRQ 可以使用该端口允许的 FromISR 接口。相同抢占优先级的异常不会彼此抢占。任务优先级则是数值越大越先调度。使能 IRQ 前配置优先级，开启 `configASSERT`，并核对板级初始化后的优先级分组。[Arm 优先级说明](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/cutting-through-the-confusion-with-arm-cortex-m-interrupt-priorities) · [FreeRTOS 端口校验](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/portable/GCC/ARM_CM4F/port.c#L851)

- **任务 mutex** 有持有者及优先级继承。H 等 L 的锁时，L 可继承 H 的优先级，减少中优先级任务插队；L 剩余临界段、已启动的总线事务仍要做完。FreeRTOS 使用简化继承，嵌套持有多个 mutex 时，要特别核对降优先级时机。统一锁序，限制持有时间，避免带锁等待不可控的 I/O。[内核手册第 8 章](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch08.md)
- **挂起调度器**仍允许 IRQ。**BASEPRI** 只屏蔽特定紧急度范围。**PRIMASK** 可屏蔽可配置优先级异常，NMI、HardFault 仍有自己的规则。极短的复合更新可以用匹配参与者的屏蔽方式；保存并恢复原状态，测量整个屏蔽窗口。临界区中不等待、不打印。Armv6‑M 的 M0/M0+ 没有 BASEPRI，换端口要重新核算屏蔽范围。[Arm 优先级说明](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/cutting-through-the-confusion-with-arm-cortex-m-interrupt-priorities)
- **事件组与任务通知**的 ISR 路径不同。`xEventGroupSetBitsFromISR` 把操作投往 timer daemon，命令队列可能满，完成时延受 daemon 优先级和积压影响。单目标任务使用直接通知可以省去这一跳。共享工作队列中的慢回调会延后后面的快回调；有独立截止时间的业务可放专用任务。[FreeRTOS 实现](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/event_groups.c#L817) · [Zephyr 工作队列](https://docs.zephyrproject.org/latest/kernel/services/threads/workqueue.html)

## 4　按业务语义选方案

| 需求与执行关系 | 优先考虑 | 优点 | 代价或失败方式 |
|---|---|---|---|
| ISR 提示一项条件成立，只有一个任务等待 | 直接任务通知，`eSetBits`；二值信号量也能表达“待办” | 小、可合并、无需另建载荷队列 | 同一位重复设置仍只有一位；底层状态需能重查 |
| 只关心发生次数 | 计数信号量或通知计数；任务可按次领取或批量领取 | 不必为相同事件分配载荷 | 计数有界；须定义饱和或回绕处理。每次事件的值与时间戳仍需另存 |
| 任务向控制 ISR 发布最新设定值 | 可无锁访问的单字原子邮箱；多字段配置用短临界区快照，或固定池交接不可变快照 | 固定读成本，控制周期不必排队处理过期指令 | 中间更新被覆盖；两个独立原子字段可能来自不同版本，双缓冲也要保证写者不会追上读者 |
| 单源连续字节，ISR ↔ 任务 | SPSC，或 FreeRTOS Stream Buffer；有边界的单生产者消息可用 Message Buffer | 有界容量，顺序清楚；支持批量读写 | 两端必须分别单写。FreeRTOS stream/message buffer 原生假定一写一读，多写端需明确串行化。[接口约束](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/include/stream_buffer.h#L35) |
| 多个任务/合法优先级 ISR 向一个任务交逐帧小消息 | 共用固定长度 RTOS 队列，消息带来源和序号；按项复制 | 实现最直接，接收者可以阻塞；正常向队尾提交时按实际入队顺序取出 | 占用受保护段，载荷大时昂贵；共享队列满时一个噪声源能挤掉关键源；实际入队次序未必等于物理发生次序 |
| 多个高速源需要隔离或部分 IRQ 不能调用内核 | 每源一个 SPSC，任务按配额/时限汇聚；用一个通知提示检查 | 各写端独立，容量隔离，可优先照顾关键源 | RAM 分散，取件策略要保证公平；只有源内 FIFO，跨源顺序须另定义 |
| 多个高吞吐写者需要共享一片可变长存储 | 经过验证的 MPSC 队列或包缓冲；Zephyr MPSC_PBUF 有 allocate/commit、claim/free | 可减少大消息复制，容量由多个源共享 | 预留与提交分离引入额外状态；检查满策略、ISR 合法性、最坏重试或临界段，不能把通用实现直接叫作 wait-free。[Zephyr MPSC 包缓冲](https://docs.zephyrproject.org/latest/kernel/data_structures/mpsc_pbuf.html) |
| 任务向 UART/DMA 发大帧，或 IRQ 向网络线程交包 | 传固定池块的索引/指针、长度与序号；消费者完成后回收 | 避免拷贝大载荷，队列项小 | 池耗尽、重复归还、超时后迟到完成；API 返回与硬件完成语义必须分清 |
| 多任务用同一个 SPI/I²C 外设 | 短且可界定的事务用 mutex；复杂异步传输用单一设备任务、请求队列与完成事件 | mutex 直接；设备任务能集中管理片选、超时、DMA 回调 | 设备任务的 FIFO 有队首阻塞，也无自动向服务线程传播的 mutex 继承；须设计队列优先级及不可抢占事务长度 |
| 一个生产者、多个消费者 | 多工人分摊任务可抢同一队列；每个订阅者均须收到则用每订阅者队列或多游标日志 | 能明确“谁收到哪一份”；共享不可变块可减复制 | 慢订阅者会拖住池块；制定落后订阅者的丢弃或断开策略 |
| 同一次采样对应一个确定输出边沿 | TIM 触发 ADC/DMA；仅把必须赶本次装载点的控制计算放 ISR，其余移到任务 | 降低采样相位抖动，消除任务唤醒路径上的可变等待 | 中断执行中的每一段都会推迟其他同级/低紧急度 IRQ 和任务；分别验算其他路径 |

**判断能否直接关中断**：例如拷贝两个关联的 32 位参数，只要单核、所有修改者都被该屏蔽覆盖、临界段有界且不含阻塞，短屏蔽是简单、可审计的解法。若 ISR 本来允许的响应余量只剩 80 cycles，而该段最坏屏蔽 100 cycles，即使代码只有几行也不合格。换成可一次发布的完整值、单写者快照或换一个执行上下文。

## 5　多路 SPSC 如何组成 MPSC

假设 UART RX、CAN RX 和 DMA 完成是三个生产者，协议任务一个消费者。在对象上标出唯一写者：UART IRQ 只写 A.head，CAN IRQ 只写 B.head，DMA IRQ 只写 C.head，协议任务独自修改 A/B/C 的 tail。协议任务可以直接处理各环中的数据。加第二级环只有在确实还要交给另一个执行体时才有必要。

1. **顺序。** A、B、C 各自 FIFO。若要求“按软件提交先后”，可用一个序列化的共享队列。若要求“按物理事件先后”，尽可能在硬件采样点捕获同一时基的时间戳；还要有迟到上界或排序窗口，并规定同时间戳的顺序。在 ISR 入口读时间只能记录被服务次序。
2. **公平。** 按固定顺序把 A 一次读空再看 B，在 A 持续满载时会饿死 B。每轮可定 A/B/C 配额，或对关键业务单开任务；消费者到达总配额而环仍非空时，应继续调度服务。只在确认无待办后进入持久化的事件等待。仅仅对高优先级任务调用 `taskYIELD()`，不能保证低优先级任务获得 CPU。
3. **发布。** 生产者先写完整载荷，再 release 发布 head；消费者 acquire 观察 head 后读载荷，再 release 发布 tail；生产者 acquire 观察 tail 后才覆盖老槽。生产者顺手“丢旧”去改 tail 会破坏单写者约束。满环可拒绝本次写入并计数；必须丢旧时要换成明确定义该语义的实现。[单写者环讲解](https://www.downtowndougbrown.com/2013/01/microcontrollers-interrupt-safe-ring-buffers/) · [环缓冲的双向发布原则](https://docs.kernel.org/core-api/circular-buffers.html)
4. **唤醒。** 先入环再置通知位；通常每次成功入环都置位，RTOS 自行合并。任务先等待，再读到空。若 ISR 恰好在最后一次判空与下一次等待之间发布，置位的 pending 通知仍在，下次等待会立即返回。只在看起来“空→非空”时才发通知是另一种算法，需要额外握手证明；也不要在排空后手工清 pending。
5. **“无锁”的范围。** 满环直接失败，且目标工具链对索引使用可在 ISR 内安全执行的无锁原子时，以下每次 push/pop 才有固定条数级别的操作。调用 RTOS 置位仍可能短暂屏蔽一组中断。若 ISR 紧急度越过 RTOS 门槛，可在入环后挂起低紧急度软件 IRQ，由后者通知任务，或让周期消费者轮询。把这一跳或轮询周期计入时延。

### 一份可复核的定长 SPSC 核心

这里交接 32 位描述符编号，64 个物理槽可存 63 项。静态零初始化，在启用中断前建好对象；每个环只有一个写者和一个读者。C11 编译器必须支持目标上的无锁 unsigned 原子，具体项目还应检查反汇编、存储区属性及 ISR ABI。老版本 ARMCC 工程可以选用内核队列，或使用经验证的端口实现。

```c
#include <limits.h>
#include <stdbool.h>
#include <stdatomic.h>
#include <stdint.h>

enum { RING_SIZE = 64 };
_Static_assert((RING_SIZE & (RING_SIZE - 1)) == 0, "power of two required");
_Static_assert(ATOMIC_INT_LOCK_FREE == 2 && UINT_MAX == UINT32_MAX,
               "requires always-lock-free 32-bit unsigned");

typedef struct {
    atomic_uint head;
    atomic_uint tail;
    uint32_t slot[RING_SIZE];
} SpscRing;

bool ring_push(SpscRing *r, uint32_t id)
{
    unsigned head = atomic_load_explicit(&r->head, memory_order_relaxed);
    unsigned next = (head + 1u) & (RING_SIZE - 1u);
    if (next == atomic_load_explicit(&r->tail, memory_order_acquire))
        return false;
    r->slot[head] = id;
    atomic_store_explicit(&r->head, next, memory_order_release);
    return true;
}

bool ring_pop(SpscRing *r, uint32_t *id)
{
    unsigned tail = atomic_load_explicit(&r->tail, memory_order_relaxed);
    if (tail == atomic_load_explicit(&r->head, memory_order_acquire))
        return false;
    *id = r->slot[tail];
    atomic_store_explicit(&r->tail, (tail + 1u) & (RING_SIZE - 1u),
                          memory_order_release);
    return true;
}
```

下列为单环接入 FreeRTOS 的片段。假设任务已创建、句柄有效，此 IRQ 有调用内核的权限，并给该消费者独占一个通知槽。驱动的中断确认顺序应按外设手册实现，失败分支由业务决定如何归还描述符。

```c
/* ISR 内，外设已被正确服务，id 对应数据已准备好。 */
BaseType_t wake = pdFALSE;
if (ring_push(&rx_ring, id)) {
    xTaskNotifyFromISR(rx_task, 1u, eSetBits, &wake);
} else {
    drop_and_reclaim_from_isr(id);   /* 应用接口，必须有界且 ISR 安全 */
}
portYIELD_FROM_ISR(wake);

/* rx_task 的任务体。 */
for (;;) {
    uint32_t bits, id;
    if (xTaskNotifyWait(0u, 1u, &bits, portMAX_DELAY) == pdTRUE) {
        while (ring_pop(&rx_ring, &id))
            consume_and_release(id);
    }
}
```

这个排空例子适合**服务能力足够的单源**。持续过载时要为该任务设置工作预算或分级处理。反向的 UART TX 路径另有一个细节：当 TXE ISR 遇空关闭 TXEIE 后，生产者在成功发布新数据后必须重新使能 TXEIE；单核单生产者可每次发布后使能，按驱动要求串行化共享控制寄存器的读改写。否则会出现“环里有数据，发送却永久停住”。TXE 只说明还能向数据寄存器写入，最后一位是否已经离开发送器要等 TC。[STM32F4 UART 完成路径](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/blob/v1.8.3/Src/stm32f4xx_hal_uart.c#L3529)

## 6　用内核周期给设计定预算

假设 F407 内核实际运行在 168 MHz，**1 µs = 168 cycles**。10 µs 为 1,680，50 µs 为 8,400，1 ms 为 168,000。TIM 的计数时钟由时钟树决定，即使两个计数器都加一，其单位也可能不同。[STM32F407ZG 规格](https://www.st.com/en/microcontrollers-microprocessors/stm32f407zg.html)

### 6.1　三种不同来源的数值

| 数值性质 | 已知数值 | 量的是什么 |
|---|---:|---|
| Arm 给定条件下的异常入口 | M0 16、M0+ 15、M3/M4 12 cycles | 从内核中断请求有效到 ISR 首条指令就绪。假定零等待存储器、无额外芯片级延时、无屏蔽/抢占等干扰；M4F 还应核对浮点惰性入栈条件。12 cycles 在 168 MHz 下约 71 ns。[Arm 原表及假设](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |
| Arm 给定条件下的尾链 | M3/M4 最短 6 cycles | 正在退出的异常与已经挂起且可接续的下一异常之间的切换。它替代一次完整退出再进入的路径；调度器、FromISR 函数和业务均另计。[Arm 尾链说明](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |
| FreeRTOS 官方实测示例 | 84 cycles | Cortex‑M3、Keil、速度优化、优化选任务，关闭栈溢出检查、trace 和运行统计。官方明确排除了中断入口。此数可作量级参考，不能代入 GCC/M4F 的 IRQ→任务整条路径。[官方 FAQ](https://www.freertos.org/Why-FreeRTOS/FAQs/Memory-usage-boot-times-context) |
| 本教程的情景预算 | 下列 A–F | 人为规定每段成本或业务速率，用来演示分配、计算与判定。它们不是该硬件或所列项目的实测结果。 |

**用端点消除重复计费。** 记 t0 为硬件事件，t1 为 ISR 开始，t2 为外设得到关键服务，t3 为数据发布/唤醒请求完成，t4 为消费者开始处理这件事，t5 为结果写出，t6 为结果在外设生效。分别验算 t2−t0、t4−t0、t5−t0、t6−t0。t3 后可能还有本 ISR 的尾部、其他异常、调度器暂停、更高优先级任务或本队列前方旧请求；把它们计入相应区间。若已测 t4−t3，直接用该区间，不再加一次尾链或 PendSV。长时间的关中断与高紧急度 IRQ 如果重叠，保守分析可以上估，但要说明是否重复计入。

**ISR 唤醒不用等下一个 tick。** 合法的 FromISR 操作使更高优先级任务就绪，应用请求切换；PendSV 在优先级和屏蔽允许后执行。在 Cortex‑M4F 端口，普通任务用 PSP，Handler 用 MSP。从任务进异常时硬件基本栈帧压在当时活动的任务栈；嵌套异常还消耗 MSP。浮点活动、嵌套层数和惰性入栈会改变时延与栈峰值。因此任务栈和中断栈要分别核算。[Memfault 调试教程](https://interrupt.memfault.com/blog/cortex-m-rtos-context-switching) · [FreeRTOS 端口](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/V11.2.0/portable/GCC/ARM_CM4F/port.c#L504)

### 6.2　六种产品场景的周期演算

**A．20 kHz 电流环，ISR 直接写 PWM。** 假设采样结果就绪到 PWM 装载边沿仅剩 10 µs，尽管周期有 50 µs。允许的截止预算是 **1,680**。分配事件同步 40、最长剩余屏蔽 84、较紧急 IRQ 干扰 160、异常入口 36、读取/计算/写比较寄存器 1,080、总线可见和装载前建立时间 60，合计 **1,460 cycles = 8.69 µs**，余 **220 cycles**。验收时同时看寄存器写入和实际 PWM 生效边沿。若晚到而错过预装载边沿，输出会延至下一个有效装载点；错过一拍的代价由定时器更新配置决定。这里分析的是调度和时限，20 kHz 是示例工况。

**B．CAN RX 中断唤醒协议任务。** 从 IRQ 请求开始，假设最长连续屏蔽 84、入口 36、ISR 服务/提交/请求切换直至交接 180、无竞争时交接至目标任务开始 220，另有更紧急工作 900。队列原空，只有这项新工作。到任务开始为 **1,420 cycles = 8.45 µs**；解码再花 400，到完成为 **1,820 cycles = 10.83 µs**。同一个设计对“10 µs 内开始”和“10 µs 内完成”会得到相反结论。若前方另有三个同类帧且每帧解码 400 cycles，至少还要为旧帧增加 1,200 cycles 的服务预算，再重新计入这段时间内可能到达的高优先级工作。

**C．UART RX，逐字节 IRQ 和半缓冲 DMA。** 1 Mbit/s、8N1，线上每字节占 10 位，即 **10 µs / 1,680 cycles**。设逐字节 IRQ 的全部 CPU 成本 260 cycles，连续接收占用约 **15.48%** 单核 CPU。假设无有效 RX FIFO 缓冲余量，RXNE 出现后必须在下一字节完成前读走 DR；若剩余屏蔽 84、其他 IRQ 160、入口 36、入口到读 DR 54，共 **334 cycles = 1.99 µs**，本假设下满足时限。软件环只保护 DR 之后的数据。

改成循环 DMA，两个半区各 32 字节，连续数据下每 **53,760 cycles / 320 µs** 填满一个半区；每个半区完成后也只有约一个半区时间供软件读完或转移，随后 DMA 会回绕写入。第一个字节已经收齐到第 32 个字节收齐约 **52,080 cycles / 310 µs**。批处理省 CPU，但若首字节交付要求是 50 µs，只等半满会超时。可缩短半区、用硬件空闲事件辅助短包、或把有紧急截止的字节单独处理；连续满速流不能依赖空闲事件。

**D．三路 SPSC 汇聚，验算低流量源会不会饿死。** 给 A/B/C 每轮服务配额 2/1/1，假定每项成本分别 140/180/100，扫描和切换开销每轮不超过 60，则一满轮 **2×140 + 180 + 100 + 60 = 620 cycles**。假定任务在一轮开始前已经运行，B 原空，此刻同到三帧，即使 A、C 满载，B 的第三帧在三轮内完成，服务预算 **1,860 cycles**。若这段期间能证明额外抢占总计至多 500，则上界为 **2,360 cycles = 14.05 µs**。如果任务还没开始，要另加唤醒及等待；若 B 的持续到达超过每轮可消化的一项，有限的环迟早溢出。

**E．两个任务共用 SPI，算出 mutex 无法消除的延迟。** 低优先级任务刚启动一笔 32 字节、8 MHz、不允许释放片选的事务。仅线上传输即 **32 µs = 5,376 cycles**，还未计入驱动和调度。此刻高优先级请求若须在 20 µs（3,360 cycles）内完成，即使发生优先级继承，也赶不上。可选做法是按设备协议允许的边界分段、给关键设备独立总线，或预留关键事务时窗。用所有者任务并赋予高优先级，只能解决尚可重新排序的等待请求，已经启动的不可抢占事务仍然占线。

**F．任务给 ISR 的最新配置，用多久的临界区才合适？** 假设某 IRQ 从请求到关键寄存器服务的 deadline 是 2 µs，即 **336 cycles**。已分配入口/取数 86、可能干扰 160，留给其他连续屏蔽的预算为 **90 cycles**。若拷贝整套参数的受保护段上界是 110，则合计 356，超出 20。若在任务私有区先构造配置，再把提交段压到 36，则合计 **282 cycles = 1.68 µs**，余 54。发布索引后，旧槽须等 ISR 完成读取才可复用。这个结论取决于哪一种 mask 实际挡住该 IRQ，以及系统中**所有**能挡住它的路径。

### 6.3　给软件队列和 DMA 池算深度

设起始积压为 Q，最长无服务窗口为 L，窗口内到达上界为 A(L)，定义好窗口端点。一个保守深度是 **Q + A(L) + 余量**。若能建立更完整的到达和最小服务曲线，核算各窗口中“到达量减已服务量”的最大值。突发量若已包含在 A(L) 中不要再加一次；稳定运行还要求长期服务能力跟得到达。

沿用 1 Mbit/s UART，假设 ISR 始终及时读 DR，任务最坏 250 µs 不运行，窗口按半开区间计，期间最多新增 25 字节。若窗口开始时已有 8 字节、另外留 2 字节余量，需要 **35 个可用槽**。上面的 64 槽环可用 63，足够覆盖这个窗口。若使用 DMA 零拷贝，则是另一项核算：固定池必须覆盖同时被 DMA、驱动就绪队列、下游处理任务和异步发送端各自占有的块，且每块只计一次。队列再深也不能补回不足的可用块。

对于 F7/H7 等带数据缓存的系统，发布描述符时还要按芯片手册处理 DMA 可达内存、缓存行对齐、clean/invalidate 与总线顺序。C11 的 release/acquire 管的是参与 CPU 执行体的发布顺序，不能替代 DMA 缓存维护。F407 上应把 DMA1/DMA2 使用的缓冲放在它们可达的 SRAM；64 KB 的 CCM data RAM 仅连接内核，不适合放这类 DMA 缓冲。[ST AN4839](https://www.st.com/resource/en/application_note/an4839-level-1-cache-on-stm32f7-series-and-stm32h7-series-stmicroelectronics.pdf) · [F407 总线与存储器连接，RM0090](https://www.st.com/resource/en/reference_manual/rm0090-stm32f4xx-reference-manual-stmicroelectronics.pdf)

## 7　从单条路径预算走到整机最坏响应时间

当高优先级工作在目标任务完成前可能到来多次，把“每种中断都加一次”会低估结果。对单核、独立周期或有最小间隔的零释放抖动任务、固定优先级抢占、截止时间不大于周期的简化模型，令 Cᵢ 为目标一次执行需求，Bᵢ 为可证明的低优先级阻塞上界；每个比它优先的任务/中断 j 有最小间隔 Tⱼ、一次占用 Cⱼ。上下文切换和调度开销按统一口径计入，目标任务没有未建模的自挂起。采用下面的迭代；IRQ 和任务的干扰都要算，但一次工作只记一处。[固定优先级响应时间分析](https://www-users.york.ac.uk/~rd17/papers/ImpCRPD.pdf) · [关于阻塞和抢占模型的扩展](https://opus.bibliothek.uni-augsburg.de/opus4/frontdoor/deliver/index/docId/69701/file/Davis2018_Article_Response-timeAnalysisForFixed-.pdf)

```text
R(0)   = Cᵢ + Bᵢ
R(n+1) = Cᵢ + Bᵢ + Σ ceil(R(n) / Tⱼ) × Cⱼ
```

**F407 演算。** Cᵢ=3,200，Bᵢ=320；高优先级 IRQ 每 1,680 cycles 最多一次，每次 200；另一个高优先级任务每 4,200 cycles 最多一次，每次 500。目标 deadline 为 30 µs，即 5,040 cycles。可令目标任务周期至少为该 deadline。

| 条件 | 迭代序列，单位 cycles | 判定 |
|---|---|---|
| 有 320 cycles 阻塞 | 3,520 → 4,620 → 5,120 → 5,320 → 5,320 | 31.67 µs，超过 deadline 280 cycles |
| 只改变交接方式，假设可消除这项阻塞且其余参数成立 | 3,200 → 4,100 → 4,300 → 4,800 → 4,800 | 28.57 µs，余 240 cycles |

为什么只少了 320 cycles 阻塞，最终响应改善了 520？第一种情况下响应窗口足够长，还容纳了第 4 次高优先级 IRQ；第二种只有 3 次。若有释放抖动，需要给干扰源加入相应到达上界，例如适用模型中用 `ceil((R + Jⱼ) / Tⱼ)`。若目标在等 DMA、协议响应或工作队列前方的旧请求，必须按请求链分别建模；多个低优先级锁的阻塞也不能一律套成“最长单个临界段”。平均 CPU 占用率回答不了这些问题。

## 8　如何在 F407 上把周期预算替换为板级数据

### 8.1　取四类时间戳

| 要量什么 | 可执行的测法 | 容易量错在哪里 |
|---|---|---|
| 硬件事件 → ISR | 用 TIM 输出比较边沿同时产生 IRQ，通道引脚作示波器参考；ISR 尽早写 GPIO BSRR 作第二路。或用已校准时基的硬件输入捕获 | ISR 首行读取 CYCCNT 只能记录“已经进入”；GPIO 脉冲含软件前导、总线和引脚延迟。如果用物理输入，须包括输入同步 |
| ISR → 外设关键服务 | 在读 DR、捞出 CAN 帧或释放硬件 FIFO 的位置记录时间，与入口点配对 | ISR 末尾打点会把后续通知、统计等开销算到外设响应中 |
| ISR 发布 → 任务真正处理该项 | 传递源序号，发布前后按明确定义打点，任务取到相同序号时再记 CYCCNT | 只看任务入口会误把上批待处理数据当成本次；合并通知后“一次醒来”不能与某一帧一一对应 |
| 事件 → 外设实际输出 | 用硬件通道观察真实输出边沿，或在物理接口上捕获发完时刻；用序号/周期一一配对 | 写 PWM 预装载寄存器、写 UART DR、DMA 完成和外设引脚生效分别可能是不同时间 |

下面片段使用 STM32F4 CMSIS 设备头。调试器断开后也要确认已启用 DWT，且计数器在当前运行模式持续计数。

```c
#include "stm32f4xx.h"
#include <stdbool.h>
#include <stdint.h>

static bool cycle_counter_start(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    if ((DWT->CTRL & DWT_CTRL_NOCYCCNT_Msk) != 0u)
        return false;
    DWT->CYCCNT = 0u;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
    __DSB();
    __ISB();
    uint32_t first = DWT->CYCCNT;
    for (unsigned i = 0; i < 16u; ++i)
        __NOP();
    return DWT->CYCCNT != first;
}

static inline uint32_t elapsed_cycles(uint32_t start, uint32_t end)
{
    return end - start;
}
```

在系统启动时启用一次；若 DWT 由 trace 框架维护，则共用读数并避免重置。168 MHz 下 32 位计数器约 **25.57 s** 回绕一次；采样区间短于一次完整回绕时，无符号差值能处理跨零。单独运行一组空打点测观察开销，保留原始值；核对工具链生成的指令次序，防止纯计算被优化出测量区。高频路径写预分配的 RAM 记录，每个中断源有自己的写空间，低优先级任务事后导出。浮点使用、Flash/ART 设置、总线争用、调试暂停、睡眠停钟、编译优化都要随数据记录。DWT 不可用时，可用自由运行的 TIM 或引脚测量并换算；不能默认计数器和 CPU 同频。[SEGGER 的 DWT 测量实例](https://kb.segger.com/Measuring_the_embOS_Context_Switch_Time_with_Cortex-M_and_the_DWT_Cycle_Counter)

### 8.2　三个能在现有板上复现的实验

1. **基线与抢占。** 用一个有可输出通道的 TIM 产生 1 kHz 更新/比较事件，设置允许内核调用的 IRQ 优先级，例如上例中的 6。IRQ 先按外设手册确认源，再置通知位并请求切换。设消费者任务优先级高于背景任务。两路示波器或逻辑分析仪测“TIM 边沿→ISR 引脚”和“TIM 边沿→任务引脚”。再引入独立高紧急度定时 IRQ，在其内执行固定、有界的负载且不调用内核，改变两定时器相位；记录两条路径的 min、分位数和最大观测值。
2. **屏蔽与浮点。** 用同一个背景任务插入已测长的 BASEPRI 临界段，分别以逻辑 6 和逻辑 4 的测试 IRQ 观察入口延迟。测试 IRQ 在逻辑 4 时改为只打 GPIO/写私有记录，移除 FromISR 调用。再分别启用和停用实际路径中的浮点计算，保持其他配置相同。对比入口、ISR 总时长以及 IRQ→任务的尾部变化，检查 MSP 与任务栈的余量。
3. **突发、唤醒竞态与过载。** 用测试定时器或真实外设产生带递增序号的批量输入；让消费者周期性地暂停服务。分别把到达相位移到消费者判空前、判空与等待之间、执行消费时。记录生产成功、消费成功、队满拒绝、仍在各阶段的项数。停止输入并排空后，逐源检查“成功发布数 = 成功消费数 + 发布后明确丢弃数”；失败入队单独核对，池块全部归位。将输入持续提到服务能力之外，检查溢出策略和高优先级控制任务的 deadline 是否仍符合设计。

**异常收尾也要演算。** 若异步发送有超时，任务超时只说明调用者不再等。驱动仍应依据外设状态完成取消/停机或等待真正完成后归还块。可用“块索引 + 代次”区分旧回调与新请求，防止迟到完成归还已复用的块。关闭驱动时先阻止新提交，停用/确认 IRQ 和 DMA，再排空在途工作，最后销毁队列与任务；按外设规定处理尚未完成的事务。

每次实验都保留最坏那条记录的源序号和时间戳，报告 deadline miss 次数、队列高水位、池低水位、硬件 overrun 与软件丢弃。P99.9 和最大观测值描述这批样本；要承诺硬截止时间，还得给出干扰源到达上界、最长屏蔽段、不可抢占事务长度以及等待队列上界。

**验证范围。** 第 5 节的 C11 环核心以主机 GCC 在 -O0、-O2 下分别编译并运行，覆盖空、63 项满、满时拒绝、FIFO 回绕，以及一生产线程/一消费线程连续 1,000,000 项顺序交接。第 7 节两组迭代已用独立计算复核。这些测试验证示例逻辑与算术。本文没有 STM32F407 实板测时，端口接线片段和 DWT 实验需要在具体工程中集成。

## 9　两项设计评审练习

**练习一。** 编码器每 1 ms 采样，UART 上位机每 20 ms 取一次，控制环只用当前速度。需要多少条队列？先问上位机是否要画每个 1 ms 点。若它只显示当前速度，用一致性快照即可，历史样点可合并；若要完整阶跃曲线，应给遥测一条带采样序号和时间戳的队列或 DMA 缓冲，按最大无服务窗口定深度。控制任务独立取本周期采样，上传通道拥塞不应让控制环阻塞。

**练习二。** 两个 CAN RX IRQ 都向同一环 push，单核且每次拷贝只有几个字，能否沿用第 5 节？先列抢占关系。若 A 读到旧 head 后被 B 抢占，两者会写同一槽。可用共享 RTOS 队列、每 IRQ 一环，或在满足时限且覆盖所有写者的前提下显式串行化写端。若两个 IRQ 始终同一抢占级、无任何其他写者且配置固定，生产段在这个单核上可以等效串行；必须把这个约束写进接口并在改中断优先级时复核。

拿一个新需求做评审时，先用一句话把合同写完整：**谁在何时产生哪份数据，由谁拥有，允许丢什么，最迟哪个动作必须完成；在最坏突发与抢占下，拿什么指标验证。** 再选同步原语，通常会比从“该用锁还是环”直接开始快得多。
