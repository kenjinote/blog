---
title: "小平邦彦：日本首位菲尔兹奖得主及其几何学的交响乐"
description: "探索日本首位菲尔兹奖得主、数学家小平邦彦的生平，以及他从调和积分论到复流形理论的伟大成就。"
slug: "kodaira-kunihiko"
date: "2026-09-20T20:30:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["小平邦彦", "菲尔兹奖", "复几何"]
---

## 1. 引言

小平邦彦（1915–1997）是首位获得菲尔兹奖的日本数学家。他对复几何与代数几何，尤其是复曲面分类和小平嵌入定理，作出了重要贡献。本文介绍有资料支持的生平事实和部分主要成果。

## 2. 人生轨迹

小平于1915年生于东京，年轻时便开始弹钢琴。1949年他前往普林斯顿高等研究院，1954年获得菲尔兹奖，1967年回到日本继续研究和教学。

```mermaid
flowchart TD
  A["进入东京帝国大学"] -->|"主修物理和数学"| B["二战后的孤立研究"]
  B -->|"论文引起外尔的注意"| C["受邀前往普林斯顿高等研究院"]
  C -->|"调和积分论与复几何的扩展"| D["荣获菲尔兹奖"]
  D -->|"约翰·霍普金斯大学等"| E["回国培养下一代"]
```

小平关于调和形式的研究推动了以分析方法研究复流形几何的发展。不同定理的条件各不相同，因此本文不将其笼统描述为对非紧流形或任意层的扩展。

## 3. 主要数学成就

小平的数学是极其几何化和充满直觉的。

### 3.1 调和积分论的扩展

小平关于调和形式的研究推动了以分析方法研究复流形几何的发展。不同定理的条件各不相同，因此本文不将其笼统描述为对非紧流形或任意层的扩展。

### 3.2 小平嵌入定理

小平嵌入定理将正性与射影性联系起来：紧致复流形 $X$ 能够全纯嵌入射影空间，当且仅当它具有正的全纯线丛。对紧致 Kähler 流形，这等价于其 Kähler 类来自整数上同调类。将曲率形式按 $2\pi$ 归一化时，正线丛 $L$ 满足

$$ [\omega_L] = c_1(L)_\mathbb{R} \in H^2(X, \mathbb{R}) $$

其中 $c_1(L)_\mathbb{R}$ 是整数系数第一陈类在实系数上同调中的像。需要区分系数群：微分形式的上同调类本身并不属于 $H^2(X,\mathbb Z)$。

### 3.3 复曲面的分类与小平维数

小平对复曲面分类作出了重要贡献。用于高维簇分类的小平维数由饭高茂在 20 世纪 70 年代发展，并以小平命名。令 $n=\dim X$，其取值为 $-\infty$ 或 $0,1,\ldots,n$ 之一。簇为一般型当且仅当 $\kappa(X)=n$；非一般型簇的小平维数不一定是 $-\infty$。

下面的函数只根据已知的小平维数判断是否为一般型，并不计算小平维数：

```python
def is_general_type(kappa: int, dimension: int) -> bool:
    return kappa == dimension
```

### 3.4 小平-斯宾塞理论

他与唐纳德·斯宾塞 (Donald Spencer) 共同创立了复结构的变形理论。这是一项开创性的理论，描述了当图形的结构连续地产生微小变化时所保持和改变的性质。

## 4. 作为教育家的小平与“数觉”

小平在《The Lazy Mathematician’s Notes》中将把握数学对象的方式称为“数觉”。本文把它作为该书中表达的数学观介绍，而不将其说成与视觉或听觉相当的一般能力的科学论断。

## 5. 结论

[小平邦彦](https://kenji.blog/zh-cn/p/kodaira-kunihiko/)留下的数学就像是一部解析学、代数学和几何学完美和谐交融的宏大交响乐。他直觉的方法和深刻的洞察力至今仍令许多数学家着迷。

## 6. Referencias / References

- [Institute for Advanced Study: Kunihiko Kodaira](https://www.ias.edu/scholars/kunihiko-kodaira)
- [International Mathematical Union: Fields Medal 1954](https://www.mathunion.org/fileadmin/IMU/Prizes/Fields/1954/index.html)
- [MacTutor: Kunihiko Kodaira](https://mathshistory.st-andrews.ac.uk/Biographies/Kodaira/)
- [CiNii Books: Kodaira publication record](https://ci.nii.ac.jp/ncid/BA47847482)
- [Andreas Höring, Kodaira embedding theorem, §4.B](https://math.univ-cotedazur.fr/u/hoering/hodge3/hodge.pdf)
- [Fujino & Reid, The Birational Classification of Algebraic Varieties](https://www.math.kyoto-u.ac.jp/~fujino/Fujino-Reid.pdf)
