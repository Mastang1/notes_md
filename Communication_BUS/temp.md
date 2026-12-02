## **1. 为什么速度环带宽要比位置环高？**

首先要纠正一个概念：**速度环带宽高于位置环，不是电机天然具备的属性，而是串级控制系统主动设计出来的结果。**

三环控制的本质是逐级下达控制指令：

假设目标位置是 90°，位置环根据当前的位置误差，不断计算并输出目标速度。

如果速度环响应太慢，位置环已经要求电机减速，但电机仍然保持较高速度运动，就容易造成位置超调；位置环随后要求反向运动，而速度环又不能及时响应，就可能造成反复振荡。

反之，如果速度环足够快，位置环每次输出的目标速度都能被较及时地跟踪，位置环就可以近似认为自己的速度指令能够立即得到执行，从而简化控制器设计。

**本质上，外环依赖内环实现自己的控制目标，因此内环必须具备更快的动态响应能力。**

## **2. 如何直观地感知带宽？**

最直观的方式就是观察**阶跃响应曲线**。

速度环：50 Hz

位置环：10 Hz

一阶系统归一化阶跃响应示意，并非实际电机测试数据。

对于近似一阶系统，闭环带宽与上升时间存在如下关系：

\[ \boxed{f_{BW}\approx\frac{0.35}{t_r}} \]

其中 \(t_r\) 为实际输出从目标变化量的 10% 上升到 90% 所需的时间。

|参数|速度环|位置环|
|---|---|---|
|PID 执行周期|1 ms|1 ms|
|上升时间|7 ms|35 ms|
|闭环带宽|50 Hz|10 Hz|
|动态响应速度|快|慢|

所以，即使两个 PID 在同一个 Timer ISR 中执行，也完全可以实现不同的闭环带宽。

## **3. 如何从理论上得出这个关系？**

假设速度环已经整定完成，并且可以快速跟踪目标速度，位置环采用 P 控制器：

\[ \omega_{ref}=K_p(\theta_{ref}-\theta) \]

由于速度是位置的微分：

\[ \frac{d\theta}{dt}\approx\omega_{ref} =K_p(\theta_{ref}-\theta) \]

得到位置闭环传递函数：

\[ G_p(s)=\frac{K_p}{s+K_p} \]

因此，在速度环近似理想、角度与角速度单位一致的条件下：

\[ \boxed{f_{BW,pos}\approx\frac{K_p}{2\pi}} \]

这就建立了 **PID 参数与闭环带宽之间的直接关系**。

假设已经测得速度环带宽为 50 Hz，期望位置环带宽为其 1/5，即 10 Hz，那么位置环 P 参数的初始估算值为：

\[ K_p=2\pi\times10\approx62.83\ \mathrm{s^{-1}} \]

这不是最终整定值，但提供了一个有理论依据的初始参数。

## **4. 实际工程中如何测量带宽？**

有两种常用方法。

**方法一：阶跃响应测试（适合你当前的 MCU 调试阶段）**

依次单独测试电流环、速度环、位置环，记录设定值和实际值，通过上升时间估算带宽，同时观察超调量、调节时间及振荡情况。

**方法二：正弦扫频测试（更精确的工程方法）**

向控制器输入不同频率的小幅正弦指令，观察实际输出的幅值及相位变化。

**1** **Hz**

99.5%

**10** **Hz**

70.7%

**50** **Hz**

19.6%

设定值

实际值

以带宽为 10 Hz 的一阶系统为例，各图分别显示两个正弦周期。

当输出振幅衰减至低频增益对应振幅的 70.7% 时，即达到闭环带宽（−3 dB 点）。扫频还能够发现机械共振及相位滞后等问题。

## **5. 带宽对工程设计有什么具体帮助？**

