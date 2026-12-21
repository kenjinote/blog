---
title: "NVIDIA的历史：从3D图形到AI核心"
description: "从游戏显卡制造商成长为推动现代AI革命的企业：NVIDIA的发展历程。"
slug: "history-of-nvidia"
date: "2026-09-23T01:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "business"
tags:
    - "nvidia"
    - "gpu"
    - "ai"
    - "history"
    - "jensen-huang"
---

在今天的科技行业，几乎每天都能听到NVIDIA这个名字。近年来，随着ChatGPT等生成式AI迅速普及，NVIDIA成为支撑AI计算基础设施的关键企业，并跻身全球最具价值的科技公司之列。

然而，NVIDIA并非从一开始就是AI公司。它最初设计的芯片，是为了更快地渲染PC游戏中的3D画面。一家游戏图形芯片制造商如何成为全球AI基础设施的核心供应商？本文将回顾NVIDIA从1993年创立至今充满波折与创新的历程。

## 1. 从丹尼餐厅起步与3D图形的黎明（1993—1999年）

NVIDIA的故事始于1993年，加利福尼亚州圣何塞一家丹尼餐厅的卡座。当时在LSI Logic担任工程师、出生于台湾的黄仁勋（Jensen Huang），与Sun Microsystems工程师克里斯·马拉科夫斯基和柯蒂斯·普里姆相信，图形技术将引领下一代计算，于是共同创办了公司。

当时，PC正从文本界面转向图形用户界面（GUI），3D游戏仍是小众市场。NVIDIA的第一款产品多媒体芯片NV1采用了专有技术标准，无法兼容微软推动的行业标准DirectX，因此在商业上遭遇重大失败。

面对破产风险和裁员压力，NVIDIA改变了方向：优先实现DirectX兼容，并采用快速开发策略，目标是每六个月推出一款新芯片，开发周期约为竞争对手的一半。这一策略取得了成效。1997年发布的RIVA 128凭借出色性能大受欢迎。

1999年，NVIDIA推出GeForce 256。公司将其定义为世界上第一款“GPU”（图形处理器）。此前由CPU通过软件执行的变换与光照（T&L）等复杂图形计算，改由专用硬件处理。这款芯片推动了PC游戏的发展，也让NVIDIA跻身行业领先者之列。

## 2. 一场大胆押注：CUDA与通用GPU计算（2006年）

2000年代初，NVIDIA在显卡市场与ATI（后来被AMD收购）展开激烈竞争，并持续成长。但CEO黄仁勋的目光已超越游戏画质的提升。

GPU可以同时运行数千个小型计算核心，对海量数据进行并行处理。能否将这种架构用于像素绘制以外的任务，例如科学计算、天气模拟和金融建模？这一构想催生了CUDA（Compute Unified Device Architecture），一个让GPU用于通用计算（GPGPU）的软件开发平台。

CUDA于2006年发布时，华尔街分析师和投资者对此提出强烈批评。支持CUDA需要更大的芯片面积和更高的制造成本，压缩了利润率，而最初几乎没有开发者为这个平台编写程序。数年间，NVIDIA股价表现低迷，批评者质疑公司为何要巨额投资于几乎无人使用的软件。

尽管如此，黄仁勋仍坚信GPU的并行计算能力终将改变计算产业。NVIDIA持续投入CUDA，并支持大学等教育机构。这份耐心成为公司历史上影响最深远的押注之一。

## 3. 深度学习的突破：ImageNet与AlexNet（2012年）

CUDA的潜力在2012年震撼了世界。在评比图像识别准确率的国际赛事ImageNet（ILSVRC）中，由多伦多大学杰弗里·辛顿教授带领的团队开发的AI模型AlexNet以明显优势夺冠。

AlexNet的突破不仅在于采用了受人脑神经网络启发的深度学习，还在于其训练方式：团队使用两块NVIDIA GeForce GTX 580游戏GPU，花费数天处理模型的大量参数。

