---
title: "人類を月に導いたコード：マーガレット・ハミルトンとアポロ11号のソフトウェア工学"
date: "2026-09-24T19:44:38+09:00"
description: "1969年、人類初の月面着陸を成功させたアポロ11号。その背後には、マーガレット・ハミルトンと彼女のチームが開発した堅牢なソフトウェアがありました。現代のソフトウェア工学の礎を築いた彼女の功績と、アポロ誘導コンピュータ（AGC）のソースコードの全貌を徹底解説します。"
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. はじめに：月面着陸という前代未聞の挑戦

1969年7月20日（米東部夏時間）、アポロ11号の月着陸船は静かの海に着陸し、船長ニール・アームストロングが月面に最初の一歩を記しました。着陸と船外活動の記録は[NASAのミッション資料](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html)にまとめられています。

着陸船と司令船の誘導を担ったアポロ誘導コンピュータ（Apollo Guidance Computer、AGC）は、当時新しかった集積回路を採用した機上コンピュータでした。マーガレット・ハミルトンはMIT計器研究所で飛行ソフトウェアの開発を率い、実装は彼女を含むチームが担いました。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASAの技術史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

本記事では、AGCの構成と飛行ソフトウェア、そしてハミルトンと同僚たちの仕事をたどります。彼女はソフトウェア開発を工学として評価するよう働きかけ、アポロのチームはその実践を築きました。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. アポロ誘導コンピュータ（AGC）とは何か

