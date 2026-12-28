---
title: "ABC予想とIUT理論：証明の主張と続く議論"
date: "2026-09-14T13:00:00+09:00"
lastmod: 2026-12-28
slug: "abc-conjecture"
image: "eyecatch.jpg"
categories: ["mathematics", "science"]
tags: ["ABC Conjecture", "Number Theory", "IUT Theory", "Shinichi Mochizuki"]
draft: false
description: "ABC予想の内容、望月新一教授のIUT理論による証明の主張、査読誌掲載と数学界の未解決の議論を、数式と出典を添えて整理します。"
---

## ABC予想とは

どの2つも互いに素な正の整数 $a,b,c$ が $a+b=c$ を満たすとします。正整数 $n$ の**根基**を、$n$ を割り切る相異なる素数の積

$$\operatorname{rad}(n)=\prod_{p\mid n}p$$

と定義します。たとえば $n=2^3\cdot 3^2$ なら $\operatorname{rad}(n)=2\cdot3=6$ です。根基は素因数の指数を無視するため、整数そのものより小さくなることがあります。

ABC予想は、任意の $\varepsilon>0$ に対して定数 $K_\varepsilon$ が存在し、すべてのそのような組について

$$c\le K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon}$$

となる、という主張です。1985年にジョゼフ・オステルレとデイヴィッド・マッサーが定式化しました。定数は $\varepsilon$ に依存します。この予想は、和と素因数分解との間に強い制約があることを表しますが、「$a$ と $b$ が小さな素因数を持てば、$c$ に大きな素因数が必ず現れる」という単純な規則ではありません。

## IUT理論による証明の主張

京都大学の望月新一教授は2012年に、ABC予想を含むディオファントス幾何の問題に取り組む新しい枠組みとして、宇宙際タイヒミュラー理論（IUT理論）の論文を公開しました。IUTは数体上の楕円曲線を含む算術的対象を扱い、テイヒミュラー理論、ホッジ・アルケロフ理論、遠アーベル幾何などを組み合わせた非常に技術的な理論です。ホッジ劇場やログ・テータ格子などの概念を用いて、異なる構造の間で算術情報を比較することを目指します。これを「加法と乗法を別々の宇宙に分ける」とだけ説明すると、理論の内容を誤って単純化します。

望月教授はIUTからABC予想が従うと主張しています。論文4編は長い査読を経て、2021年に『Publications of the Research Institute for Mathematical Sciences』（PRIMS）第57巻の特集号に掲載されました。掲載された事実は重要ですが、それだけで数学界全体の合意や、議論の終結を意味するものではありません。

## 何が議論されているのか

ピーター・ショルツとヤコブ・スティックスは2018年の報告で、特にIUT第III論文の定理3.11から系3.12に進む箇所に、ABC予想へつながる議論の欠落があると論じました。望月教授はこの批判は理論の誤解に基づくとして反論しています。2025年の報告でも自らの立場を詳しく述べています。ここで紹介したのは各著者の主張の要約であり、IUTの証明を独立に検証したものではありません。

IUT論争では、望月教授の証明主張とScholze・Stixの批判を区別して扱います。2026年12月に公開されたABCの形式化は別の進展であり、次節では検査の範囲と元の主張との関係を明記します。

## 2026年12月の新たな発表

2026年12月7日の時点では、発表に添えられた41件のLeanファイルは定理の主張だけで、証明は`sorry`で置かれていました。その後、Luke Sernauが証明を含む読みやすいLean版を公開しました。ウォータールー大学のMichael Rubinsteinは、数体上のABCを含む第1〜6主張の証明を独立にコンパイル・検査し、複数のLeanカーネルで確認したと報告しています。ただし、Sernau版の主張は12月7日版と近いものの完全一致せず、両者を結ぶLean定理もありません。形式検証が確認するのは符号化された主張と定義に対する証明であり、手作業で定義した概念が古典的なABCの標準定義と一致するかは別途確認が必要です。これは重要な形式化の進展ですが、検査された範囲と定義の対応を踏まえて評価する必要があります。[Sernau版](https://github.com/lsernau/abc-lean)・[Rubinsteinの説明](https://math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

公開リポジトリはLean 4.36.0を固定しており、最新コミットは4.36.0ではビルドできますが、4.37.1と4.38.0-rc2では失敗と表示されています。この表示はビルド互換性の状況であり、証明の数学的な正否を示すものではありません（[公開ビルド状況](https://reservoir.lean-lang.org/@lsernau/Arithmetic)）。

## フェルマーの最終定理との関係

ABC予想が正しければ、フェルマーの最終定理 $x^n+y^n=z^n$（$n\ge3$ の正整数解はない）も導けます。これは定理がまだ証明されていないという意味ではありません。フェルマーの最終定理はアンドリュー・ワイルズらによってすでに証明されており、ここではABC予想がもたらす**別の含意**を説明します。

理由は簡潔です。もし互いに素な正整数解 $x,y,z$ があれば、任意の正整数 $k$ に対して $(x^{nk},y^{nk},z^{nk})$ も互いに素な和の組になります。一方、$\operatorname{rad}(x^{nk}y^{nk}z^{nk})=\operatorname{rad}(xyz)$ は一定のまま、$z^{nk}$ は際限なく大きくなります。したがって、固定した $\varepsilon>0$ に対するABCの上界を破る組が無限にでき、予想に反します。

[Leanの定理主張アーカイブ（Levent Alpöge）](https://alpo.ge/statements_only.tar.gz); [独立解説（Michael O. Rubinstein、ウォータールー大学）](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

## 参考資料

- [ABC予想の標準的な定式化（Jordan S. Ellenberg）](https://arxiv.org/abs/math/9909098)
- [PRIMS 2021年IUT特集号](https://ems.press/journals/prims/issues/1507)
- [ショルツ・スティックス報告（2018年）](https://www.math.uni-bonn.de/people/scholze/WhyABCisStillaConjecture.pdf)
- [望月教授によるIUT報告（2025年10月）](https://www.kurims.kyoto-u.ac.jp/~motizuki/IUT-report-2025-10.pdf)
- [IUT理論の概説（望月教授、2012年）](https://www.kurims.kyoto-u.ac.jp/~motizuki/Panoramic%20Overview%20of%20Inter-universal%20Teichmuller%20Theory.pdf)

この記事は論争の経緯と基本的な数式を紹介する短い概説であり、IUT論文の証明を再構成・判定するものではありません。
