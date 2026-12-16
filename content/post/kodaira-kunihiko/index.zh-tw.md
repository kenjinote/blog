---
title: "小平邦彥：日本首位菲爾茲獎得主及其幾何學的交響樂"
description: "探索日本首位菲爾茲獎得主、數學家小平邦彥的生平，以及他從調和積分論到複流形理論的偉大成就。"
slug: "kodaira-kunihiko"
date: "2026-09-20T20:30:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["小平邦彥", "菲爾茲獎", "複幾何"]
---

## 1. 引言

小平邦彥（1915–1997）是首位獲得菲爾茲獎的日本數學家。他對複幾何與代數幾何，尤其是複曲面分類和小平嵌入定理，作出了重要貢獻。本文介紹有資料支持的生平事實與部分主要成果。

## 2. 人生軌跡

小平於1915年生於東京，年輕時便開始彈鋼琴。1949年他前往普林斯頓高等研究院，1954年獲得菲爾茲獎，1967年回到日本繼續研究與教學。

```mermaid
flowchart TD
  A["進入東京帝國大學"] -->|"主修物理和數學"| B["二戰後的孤立研究"]
  B -->|"論文引起外爾的注意"| C["受邀前往普林斯頓高等研究院"]
  C -->|"調和積分論與複幾何的擴展"| D["榮獲菲爾茲獎"]
  D -->|"約翰·霍普金斯大學等"| E["回國培養下一代"]
```

小平關於調和形式的研究促進了以分析方法研究複流形幾何的發展。不同定理的條件各不相同，因此本文不將其籠統描述為對非緊緻流形或任意層的擴展。

## 3. 主要數學成就

小平的數學是極其幾何化和充滿直覺的。

### 3.1 調和積分論的擴展

小平關於調和形式的研究促進了以分析方法研究複流形幾何的發展。不同定理的條件各不相同，因此本文不將其籠統描述為對非緊緻流形或任意層的擴展。

### 3.2 小平嵌入定理

小平嵌入定理將正性與射影性連結起來：緊緻複流形 $X$ 能全純嵌入射影空間，若且唯若它具有正的全純線叢。對緊緻 Kähler 流形，這等價於其 Kähler 類來自整數上同調類。將曲率形式以 $2\pi$ 正規化時，正線叢 $L$ 滿足

$$ [\omega_L] = c_1(L)_\mathbb{R} \in H^2(X, \mathbb{R}) $$

其中 $c_1(L)_\mathbb{R}$ 是整數係數第一陳類在實係數上同調中的像。必須區分係數群：微分形式的上同調類本身並非 $H^2(X,\mathbb Z)$ 的元素。

### 3.3 複曲面的分類與小平維度

小平對複曲面分類作出了重要貢獻。用於高維簇分類的小平維度由飯高茂於 1970 年代發展，並以小平命名。令 $n=\dim X$，其取值為 $-\infty$ 或 $0,1,\ldots,n$ 之一。簇為一般型若且唯若 $\kappa(X)=n$；非一般型簇的小平維度不一定是 $-\infty$。

以下函式只根據已知的小平維度判斷是否為一般型，並不計算小平維度：

```python
def is_general_type(kappa: int, dimension: int) -> bool:
    return kappa == dimension
```

### 3.4 小平-斯賓塞理論

他與唐納德·斯賓塞 (Donald Spencer) 共同創立了複結構的變形理論。這是一項開創性的理論，描述了當圖形的結構連續地產生微小變化時所保持和改變的性質。

## 4. 作為教育家的小平與「數覺」

小平在《The Lazy Mathematician’s Notes》中將掌握數學對象的方式稱為「數覺」。本文將其作為該書表達的數學觀介紹，不把它說成與視覺或聽覺相當的一般能力之科學主張。

## 5. 結論

[小平邦彥](https://kenji.blog/zh-tw/p/kodaira-kunihiko/)留下的數學就像是一部解析學、代數學和幾何學完美和諧交融的宏大交響樂。他直覺的方法和深刻的洞察力至今仍令許多數學家著迷。

## 6. Referencias / References

- [Institute for Advanced Study: Kunihiko Kodaira](https://www.ias.edu/scholars/kunihiko-kodaira)
- [International Mathematical Union: Fields Medal 1954](https://www.mathunion.org/fileadmin/IMU/Prizes/Fields/1954/index.html)
- [MacTutor: Kunihiko Kodaira](https://mathshistory.st-andrews.ac.uk/Biographies/Kodaira/)
- [CiNii Books: Kodaira publication record](https://ci.nii.ac.jp/ncid/BA47847482)
- [Andreas Höring, Kodaira embedding theorem, §4.B](https://math.univ-cotedazur.fr/u/hoering/hodge3/hodge.pdf)
- [Fujino & Reid, The Birational Classification of Algebraic Varieties](https://www.math.kyoto-u.ac.jp/~fujino/Fujino-Reid.pdf)
