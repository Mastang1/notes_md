>简单的归纳：
>	1. 确定 生产者、消费者和 data object；
>	2. 确定生产者、消费者的属性：ISR、thread？
>	3. 根据2，可以确定使用哪些合理的data object容器，如消费者为isr时候，优先使用SPSC；

>**场景：**
>	1. MPSC:使用多个spsc buffer + 1个大ring buffer，可以实现w'suo