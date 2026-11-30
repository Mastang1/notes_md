>简单的归纳：
>	1. 确定 生产者、消费者和 data object；
>	2. 确定生产者、消费者的属性：ISR、thread？
>	3. 根据2，可以确定使用哪些合理的data object容器，如消费者为isr时候，优先使用SPSC；他妈的，操作极短时候也可以使用关中断的方式；

>**场景：**
>	4. MPSC:使用多个spsc buffer 可以实现无锁MPSC；单个生产者消费执行逐个读取并写入ring buffer，然后消费；
>	5. 