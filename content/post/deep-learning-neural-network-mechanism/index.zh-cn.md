---
title: "深度学习如何工作：神经网络的学习与表征"
description: "介绍从感知机到Transformer的神经网络学习原理、主要架构，以及深度学习与计算资源的关系。"
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## 引言：智能的机械论解释

据估计，人类大脑约有860亿个神经元。人工神经网络虽然借用了生物学的一些名称和概念，但并不是复现大脑电信号或学习过程的模拟器。现代深度学习通常针对由数据定义的任务优化参数化函数，并学习将输入映射到输出的有用表征。

本文介绍神经网络如何从数据中学习表征，内容从感知机延伸到Transformer模型，并梳理其历史、数学、技术和经济背景。

## 第一章：历史背景与神经网络的黎明

### 感知机的诞生与局限

人工神经网络的历史可以追溯到1957年弗兰克·罗森布拉特（Frank Rosenblatt）提出的“感知机（Perceptron）”。感知机对多个输入进行加权求和，只有当总和超过某个阈值时才会激活（输出为1），这是一个非常简单的线性分类器。它是第一个模仿生物神经元行为的数学模型，在当时甚至被寄予厚望：“能够自我学习，最终能够行走、说话甚至自我复制”。

不过，单层感知机无法表示XOR（异或）这类线性不可分的问题。明斯基和派普特在1969年的著作《Perceptrons》中从数学上分析了这类局限。把神经网络研究的停滞完全归因于这本书过于简单化；研究经费、计算能力等多种因素也发挥了作用。

### 反向传播与多层化的突破

多层网络训练的重要方法之一是反向传播：它利用链式法则反向计算误差梯度。相关思想在20世纪80年代以前已有先例，但Rumelhart、Hinton、Williams等人在该年代展示了它在学习中的效果，并推动了它的普及。带隐藏层的网络可以表示比单层模型更复杂的非线性函数；深度学习走向实用也依赖数据、计算资源、初始化和优化方法的改进。

由此，神经网络获得了非线性表达能力，复杂的模式识别成为可能。然而，受限于当时计算机的计算能力，以及梯度消失问题（随着层数加深，学习信号衰减的现象）等障碍，真正实现“深度（Deep）”学习，还需要等待数十年的岁月和硬件的进化。

## 第二章：深度学习的数学与物理基础

### 激活函数与非线性的引入

非线性是神经网络表示复杂关系的重要条件。许多涉及图像、音频或语言的任务，很难只用一次线性变换来分类或预测。层之间的激活函数为网络提供了非线性表达能力。

过去主流使用的是Sigmoid函数和tanh函数，但它们容易引发梯度消失问题。在现代深度学习中，主要使用ReLU（Rectified Linear Unit）及其衍生形式。

$$ f(x) = \max(0, x) $$

ReLU计算简单，且对于正输入可以保留梯度；与基于Sigmoid的函数相比，这有时有助于优化深层网络。但ReLU并不能消除梯度消失或其他训练问题。

### 损失函数与梯度下降法：能量地形的探索

模型的学习本质上是一个寻找使“损失函数（Loss Function）”最小化的参数（权重和偏置）的优化问题。从物理学的视角来看，这可以比作一个球在广阔而高维的“能量地形（Energy Landscape）”中，向着最低的谷底（最优解）滚落的过程。

常用方法包括梯度下降及其随机和小批量变体。Adam、RMSprop等自适应优化器也被广泛使用。能量地形是帮助直观理解的比喻，实际训练并非简单的小球滚落，通常也不保证找到全局最优解。

### 数据表征与流形假设（Manifold Hypothesis）

深度学习处理图像和语言等高维数据的一种解释是“流形假设”。它认为，至少对部分现实数据而言，观测值并非均匀散布在整个高维空间，而是集中在低维结构附近。这并不是适用于所有数据的定理，其有效性取决于领域和数据集。