アポロの誘導・航法・制御システムは、センサーなどの情報から宇宙船の位置や速度を求め、必要に応じて推進系へ制御信号を出しました。地上局は無線で指令やデータを送り、機上情報のテレメトリを受信しました。一方、複数の処理をリアルタイムで行い、時間制約のある機体制御を担うため、司令船と月着陸船にはそれぞれAGCが搭載されました。[NASA Apollo News Reference](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### ハードウェアの制約と独自のアーキテクチャ

AGCは、集積回路（IC）を大々的に採用した最初期のコンピュータの一つです。その仕様は現代の基準からすると驚くほど貧弱でした。

- **クロック周波数**: 1.024 MHz（マスター発振器は2.048 MHz）
- **RAM (Erasable Memory)**: 2,048ワード（1ワード = 16ビット、うち15データビットと奇数パリティ1ビット。容量換算で約4 KiB）
- **ROM (Fixed Memory)**: 36,864ワード（約72キロバイト）
- **重量**: 約32kg
[AGCの仕様とNASAの技術史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

この限られたリソースで、リアルタイムの軌道計算、スラスターの制御、ディスプレイの描画、宇宙飛行士からの入力処理を同時にこなさなければなりませんでした。

### コアロープメモリ：物理的に編み込まれたコード

熟練したRaytheonの作業員が導線を手作業で通しました。AGCプロジェクト関係者の回想によると、一部の技術者は女性作業員を「Little Old Ladies」と呼んでいました。 [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

固定メモリに格納するソフトウェアは、ロープの製造と試験に間に合うよう、ミッションの数か月前に確定する必要がありました。封止されたモジュールの変更には再配線が必要で簡単ではありませんでしたが、製造完了前に見つかった誤りは工場で修正できました。つまり、変更の難しさが早期の検証を強く促しました。[NASAの技術史資料](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. マーガレット・ハミルトンとソフトウェア工学

ハミルトンはアールハム大学で数学を学び、1958年に学士号を取得しました。その後MITでエドワード・ローレンツと気象予測ソフトウェアに取り組み、1961年からリンカーン研究所のSAGE計画に参加しました。1965年にアポロ計画へプログラマーとして加わり、後に有人ミッション用飛行ソフトウェアのチームを率いました。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007)および[Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton)。

### ハミルトンとソフトウェア工学の認知

アポロ計画の初期、ソフトウェア開発はハードウェア工学と同じ専門的評価をまだ得ていませんでした。ハミルトンは後に、チームがリアルタイム飛行ソフトウェアの方法やツールを作り上げたと振り返っています。その経験が、ソフトウェア開発も工学の仕事として認められるべきだという彼女の主張につながりました。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

ハミルトンは、ソフトウェア開発も工学分野として正当に評価されるべきだと主張しました。ハードウェア工学と区別し、その評価を求めるために「software engineering」という言葉を使い始めたと本人は説明しています。アポロの飛行ソフトウェアに使われた方法やツールは、より大きなチームの協働で築かれました。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

よく知られた写真には、アポロのソフトウェア印刷物の束の横に立つハミルトンが写っています。飛行ソフトウェア開発に伴う膨大な文書作業を伝える一枚です。

***

## 4. アポロ11号ソースコードの全貌

司令船のプログラムComanche 055と月着陸船のプログラムLuminary 099のソースコードは、Virtual AGCとMIT Museumによってデジタル化され、GitHubで公開されています。転記されたコードから、当時の技術者たちの作業方法や実務的な工夫を読み取れます。[Apollo 11 AGCソースコードリポジトリ](https://github.com/chrislgarry/Apollo-11)。

### AGCアセンブリとInterpreter

AGCではアセンブリ言語に加え、MITが開発した解釈型の高水準言語も使われました。Interpreterはその命令を基本命令のサブルーチン連鎖として実行し、ベクトルや行列などの計算をコンパクトに記述できました。直接の機械語より記憶領域を節約できる一方、実行にはより時間がかかりました。[NASAの計算機史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### ExecutiveとWaitlistによるスケジューリング

AGCのExecutiveとWaitlistは異なる種類の作業を調整しました。Executiveはあらかじめ割り当てられた優先度に従って最大7件の待機ジョブを管理し、最も優先度の高いジョブを実行しました。Waitlistは近い将来に開始する最大6件の時間指定タスクを管理し、予定時刻になると、より緊急度の低いジョブを中断してタスクを実行しました。[AGC Executive/Waitlist技術メモ](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### エラー処理と再起動メカニズム（BAILOUT機能）

過負荷時の再起動処理はコンピュータを再初期化し、選択されたプログラムを実行途中の所定の再開点から再開しました。これにより、過負荷の原因となったジョブを再開せずに、必要な処理を続けられました。

出典： [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Apollo 11のプログラムアラーム：1202と1201

最終降下中、AGCには1202、続いて1201のプログラムアラームが表示されました。どちらもExecutiveで必要な記憶領域を確保できなかったことを知らせるものでした。

### アラームの原因

ランデブーレーダーのモードスイッチ設定が誤っていたため、AGCは実際には存在しないレーダーデータを処理するジョブを繰り返し予定しました。空きコアセットがなくなると1202が発生し、その後、VAC領域を必要とする要求に空きがなかったため1201が発生しました。これらはCPU使用率の数値ではありません。

### 再起動処理と乗組員の対応

各アラームでAGCは再起動・再初期化され、選択されたプログラムを実行中の所定の再開点から再開しました。原因となったレーダージョブは再開対象に含めませんでした。警報一覧を準備していたジャック・ガーマンが1202を認識して降下継続を助言し、スティーブ・ベイルズが「Go」を出しました。 [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "ランデブーレーダー"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "再起動処理"
    participant D as "誘導・乗組員表示"

    R->>A: "スイッチ設定によりレーダーデータのジョブが反復"
    A->>E: "ジョブ要求でコアセットを割当て、空きがなくなる"
    E->>A: "コアセット不足で1202を発報"
    E->>A: "後続のVAC要求に空きがなく1201を発報"
    A->>S: "AGCを再起動・再初期化"
    S->>D: "選択プログラムを再開点から再開。原因ジョブは再開しない"
    D->>A: "誘導処理と乗組員への表示を再開"
```

## 6. 現代のソフトウェア開発への影響

アポロ11号のコードは、単に月へ行ったという事実以上のものを私たちに残しました。

### 非同期処理とフェイルセーフ設計の先駆け

NASAは2003年の発表で、ハミルトンのチームが取り組んだ非同期ソフトウェア、優先度スケジューリング、エンドツーエンドテスト、人間が判断に関与する仕組みを、現代の高信頼ソフトウェア設計の基礎となる要素として紹介しました。これらは資源が限られたシステムで処理を管理する考え方を示しますが、個々の現代システムへの直接的な系譜を証明するものではありません。[NASAの発表](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html)。

### オープンソースとコミュニティの反応

ソースコードは以前からオンラインで公開されており、2016年にクリス・ギャリーのGitHubリポジトリが広く注目されました。ファイルには「BURN_BABY_BURN」のようなユーモラスな名前やシェイクスピアの引用が含まれています。[Virtual AGC FAQ](https://www.ibiblio.org/apollo/faq.html)、[Apollo 11リポジトリ](https://github.com/chrislgarry/Apollo-11)。

***

## 7. 結論：ハミルトンの仕事とその遺産

ハミルトンはアポロの機上飛行ソフトウェアを開発したチームを率い、ソフトウェア開発を工学の仕事として認めるよう働きかけました。アポロの手法とソフトウェア工学の発展には、多くの技術者や研究者が関わっています。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

2016年、バラク・オバマ大統領は彼女に大統領自由勲章を授与しました。この勲章は米国の文民向け最高位の栄誉です。[ホワイトハウスの発表](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

アポロ11号のAGCには36,864語の固定メモリと2,048語の消去可能メモリがありました。限られた資源のもとで飛行ソフトウェアを設計・検証し、リアルタイムの運用を支えた歴史は、ハミルトンと同僚を含む多くの人々の協働を示しています。[NASAのAGC資料](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