|工程任务|带宽的指导作用|
|---|---|
|PID 参数整定|提供量化的整定目标，减少盲目试参|
|三环设计|确定各环动态响应的层级关系|
|Timer 周期设计|初步选择带宽的 10～20 倍或更高作为控制执行频率|
|编码器选型|判断测速分辨率、采样及滤波能否支撑目标带宽|
|机械系统设计|避免激发机械共振|
|性能验收|量化指令跟踪能力及响应速度|
|故障分析|排查超调、振荡、响应迟缓等问题|

工业伺服厂商 Synapticon 的整定指导也是先整定内环，再整定外环，而不是三个环同时调整参数。

Synapticon Documentation+2

**建议你后续的直流有刷力矩电机开发遵循如下流程：**

#chatgpt-mermaid-_r_163_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_163_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_163_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_163_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_163_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_163_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_163_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_163_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_163_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_163_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_163_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_163_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_163_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_163_ p{margin:0;}#chatgpt-mermaid-_r_163_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_163_ .label text,#chatgpt-mermaid-_r_163_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .node rect,#chatgpt-mermaid-_r_163_ .node circle,#chatgpt-mermaid-_r_163_ .node ellipse,#chatgpt-mermaid-_r_163_ .node polygon,#chatgpt-mermaid-_r_163_ .node path{fill:rgb(61, 34, 20);stroke:rgb(172, 79, 35);stroke-width:1px;}#chatgpt-mermaid-_r_163_ .rough-node .label text,#chatgpt-mermaid-_r_163_ .node .label text,#chatgpt-mermaid-_r_163_ .image-shape .label,#chatgpt-mermaid-_r_163_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_163_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_163_ .rough-node .label,#chatgpt-mermaid-_r_163_ .node .label,#chatgpt-mermaid-_r_163_ .image-shape .label,#chatgpt-mermaid-_r_163_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_163_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_163_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_163_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_163_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_163_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_163_ .edgeLabel{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-_r_163_ .edgeLabel p{background-color:rgb(14, 14, 14);}#chatgpt-mermaid-_r_163_ .edgeLabel rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-_r_163_ .labelBkg{background-color:rgba(14, 14, 14, 0.5);}#chatgpt-mermaid-_r_163_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_163_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_163_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_163_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_163_ .icon-shape,#chatgpt-mermaid-_r_163_ .image-shape{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-_r_163_ .icon-shape p,#chatgpt-mermaid-_r_163_ .image-shape p{background-color:rgb(14, 14, 14);padding:2px;}#chatgpt-mermaid-_r_163_ .icon-shape .label rect,#chatgpt-mermaid-_r_163_ .image-shape .label rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-_r_163_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_163_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_163_ .node .neo-node{stroke:rgb(172, 79, 35);}#chatgpt-mermaid-_r_163_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_163_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_163_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_163_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_163_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_163_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_163_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_163_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_163_ [data-look="neo"].node .neo-line path{stroke:rgb(172, 79, 35);filter:none;}#chatgpt-mermaid-_r_163_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_163_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_163_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_163_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_163_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_163_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_163_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_163_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(255, 183, 144);}#chatgpt-mermaid-_r_163_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(255, 183, 144);}#chatgpt-mermaid-_r_163_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_163_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_163_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(40, 17, 5);stroke:rgb(92, 56, 31);stroke-width:1px;}#chatgpt-mermaid-_r_163_ .node rect,#chatgpt-mermaid-_r_163_ .node circle,#chatgpt-mermaid-_r_163_ .node ellipse,#chatgpt-mermaid-_r_163_ .node polygon,#chatgpt-mermaid-_r_163_ .node path{fill:rgb(74, 34, 6);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_163_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_163_ .mermaid-decision .label-container{fill:rgb(40, 17, 5);stroke:rgb(92, 56, 31);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_163_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_163_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_163_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}确定系统动态性能需求整定电流环并测量带宽确定速度环目标带宽整定速度环并测量带宽确定位置环目标带宽整定位置环并测量带宽三环联合测试及性能验收

建立一个核心工程思维：**带宽是控制系统的性能指标，PID 参数是实现该性能指标的手段，Timer 执行频率则是实现该控制算法的软件基础条件。**