深度学习训练需要并行重复大量矩阵运算，次数可达数百万甚至数亿。CPU擅长顺序处理，却不适合这类任务；专为并行处理设计的GPU则十分合适。这一结果表明，使用市售NVIDIA GPU训练AI模型，可以比依赖超级计算机数月的方案更快、成本更低。

这一转折有时被称为“AI大爆发”。此后，世界各地的研究人员开始争相购买NVIDIA GPU。NVIDIA也迅速意识到趋势，将投资和研发重心从图形转向AI硬件与软件。

## 4. 成为AI核心：数据中心优势与生态护城河

AI研究从大学实验室走向大型科技公司的竞赛。Google、Amazon、Microsoft、[Meta](/zh-cn/p/history-of-meta-facebook/)（原[Facebook](/zh-cn/p/history-of-meta-facebook/)）等公司开始在自家数据中心部署数以万计的NVIDIA GPU，用于云服务和内部AI研发。

NVIDIA长期投入CUDA的优势逐渐显现。公司销售的不只是芯片，还免费提供了针对深度学习优化的cuDNN等软件库，并使CUDA成为AI开发的事实标准。

TensorFlow和PyTorch等主流AI框架都支持CUDA。围绕NVIDIA GPU与CUDA形成的强大生态系统，也构成了很高的进入门槛。对许多开发者而言，缺少这一组合便很难开发前沿AI。

在硬件方面，NVIDIA陆续推出配备Tensor核心、面向AI计算的Volta、Ampere和Hopper架构。2020年发布的A100与2022年发布的H100，成为全球数据中心AI基础设施的代表性产品。

## 5. ChatGPT带来的冲击与市值跃升（2022年至今）

2022年11月，OpenAI向公众发布ChatGPT，AI由此进入生成式AI的新阶段。它能够生成自然流畅的文字、编写代码并进行推理，引起各行业的广泛关注。

ChatGPT等服务背后的超大型[大语言模型](/zh-cn/p/large-language-models-llm-transformer-prompt-engineering/)（[LLM](/zh-cn/p/large-language-models-llm-transformer-prompt-engineering/)）在训练和推理时也使用NVIDIA GPU。微软为OpenAI搭建的超级计算机配备了数万块NVIDIA GPU。生成式AI热潮让获取NVIDIA芯片成为科技企业乃至国家层面的竞争与战略议题。埃隆·马斯克曾说GPU“比毒品还难买到”，形容了当时激烈的争抢。

随后，NVIDIA数据中心业务的收入和利润以大型企业罕见的速度增长。季度收入同比增长数倍，市值于2023年突破1万亿美元。2024年，NVIDIA超过Apple和Microsoft，曾短暂成为全球市值最高的上市公司。

## 6. 超越硬件，成为平台型企业

今天的NVIDIA早已不只是GPU制造商。它设计服务器CPU Grace，提供收购Mellanox后获得的InfiniBand网络技术，也销售DGX等完整系统，成为能够整合数据中心级软硬件的计算企业。

NVIDIA还拓展到其他领域：用于在虚拟空间模拟现实环境的数字孪生平台Omniverse；供汽车厂商构建自动驾驶系统的NVIDIA DRIVE；以及用于药物研发和气候建模的专用AI系统。

黄仁勋在多次主题演讲中将生成式AI称为新一轮工业革命，并把NVIDIA描述为提供“AI工厂”的企业。正如电力曾驱动工厂，如今数据中心生产的“智能”正在成为新的动力来源。

## 结语：远见与信念带来的回报

NVIDIA的历史始于丹尼餐厅卡座里，为了在3D图形这一小众市场生存而展开的奋斗。它今天的成功并非偶然。

黄仁勋比许多人更早相信并行计算的潜力，尽管受到股东批评，仍长期大力投资CUDA生态。当深度学习兴起时，NVIDIA迅速认识到其重要性，并把公司方向转向AI。远见、坚持与执行速度共同推动NVIDIA从游戏芯片供应商成长为全球[AI核心](/zh-cn/p/technology-deep-learning/)。

AI对社会和商业的改变，将部分依赖GPU的计算能力以及NVIDIA构建的软件平台。全世界都在关注这家科技企业接下来将描绘怎样的未来。
