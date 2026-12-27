---
title: "指引人类登月的代码：玛格丽特·汉密尔顿与阿波罗11号的软件工程"
date: "2026-09-24T19:44:38+09:00"
description: "1969年，阿波罗11号成功实现了人类首次登月。在其背后，是玛格丽特·汉密尔顿及其团队开发的强大软件。我们将深入解析为现代软件工程奠定基础的她的功绩，以及阿波罗制导计算机（AGC）源代码概览。"
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. 简介：前所未有的登月挑战

1969年7月20日（美国东部夏令时），阿波罗11号登月舱在静海着陆，指令长尼尔·阿姆斯特朗迈出了月面第一步。[NASA任务记录](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html)记载了着陆和舱外活动。

阿波罗制导计算机（AGC）负责引导登月舱和指令舱，并采用了当时相对新兴的集成电路技术。玛格丽特·汉密尔顿在MIT仪器实验室领导飞行软件开发；这项工作由包括她和同事在内的更大团队完成。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [计算机历史博物馆](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASA计算机史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

本文介绍AGC、飞行软件，以及汉密尔顿和同事们的工作。汉密尔顿推动软件开发获得工程工作的认可，阿波罗团队则在实践中建立了相关方法。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. 什么是阿波罗制导计算机（AGC）

阿波罗的制导、导航与控制系统利用传感器等信息计算飞船的位置和速度，并在需要时向推进系统发送控制信号。地面站通过无线电发送指令和数据，同时接收飞船遥测信息。为在飞船上进行实时处理和时间敏感的控制，指令舱和登月舱各装有一台AGC。[NASA《阿波罗新闻参考资料》](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### 硬件限制与独特的架构

AGC是最早大量采用集成电路（IC）的计算机之一。以现代标准来看，其配置极其简陋。

- **时钟频率**: 1.024 MHz（主振荡器频率：2.048 MHz）
- **RAM (可擦写内存)**: 2,048字（每个16位字包含15个数据位和1个奇校验位；总计约4 KiB）
- **ROM (固定内存)**: 36,864字（约72KB）
- **重量**: 约32kg
[AGC规格和NASA计算机史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

在这样有限的资源下，AGC必须同时处理实时的轨道计算、推进器控制、显示器绘制以及来自宇航员的输入。

### 磁芯绳内存：物理编织的代码

Raytheon的熟练工人手工穿引导线。AGC项目参与者后来回忆，一些工程师把这些女工称为“Little Old Ladies”。 [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

固定内存中的软件必须在任务数月前交付，以便制造和测试磁芯绳。封装后的模块很难修改，需要重新布线；不过，在制造完成前发现的错误可以在工厂修正。因此，修改困难促使团队尽早验证软件，但并不意味着软件字面上必须或能够达到绝对完美。[NASA太空计算史资料](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. 玛格丽特·汉密尔顿与软件工程

汉密尔顿在厄尔汉姆学院学习数学，并于1958年获得学士学位。之后，她在MIT与爱德华·洛伦兹合作开发天气预报软件，并于1961年起参与林肯实验室的SAGE项目。她于1965年以程序员身份加入阿波罗项目，后来领导载人任务的飞行软件团队。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007)和[Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton)。

### 汉密尔顿与软件工程的认可

在阿波罗计划早期，软件开发尚未获得与硬件工程同等的职业认可。汉密尔顿后来回忆，她的团队为实时飞行软件开发了方法和工具。这段经历促使她主张应将软件开发视为工程工作并给予相应认可。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

汉密尔顿主张软件开发应作为工程学科获得认可。她解释说，自己开始使用“软件工程”一词，是为了将这项工作与硬件工程区分开，并争取应有的认可。阿波罗飞行软件的方法和工具由更大的团队共同开发。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

一张广为人知的照片中，汉密尔顿站在一摞阿波罗软件打印稿旁边。这张照片让人看到飞行软件开发所涉及的大量文档工作。

***

## 4. 阿波罗11号源代码概览

指令舱程序Comanche 055和登月舱程序Luminary 099的源代码由Virtual AGC与MIT Museum参与数字化，并发布在GitHub上。这些转录文本展现了当时工程师的工作方法与实际解决方案。[阿波罗11号AGC源代码仓库](https://github.com/chrislgarry/Apollo-11)。

### AGC汇编语言与Interpreter

AGC除汇编语言外，还使用了MIT开发的高级解释型语言。Interpreter通过基本子程序调用链执行这些指令，因此可以紧凑地描述向量和矩阵等运算。与直接编写机器码相比，这种方式节省存储空间，但执行时间更长。[NASA计算机史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Executive与Waitlist调度

AGC的Executive和Waitlist分别协调不同类型的工作。Executive按照预先设定的优先级管理最多七个等待中的job，并运行优先级最高的job。Waitlist管理近期最多六个按时间安排的task；到达执行时刻时，task会中断紧急程度较低的job。[AGC Executive/Waitlist技术备忘录](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### 错误处理与重启机制（BAILOUT功能）

发生过载时，重启处理会重新初始化计算机，并从执行流程中预先设定的重启点恢复选定程序。这样，必要工作可以继续，而导致过载的任务不会再次启动。

来源：[NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html)。

## 5. 阿波罗11号程序警报：1202与1201

最终下降过程中，AGC先显示1202程序警报，随后又显示1201。两者都表示Executive无法分配所需的内存区域。

### 警报原因

交会雷达模式开关设置错误，使AGC反复安排处理实际上并不存在的雷达数据的job。可用的core set耗尽后触发了1202警报。之后，一项请求无法获得所需的VAC区域，触发了1201。这些警报不是CPU使用率读数。

### 重启处理与机组响应

每次警报发生后，AGC都会重新启动并初始化，然后从预先设定的重启点恢复选定程序。造成问题的雷达job不会再次启动。负责准备警报代码表的杰克·加曼识别出1202并建议继续下降；史蒂夫·贝尔斯给出了“Go”指令。 [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "交会雷达"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "重启处理"
    participant D as "制导与机组显示"

    R->>A: "开关设置错误导致雷达数据job重复安排"
    A->>E: "job请求占用core set直到没有空闲项"
    E->>A: "无可用core set：触发1202"
    E->>A: "后续VAC请求无空闲区域：触发1201"
    A->>S: "AGC重新启动并初始化"
    S->>D: "恢复选定程序，不再启动致因雷达job"
    D->>A: "恢复制导和机组显示"
```

## 6. 对现代软件开发的影响

阿波罗11号的代码留给我们的，不仅仅是登月这一事实。

### 异步处理与故障安全设计的先驱

NASA在2003年的公告中，将汉密尔顿团队采用的异步软件、优先级调度、端到端测试和人在决策环节中的参与，称为现代可靠软件设计的基础。这些例子说明了如何在资源受限时管理任务，但不能证明它们与每种现代系统都有直接传承关系。[NASA公告](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html)。

### 开源与社区反响

这些代码在克里斯·加里的GitHub仓库于2016年引起更多关注之前，就已在线公开。文件中有一些幽默的名称和注释，例如BURN_BABY_BURN，以及一段莎士比亚引文。[Virtual AGC常见问题](https://www.ibiblio.org/apollo/faq.html)和[Apollo 11代码仓库](https://github.com/chrislgarry/Apollo-11)。

***

## 7. 结语：汉密尔顿的工作与遗产

汉密尔顿领导了阿波罗机载飞行软件开发团队，并推动软件开发获得工程工作的认可。许多工程师和研究人员都为阿波罗的方法及软件工程的发展作出了贡献。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

2016年，巴拉克·奥巴马总统向她颁发了总统自由勋章，这是美国最高的平民荣誉。[白宫公告](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

阿波罗11号AGC拥有36,864个固定存储字和2,048个可擦写存储字。在这些资源限制下设计并测试飞行软件的历史，体现了汉密尔顿、同事和许多其他参与者为实时运行所作的协作。[NASA的AGC规格](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