神经网络通过堆叠层来变换表征，并可以学习供后续分类器使用的特征。把这一过程比作逐渐“解开”流形有助于直观理解，但这不保证每一层都如此工作，也不保证最终表征总是线性可分的。

## 第三章：架构的演进与世界的认知方式

深度学习根据处理数据的性质，发展出了专门化的架构。

### CNN（卷积神经网络）：空间的认知

在图像识别领域带来革命的是CNN。受生物视觉皮层局部感受野启发的这一模型，通过交替堆叠“卷积层（Convolutional Layer）”和“池化层（Pooling Layer）”来从图像中提取特征。

```mermaid
graph TD
    A["输入图像 (像素)"] -->|"卷积"| B["边缘・轮廓检测 (低级特征)"]
    B -->|"卷积 + 池化"| C["纹理・部件检测 (中级特征)"]
    C -->|"卷积 + 池化"| D["整体对象识别 (高级特征)"]
    D -->|"全连接层"| E["分类 (例: 猫)"]
```

卷积具有平移等变性：输入发生平移时，特征图也会相应移动。池化、步幅和数据增强可能提升模型对位置变化的鲁棒性，但通常不能保证CNN无论目标出现在哪里都能以相同方式识别。AlexNet在2012年ImageNet大规模视觉识别挑战赛中显著降低错误率，推动了人们对深层CNN的关注。

### RNN与LSTM：时间的认知

RNN（循环神经网络）用于处理语音或文本等顺序很重要的序列数据。它把过去的信息保存在内部状态中，但在长序列中可能难以保留梯度或信息。LSTM（Long Short-Term Memory）旨在缓解这个问题，其细胞状态和门控机制（遗忘门、输入门、输出门）控制信息如何保留与更新。LSTM并未彻底消除长期依赖问题，但在机器翻译、语音识别等任务中发挥过作用。

### Transformer：自注意力机制（Self-Attention）与上下文关系

2017年，Google研究人员发表的论文《Attention Is All You Need》彻底改变了世界。这就是Transformer模型的诞生。

Transformer使用自注意力直接计算序列中各位置之间的关系。原论文的编码器可以并行计算不同位置，并以较短路径表示远距离依赖。不过，自回归解码器会遮蔽未来位置，并按顺序生成词元。标准自注意力的计算量和内存需求也会随序列长度显著增长，因此处理长输入需要额外方法。这并不意味着模型像人一样“完全理解”上下文。

包括GPT系列在内的许多大型语言模型，以及部分图像生成系统使用了Transformer。但并非所有先进AI系统都基于这一架构，不同任务也会采用其他结构。

## 第四章：支撑深度学习的经济与物理基础

### 缩放定律（Scaling Laws）

缩放定律描述的是在特定条件和已测范围内，模型规模、数据、训练计算量与损失之间观察到的近似幂律关系。它并不表示性能呈指数级提升，而且受到数据质量、训练方法、推理成本和可用计算量等因素限制。后续研究还讨论了如何在固定计算预算下分配模型规模和训练数据。扩大规模是重要研究方向之一，但不能取代算法或数据改进。

### 计算机架构与电力的物理学

深度学习的发展受益于适合并行计算的GPU、TPU等硬件，也受益于内存、网络和高效数值格式的进步。训练和运行大型模型可能需要大量计算资源和电力，因此提高效率同样重要。量子计算机和神经形态芯片仍属研究领域，尚未成为通用深度学习的成熟替代方案，也不存在必须转向这些技术的要求。

## 结论：AI与我们的未来

从感知机简单数学模型发展而来的神经网络，如今已成为处理语言和图像、并应用于包括科学研究在内许多领域的系统。这并不能证明这些系统以与人类相同的方式理解或创作。深度学习是数据、数学、软件、计算硬件和经济资源相互交汇的技术基础。

理解AI系统如何处理输入并生成预测或输出，有助于同时评估其能力与局限。这也是审慎思考这些系统与人类智能有哪些相同和不同之处的起点。

## 参考资料

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton, and Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes, and Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville, and Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter and Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever, and Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)
