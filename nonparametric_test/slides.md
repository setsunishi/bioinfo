---
title: "生物情報処理演習 第11回（最終回）"
subtitle: "統計学的仮説検定 ⑤ 〜ノンパラメトリック検定と全5回総まとめ〜"
author: "生物情報処理演習"
date: "2026-12-08"
output: powerpoint_presentation
---

# 今日のゴール（What & Why）

### 「正規分布を仮定できないデータ」を正しく検定し、全5回の統計検定を体系的に使い分ける

- **1. パラメトリック検定とノンパラメトリック検定の本質的な違いを理解する**
  - 正規性・等分散性の仮定が崩れたデータや、外れ値・順序尺度（グレード・評点）に強い「順位変換」の考え方
- **2. 実験デザインに応じた3大ノンパラメトリック検定をRで実行できる**
  - 対応なし2群：**Wilcoxonの順位和検定（＝Mann-WhitneyのU検定）**（`wilcox.test`）
  - 対応あり3群以上：**Friedman検定**（`friedman.test`）
  - 対応なし3群以上：**Kruskal-Wallis検定**（`kruskal.test`）＋ Holm補正多重比較（`pairwise.wilcox.test`）
- **3. 2つの「発見（Wow!）」体験で実データの落とし穴を掴む**
  - 【発見①】同じデータ（`kadai2.tsv`）で体感する **ノンパラ vs パラメトリック（ANOVA）の検出力の差**（発展課題4）
  - 【発見②】全体検定（Friedman）は有意なのに、小標本の多重比較では全ペア非有意になる現象（発展課題5）
- **4. 全5回（第7回〜第11回）の「統計検定選び完全マップ」を自分の武器にする**

# 生物統計・仮説検定ロードマップ（全5回完結！）

### 第7回〜第11回：生物実験で出会うほぼすべての基本検定を完全カバー

::: columns
::: {.column width="50%"}
- **第7回：1標本 & 対応のあるt検定**
  - 同一個体の前後比較（引き算によるノイズ相殺）
- **第8回：独立2群の検定（対応なし）**
  - 異なる2群の比較（Student vs Welch）
- **第9回：1元配置分散分析と多重比較**
  - 1要因3群以上の比較（ANOVA・Tukey・Holm・Dunnett・CLD：Compact Letter Display）
:::
::: {.column width="50%"}
- **第10回（前回）：2元配置分散分析と交互作用**
  - 2要因の主効果・交互作用（`Y ~ A * B`）と反復測定ANOVA（`Y ~ A + Panel`）
- **👉 第11回（最終回）：ノンパラメトリック検定**
  - **正規分布を仮定できないデータ・順序尺度**の検定（Wilcoxon・Friedman・Kruskal-Wallis）
  - **全5回の検定選択フローチャートの総仕上げ！**
:::
:::

# 本日のタイムラインと「練習／提出課題」の区分

### どこが練習で、どこが提出課題かを最初にクリアにして進めよう！

::: columns
::: {.column width="50%"}
### Part 1：理論 ＆ 授業内練習1〜3（約40分・提出不要）
1. パラメトリック vs ノンパラメトリック（データの尺度・変数変換・順位変換）
2. **練習1（`exercise1.tsv`）**：対応なし2群の順序尺度（Wilcoxon順位和検定＝Mann-Whitney U検定）
3. **練習2（`exercise2.tsv`）**：対応あり3時点の順序尺度（Friedman検定＋対応ありHolm多重比較）
4. **練習3（`exercise3.tsv`）**：対応なし3群の順序尺度（Kruskal-Wallis検定＋Holm多重比較）
:::
::: {.column width="50%"}
### Part 2：本日の提出課題（全5問・100点満点）
- **Web課題ワークブック（`kadai11_interactive.html`）に入力して提出！**
  - **課題1（20点）**：年齢別5群のホルモン濃度（`kadai1.tsv`）のBartlett検定＆Kruskal-Wallis検定
  - **課題2（20点）**：`kadai1.tsv` の総当たりWilcoxon（Holm補正）とWelchのANOVA比較
  - **課題3（20点）**：肥満度4群と寿命（`kadai2.tsv`）のKruskal-Wallis検定＆Holm多重比較
  - **発展4（20点）**：`kadai2.tsv` での **ノンパラ vs パラメトリック（ANOVA+Tukey）検出力対決**【Wow①】
  - **発展5（20点）**：`exercise2.tsv` の **Friedman検定と多重比較の保守性**＋全5回検定選び総まとめ【Wow②】
:::
:::

# 生成AI活用ガイド（第11回・最終回編）

### 「どの検定を選ぶべきか？」の理由をAIと議論して根拠を言語化しよう！

::: columns
::: {.column width="50%"}
### ⭕ 理解が深まる良い質問例
- 「`wilcox.test()` を実行したときに出る `cannot compute exact p-value with ties` はエラーなの？ 統計的にどう処理されているの？」
- 「`kadai2.tsv` でKruskal-Wallis＋Wilcoxon(Holm)では `B vs C` が非有意なのに、ANOVA＋Tukeyでは有意になった理由を検出力の観点から説明して」
- 「Friedman検定が $p=0.0067$ で有意なのに、多重比較のHolm補正で全ペア $p=0.11$ になった結果を、論文ではどう表現するのが適切？」
:::
::: {.column width="50%"}
### △ もったいない使い方
- 「私のデータにどの検定を使えばいいか、前提条件も聞かずに決めて」
  - 統計検定の選択は**「データの尺度」「対応の有無」「群の数・要因の数」「分布（正規性・外れ値）」**の4つを自分で確認して初めて正しく判断できます。まずは箱ひげ図とドットプロットで自分の目でデータを見よう！
:::
:::

# 【理論】パラメトリック検定 vs ノンパラメトリック検定

### 「母集団の分布を仮定するか、順位（Rank）に変換して分布の仮定を外すか」

::: columns
::: {.column width="50%"}
### パラメトリック検定（第7〜10回）
- **前提**：母集団が**正規分布**（さらに手法により等分散）に従う計量尺度データ（長さ・重さ・濃度など）。
- **着目する代表値**：**平均値**と**分散**。
- **長所**：前提を満たすとき**検出力（真の差を見つける力）が最も高い**。2元配置ANOVAで交互作用も検定できる。
- **短所**：極端な外れ値や強い歪み、順序尺度（5段階評価・グレード等）には不向き。
:::
::: {.column width="50%"}
### ノンパラメトリック検定（第11回）
- **前提**：母集団の分布に特定の形（正規分布など）を仮定しない（**分布フリー**）。
- **仕組み**：すべての実測値を小さい順に**「順位（1位, 2位, …, $N$位）」**へ変換し、**順位の和**で検定する（代表値は**中央値**のイメージ）。
- **長所**：外れ値・歪んだ分布・**順序尺度**に強く、小標本でも安全に使える。
- **短所**：元の数値の大きさを順位に丸めるため、正規分布データではパラメトリック検定より**検出力がやや低い**。
:::
:::

# 【理論】データの尺度と「変数変換」というもう1つの選択肢

### 検定を選ぶ前に「どんなデータか？」を見極めよう

::: columns
::: {.column width="50%"}
### データの4尺度と検定の対応
1. **比例尺度・間隔尺度（計量尺度）**：体重、収量、濃度、温度など（数値の間隔に意味がある）
   - 正規性あり $\rightarrow$ **パラメトリック検定（t検定・ANOVA）**
   - 歪み・外れ値あり $\rightarrow$ 変数変換または**ノンパラメトリック検定**
2. **順序尺度**：血圧グレード、5段階アンケート、病害スコア（0〜5）など（大小の順序のみ意味がある）
   - $\rightarrow$ **ノンパラメトリック検定**が原則！
3. **名義尺度**：血液型、遺伝子型、発芽の有無（カテゴリのみ）
   - $\rightarrow$ $\chi^2$ 適合度検定・Fisherの正確確率検定など
:::
::: {.column width="50%"}
### 変数変換によるパラメトリック化（参考）
- 正規分布から外れた計量データでも、適切な変換で正規分布に近づけられる場合がある：
  - **対数変換（$\log X$）**：右に裾が長い濃度・菌数・遺伝子発現量など
  - **平方根変換（$\sqrt{X}$）**：カウント数（ポアソン分布に近いデータ）
  - **アークサイン変換（$\arcsin\sqrt{p}$）**：割合・パーセントデータ（発芽率など）
  - **Box-Cox変換**：データから最適なべき乗変換を自動探索
- ⚠️ **ノンパラでも注意すべきケース**：群間で**分散や分布の形が極端に異なる**場合、順位検定でも「中央値の差」以外の形状差に反応することがある。
:::
:::

# 【理論】2群のノンパラメトリック検定：Wilcoxonの2つの検定

### 名前が似ているので要注意！「符号順位検定（対応あり）」vs「順位和検定（対応なし）」

::: columns
::: {.column width="50%"}
### ① Wilcoxonの符号順位検定（対応あり）
- **対応するパラメトリック検定**：1標本t検定 / 対応のあるt検定（第7回）
- **仕組み**：同一個体の前後差 $d_i = x_i - y_i$ をとり、絶対値 $|d_i|$ に順位をつけ、プラスの順位和とマイナスの順位和を比べる。
- **Rコマンド**：
```r
wilcox.test(x, y, paired = TRUE)
```
:::
::: {.column width="50%"}
### ② Wilcoxonの順位和検定（対応なし）
- **別名**：**Mann-WhitneyのU検定**（数理的に完全同値！）
- **対応するパラメトリック検定**：独立2群のt検定（第8回）
- **仕組み**：2群のデータをすべて混ぜて小さい順に $1 \sim N$ 位をつけ（同順位＝タイは平均順位）、各群の順位和 $R_1, R_2$ から統計量 $U$（Rでは $W$）を計算する。
- **Rコマンド**：
```r
wilcox.test(Y ~ X, paired = FALSE)
```
:::
:::

# 【理論】順位和と Mann-Whitney の $U$ 統計量の計算イメージ

### `exercise1.tsv`（A剤 $n_1=5$ vs B剤 $n_2=5$ の血圧グレード）を手計算で覗いてみよう！

::: columns
::: {.column width="50%"}
### 全10個を小さい順に並べて順位をつける
- **データ**：
  - B剤：`10, 10, 10, 11, 11`（中央値 10）
  - A剤：`11, 12, 12, 13, 14`（中央値 12）
- **同順位（タイ）は平均順位をとる**：
  - `10` が3個（1, 2, 3位） $\rightarrow$ 全員 **2位**
  - `11` が3個（4, 5, 6位） $\rightarrow$ 全員 **5位**
  - `12` が2個（7, 8位） $\rightarrow$ 全員 **7.5位**
  - `13` $\rightarrow$ **9位**、`14` $\rightarrow$ **10位**
:::
::: {.column width="50%"}
### 群ごとの順位和 $R$ と統計量 $U$（Rの出力 $W$）
- **A剤の順位和**：$R_1 = 5 + 7.5 + 7.5 + 9 + 10 = \mathbf{39}$
- **B剤の順位和**：$R_2 = 2 + 2 + 2 + 5 + 5 = \mathbf{16}$
- **U統計量**：
  $$U_1 = n_1 n_2 + \frac{n_1(n_1+1)}{2} - R_1 = 25 + 15 - 39 = \mathbf{1}$$
  $$U_2 = n_1 n_2 - U_1 = 25 - 1 = \mathbf{24} \quad (\text{Rの出力 } W = 24)$$
- $n_1=5, n_2=5$ のとき有意水準5%の棄却限界値は $2$。$U_1 = 1 \le 2$（Rでは $p = \mathbf{0.01812}$）なので**有意差あり！**
:::
:::

# 【理論】3群以上のノンパラメトリック検定：Kruskal-Wallis と Friedman

### 「対応なし」は Kruskal-Wallis、「対応あり（反復測定）」は Friedman！

::: columns
::: {.column width="50%"}
### ① Kruskal-Wallis検定（対応なし3群以上）
- **対応するパラメトリック**：1元配置分散分析（第9回）
- **仕組み**：全 $N$ 個のデータをまとめて $1 \sim N$ 位に順位付けし、各群の順位和 $R_i$ のばらつきから統計量 $H$ を計算する：
  $$H = \frac{12}{N(N+1)} \sum_{i=1}^{k} \frac{R_i^2}{n_i} - 3(N+1)$$
  （同順位がある場合はRが自動でタイ補正を行う）
- $H$ は近似的に自由度 $k - 1$ の $\chi^2$ 分布に従う。
- **Rコマンド**：`kruskal.test(Y ~ X)`
:::
::: {.column width="50%"}
### ② Friedman検定（対応あり3群以上）
- **対応するパラメトリック**：反復測定1元配置分散分析（第10回）
- **仕組み**：**被験者（ブロック）ごと**に各条件を $1 \sim k$ 位に順位付けし、条件ごとの順位和 $R_j$ の偏りから統計量 $\chi_r^2$ を計算する：
  $$\chi_r^2 = \frac{12}{nk(k+1)} \sum_{j=1}^{k} R_j^2 - 3n(k+1)$$
- 近似的に自由度 $k - 1$ の $\chi^2$ 分布に従う。
- **Rコマンド**：`friedman.test(as.matrix(df))`
:::
:::

# 【理論】ノンパラメトリック多重比較と FWER 制御

### 3群以上で全体検定が有意になったら、どのペアに差があるか調べる！

::: columns
::: {.column width="50%"}
### 総当たり Wilcoxon 検定 ＋ Holm 補正
- 第9回で学んだ通り、総当たり比較では **FWER（Family-Wise Error Rate：家族単位の過誤率＝全比較の中で1回でも偽陽性が出る確率）** を5%以下に抑える必要がある。
- Rの標準機能では、**総当たりWilcoxon検定にHolm補正**をかける `pairwise.wilcox.test()` がシンプルで実用的：
  - **対応なし（Kruskal-Wallisの後）**：
    `pairwise.wilcox.test(Y, X, p.adj = "holm")`
  - **対応あり（Friedmanの後）**：
    `pairwise.wilcox.test(Y, Time, paired = TRUE, p.adj = "holm")`
:::
::: {.column width="50%"}
### 発展：Steel-Dwass法・Dunn法との位置づけ
- 論文では、Tukey-Kramer法のノンパラメトリック版にあたる **Steel-Dwass法**（全ペア総当たり）や **Dunn検定**、対照群との1対多比較の **Steel法**（Dunnett法のノンパラ版）もよく使われる。
- 本演習では追加パッケージなしで確実に実行でき、FWERを厳密に5%以下に守れる **`pairwise.wilcox.test(..., p.adj = "holm")`** を標準手順として習得しよう！
:::
:::

# 【実践 Step 0】RStudioの準備（ZIP一括DL・`.Rproj`起動・TSV読み込み）

### まず `lecture11_data.zip` を展開して `lecture11.Rproj` を開こう！

::: columns
::: {.column width="50%"}
### Step 0-1：ZIP一括DL・展開とRStudio起動
1. 第11回Webページのダウンロード欄から **`lecture11_data.zip`**（1ファイルのみ）をダウンロードして**展開（解凍）**する：
   - 同梱内容（全7点）：練習用3点（`exercise1.tsv`, `exercise2.tsv`, `exercise3.tsv`）、課題用2点（**`kadai1.tsv`, `kadai2.tsv`**）、`ひな型.Rmd`、**`lecture11.Rproj`**
2. 展開したフォルダ内の **`lecture11.Rproj`** をダブルクリックしてRStudioを開く（作業ディレクトリが自動設定されます！）。
   - ※ 手動設定する場合は `Session` $\rightarrow$ `Set Working Directory` $\rightarrow$ `Choose Directory...` で展開先フォルダを選択。
   - 💡 WindowsでZIPを展開せず中を開くと `cannot open file` エラーになります。必ず右クリック→「すべて展開」してから開きましょう！
:::
::: {.column width="50%"}
### Step 0-2：TSVファイルの読み込みと注意点
- 本日のデータはすべて **`.tsv`（TSV: Tab-Separated Values、タブ区切りテキスト）**！ `read.csv()`（CSV: Comma-Separated Values、カンマ区切り用）ではなく **`read.delim()`** を使う：
```r
kadai1 <- read.delim("kadai1.tsv", stringsAsFactors = TRUE)
kadai2 <- read.delim("kadai2.tsv", stringsAsFactors = TRUE)
```
- `wilcox.test()` 実行時に出る **`cannot compute exact p-value with ties`** は、同順位（タイ）があるため正規近似で $p$ 値を計算したことを知らせる通常の警告（Warning）なので、そのまま進めてOK！
:::
:::

# 【授業内練習 1】対応なし2群の順序尺度（`exercise1.tsv`：提出不要）

### 薬剤A・B投与後の収縮期血圧グレード（各 $n=5$）を Wilcoxon 順位和検定で比較

::: columns
::: {.column width="50%"}
### Rコード：Wilcoxon順位和検定 vs 強引なt検定
```r
exercise1 <- read.delim("exercise1.tsv",
                        stringsAsFactors = TRUE)
exercise1
summary(exercise1)

# 適切な検定：Wilcoxonの順位和検定（対応なし）
wilcox.test(exercise1$Grade ~ exercise1$Yaku)

# NG例：順序尺度に強引にt検定を実行すると…
t.test(exercise1$Grade ~ exercise1$Yaku)
```
:::
::: {.column width="50%"}
### 実行結果と重要な教訓
- **Wilcoxon順位和検定**：**$W = 24$, $p = 0.01812 < 0.05$** $\rightarrow$ A剤（中央値 12）とB剤（中央値 10）の間には**有意差あり**！
- **強引なWelchのt検定**：$t = 3.5355, p = 0.01317$ と計算自体はエラーなく通ってしまう！
- ⚠️ **教訓**：Rはデータの尺度が順序尺度かどうかを自動判定してくれない。**「コマンドがエラーなく動く＝統計的に正しい」ではない**ため、分析者が尺度と前提を確認する責任がある！
:::
:::

# 【授業内練習 2】対応あり3群の順序尺度（`exercise2.tsv`：提出不要／発展課題5連動）

### 同一被験者5名の薬剤投与前・1週後・2週後の血圧グレードを Friedman 検定で解析

::: columns
::: {.column width="50%"}
### Rコード：Friedman検定と `stack()` 変換後の多重比較
```r
exercise2 <- read.delim("exercise2.tsv",
                        stringsAsFactors = TRUE)
exercise2 # ワイド形式（5行×3列）

# Friedman検定（as.matrix()で行列に変換！）
friedman.test(as.matrix(exercise2))

# 多重比較のためスタック形式へ変換
StackedData <- stack(exercise2[, c("before","after01","after02")])
names(StackedData) <- c("Grade", "Time")

# 対応あり総当たりWilcoxon符号順位検定（Holm補正）
pairwise.wilcox.test(StackedData$Grade, StackedData$Time,
                     paired = TRUE, p.adj = "holm")
```
:::
::: {.column width="50%"}
### 実行結果と注目ポイント【Wow②】
- **Friedman検定**：**$\chi^2 = 10, df = 2, p = 0.006738 < 0.01$**（1%水準で明確に有意！）
- **Holm補正多重比較（`paired = TRUE`）**：
  - `before vs after01`: **$p = 0.11$**
  - `after01 vs after02`: **$p = 0.11$**
  - `before vs after02`: **$p = 0.11$**（全ペア非有意！）
- **参考（補正なしの個別 `wilcox.test(..., paired=TRUE)`）**：
  - 3ペアとも $p = 0.0369 \sim 0.0477$（だが多重比較の補正なしではNG！）
- $\rightarrow$ $n=5$ の小標本＋タイ補正＋Holm補正で起きる現実の挙動を発展課題5で深く考察しよう！
:::
:::

# 【授業内練習 3】対応なし3群の順序尺度（`exercise3.tsv`：提出不要）

### 薬剤A・B・C投与後の血圧グレード（各 $n=5$）を Kruskal-Wallis 検定＋Holm多重比較で解析

::: columns
::: {.column width="50%"}
### Rコード：Kruskal-Wallis検定と総当たりWilcoxon
```r
exercise3 <- read.delim("exercise3.tsv",
                        stringsAsFactors = TRUE)
summary(exercise3)

# Kruskal-Wallis検定（1-way ANOVAのノンパラ版）
kruskal.test(exercise3$Grade ~ exercise3$Yaku)

# 総当たりWilcoxon順位和検定（対応なし・Holm補正）
pairwise.wilcox.test(exercise3$Grade, exercise3$Yaku,
                     p.adj = "holm")
```
:::
::: {.column width="50%"}
### 実行結果と解釈
- **各群の中央値**：`A = 13.0`, `B = 10.0`, `C = 9.0`
- **Kruskal-Wallis検定**：**$\chi^2 = 8.8914, df = 2, p = 0.01173 < 0.05$** $\rightarrow$ 3薬剤の間に有意差あり！
- **総当たりWilcoxon（Holm補正）**：
  - `A vs B`: **$p = 0.047$ (\*)**
  - `A vs C`: **$p = 0.047$ (\*)**
  - `B vs C`: $p = 0.829$ (ns)
- **結論**：薬剤BとCの間には差がないが、**薬剤AはB・Cの両方より血圧グレードが有意に高い**！
:::
:::

# 【実践】本日の提出課題の全体像（全5問・Web課題と完全連動）

### ここからは提出課題！ `kadai1.tsv`, `kadai2.tsv`, `exercise2.tsv` を解析しよう

- **課題1（20点）**：`kadai1.tsv`（年齢別5群の血中ホルモン濃度 `SH`, $N=32$）のBartlett等分散性検定とKruskal-Wallis検定
- **課題2（20点）**：`kadai1.tsv` の総当たりWilcoxon（Holm補正）とWelchのANOVA（`oneway.test`）の結論比較
- **課題3（20点）**：`kadai2.tsv`（肥満度4群と寿命 `Life`, $N=22$）のKruskal-Wallis検定と総当たりWilcoxon（Holm補正）
- **発展課題4【Wow①】（20点）**：`kadai2.tsv` の前提確認と 1-way ANOVA＋Tukey-Kramer法・CLD（ノンパラとの検出力対決！）
- **発展課題5【Wow②】（20点）**：`exercise2.tsv` のFriedman検定＆Holm補正多重比較の考察＋全5回シリーズ検定選び総まとめ

# 【提出課題 1 & 2】年齢別5群の血中ホルモン濃度（`kadai1.tsv`）

### 等分散性を満たさない5群データで Kruskal-Wallis・Holm多重比較・Welch ANOVA を検証

::: columns
::: {.column width="50%"}
### Rコード（課題1・課題2）
```r
kadai1 <- read.delim("kadai1.tsv", stringsAsFactors = TRUE)
summary(kadai1)

# 分散の確認とBartlett等分散性検定
tapply(kadai1$SH, kadai1$Age, var)
bartlett.test(SH ~ Age, data = kadai1)

# 課題1：Kruskal-Wallis検定
kruskal.test(kadai1$SH ~ kadai1$Age)

# 課題2：総当たりWilcoxon(Holm) ＆ WelchのANOVA
pairwise.wilcox.test(kadai1$SH, kadai1$Age, p.adj = "holm")
oneway.test(SH ~ Age, data = kadai1)
```
:::
::: {.column width="50%"}
### 実行結果のポイント
- **分散の大きな偏り**：`20-29`（`21.0` の高値を含み分散 `26.33`）vs `60-`（分散 `1.19`）
- **Bartlett検定**：**$K^2 = 14.439, df = 4, p = 0.0060 < 0.01$** $\rightarrow$ 等分散性が明確に棄却！
- **Kruskal-Wallis検定**：**$\chi^2 = 5.5936, df = 4, p = 0.2316$**（非有意）
- **総当たりWilcoxon（Holm）**：最小 $p = \mathbf{0.67}$（有意ペア **0通り**）
- **WelchのANOVA**：**$F = 1.8743, p = 0.1775$**（こちらも非有意で一致！）
:::
:::

# 【提出課題 3】肥満度4群と寿命の関係（`kadai2.tsv`：ノンパラメトリック解析）

### 肥満度カテゴリー（A: やせ / B: 標準 / C: 過体重 / D: 肥満）で寿命に差があるか？

::: columns
::: {.column width="50%"}
### Rコード（課題3）
```r
kadai2 <- read.delim("kadai2.tsv", stringsAsFactors = TRUE)
summary(kadai2)
tapply(kadai2$Life, kadai2$FatIndex, median)

# Kruskal-Wallis検定
kruskal.test(kadai2$Life ~ kadai2$FatIndex)

# 総当たりWilcoxon順位和検定（Holm補正）
pairwise.wilcox.test(kadai2$Life, kadai2$FatIndex,
                     p.adj = "holm")
```
:::
::: {.column width="50%"}
### 各群の中央値とノンパラ検定の結果
- **カテゴリー定義と寿命中央値**（計 $N=22$）：
  - `A`（`Fat <= -10` やせ, $n=5$）：中央値 **74.0歳**
  - `B`（`-10 < Fat < 10` 標準, $n=8$）：中央値 **79.0歳**
  - `C`（`10 < Fat < 30` 過体重, $n=5$）：中央値 **62.0歳**
  - `D`（`30 <= Fat` 肥満, $n=4$）：中央値 **57.0歳**
- **Kruskal-Wallis検定**：**$\chi^2 = 11.722, df = 3, p = 0.008397$ (\*\*)**
- **Wilcoxon Holm補正**：**`B vs D` のみ $p = 0.024$ (\*)** で有意（`B vs C` は $p = 0.148$ で非有意）！
:::
:::

# 【発展課題 4・Wow①】ノンパラ vs パラメトリックの検出力対決（`kadai2.tsv`）

### 同じ `kadai2.tsv` に 1-way ANOVA ＋ Tukey-Kramer法を適用すると何が起きるか？

::: columns
::: {.column width="50%"}
### Rコード（発展課題4）
```r
# 前提確認（正規性＆等分散性）
tapply(kadai2$Life, kadai2$FatIndex, shapiro.test)
bartlett.test(Life ~ FatIndex, data = kadai2)

# 1-way ANOVA ＋ Tukey-Kramer多重比較 & CLD
library(multcomp)
res_k2 <- aov(Life ~ FatIndex, data = kadai2)
summary(res_k2)
tukey_k2 <- glht(res_k2, linfct = mcp(FatIndex = "Tukey"))
summary(tukey_k2)
cld(tukey_k2)
par(mar = c(5.1, 4.1, 6, 2.1)); plot(cld(tukey_k2))
pairwise.t.test(kadai2$Life, kadai2$FatIndex,
                p.adjust.method = "holm")
```
:::
::: {.column width="50%"}
### ノンパラ vs パラメトリックの比較結果【Wow①】
- **前提条件**：Shapiro-Wilk 全群 $p \ge 0.361$、Bartlett $K^2 = 3.630, p = \mathbf{0.3043}$ $\rightarrow$ パラメトリック条件クリア！
- **1-way ANOVA**：**$F = 6.785, df=(3, 18), p = 0.00296$ (\*\*)**
- **Tukey-Kramer多重比較**：
  - `D - B`：**$p = 0.00291$ (\*\*)**
  - `C - B`：**$p = 0.03112$ (\*) $\leftarrow$ 有意に逆転！**
  - **CLD**：`A = "ab", B = "a", C = "b", D = "b"`
- **総当たりt検定（Holm）**でも `B-C` ($p=0.0339$), `B-D` ($p=0.0034$) の2ペアが有意！
- $\rightarrow$ **順位変換で情報量を削るノンパラと、数値情報をフル活用するパラメトリックの検出力差を実感！**
:::
:::

# 【実践】本日の課題1〜3・発展4〜5の正解リファレンス一覧

### 自分でRStudioを実行したあと、以下の数値と一致しているか答え合わせしよう！

| 課題 | 解析対象・手法 | 主要な統計量 | $p$値 | 統計的結論 |
|:---|:---|:---|:---|:---|
| **課題1** | `kadai1.tsv` (5群, $N=32$)<br>Bartlett & Kruskal-Wallis | Bartlett $K^2 = 14.439$<br>Kruskal $\chi^2 = 5.5936, df = 4$ | Bartlett: `0.0060`<br>**Kruskal: `0.2316`** | 不等分散だが年齢層間に有意差なし |
| **課題2** | `kadai1.tsv`<br>Wilcoxon(Holm) & Welch ANOVA | 有意ペア: **0通り**<br>Welch $F = 1.8743$ | Holm最小: `0.67`<br>Welch: `0.1775` | どちらの手法でも「有意差なし」で一致 |
| **課題3** | `kadai2.tsv` (4群, $N=22$)<br>Kruskal-Wallis & Wilcoxon(Holm) | Kruskal **$\chi^2 = 11.722, df = 3$** | Kruskal: **`0.008397`**<br>`B-D`: **`0.024`**, `B-C`: `0.148` | 1%水準有意。多重比較は `B vs D` のみ有意 |
| **発展4** | `kadai2.tsv`【Wow①】<br>ANOVA + Tukey CLD | Bartlett $p=0.3043$<br>**ANOVA $F = 6.785$** | ANOVA: **`0.00296`**<br>Tukey `C-B`: **`0.03112`** | パラメトリックでは `B vs C` も有意！<br>CLD: `A="ab", B="a", C="b", D="b"` |
| **発展5** | `exercise2.tsv`【Wow②】<br>Friedman & 対応ありHolm | **Friedman $\chi^2 = 10, df = 2$** | Friedman: **`0.006738`**<br>Holm全ペア: **`0.11`** | 全体は1%水準有意だが小標本多重比較は非有意 |

# 【総まとめ】全5回シリーズ「統計学的仮説検定」完全選択マップ

### 生物実験のデータに出会ったら、この1枚を見て最適なR関数を選ぼう！

| 比較の構造 | パラメトリック検定（正規分布を仮定） | ノンパラメトリック検定（分布を仮定しない） |
|:---|:---|:---|
| **対応あり 2群**（第7回） | 対応のあるt検定 `t.test(x, y, paired=TRUE)` | **Wilcoxon符号順位検定** `wilcox.test(x, y, paired=TRUE)` |
| **対応なし 2群**（第8回） | Student / Welch t検定 `t.test(Y ~ X)` | **Wilcoxon順位和検定（U検定）** `wilcox.test(Y ~ X)` |
| **対応なし 3群以上**（第9回） | 1-way ANOVA `aov(Y ~ X)` / Welch `oneway.test()`<br>＋ Tukey / Holm / Dunnett | **Kruskal-Wallis検定** `kruskal.test(Y ~ X)`<br>＋ `pairwise.wilcox.test(..., p.adj="holm")` |
| **対応あり 3群以上**（第10回） | 反復測定ANOVA `aov(Y ~ Time + ID)` ＋ Tukey | **Friedman検定** `friedman.test(as.matrix(df))`<br>＋ `pairwise.wilcox.test(..., paired=TRUE, p.adj="holm")` |
| **2要因（交互作用あり）**（第10回） | 2-way ANOVA `aov(Y ~ A * B)`<br>＋ 交互作用有意なら `paste()` で全群展開Tukey | 対数・Box-Cox変換後のANOVA等 |

# 【実践】提出課題ワークブック（`kadai11_interactive.html`）の提出手順

### スライドとWebで完全統一！ 以下の手順でHTMLレポートを書き出して提出しよう

- **Step 1：Web課題ワークブック（`kadai11_interactive.html`）を開く**
  - 第11回ポータルページ（`nonparametric_test/index.html`）の「📝 インタラクティブWeb課題を開く」をクリック。
- **Step 2：学籍番号・氏名と課題1〜3・発展課題4＆5を入力して検証**
  - 各カードの「🔍 検証する」ボタンを押すと、その場で自動採点（各20点×5問＝100点満点）されます。
  - 各課題の考察および最後の「総合考察」を自分の言葉で記入します。
- **Step 3：「📥 提出用レポートHTMLを書き出す」をクリックして提出！**
  - 画面下部のボタンを押すと、`学籍番号_氏名_第11回課題レポート.html` がダウンロードされます。**このHTMLファイルを提出してください。**

# トラブルシューティング（第11回でよくあるエラーと解決策）

### エラーや警告が出ても慌てずここをチェック！

::: columns
::: {.column width="50%"}
### ⚠️ `cannot compute exact p-value with ties` 警告
- **原因**: データ中に同じ値（同順位：タイ）があるため、連続性補正付き正規近似で $p$ 値を計算した旨の通常Warning。
- **対策**: エラーではないため、出力された $p$ 値をそのまま利用してOK。

### ⚠️ `friedman.test(exercise2)` でエラー
- **原因**: `friedman.test()` はデータフレームではなく行列（`matrix`）を要求する。
- **対策**: `friedman.test(as.matrix(exercise2))` と `as.matrix()` で変換する。
:::
::: {.column width="50%"}
### ⚠️ `cannot open file 'kadai1.tsv'` エラー
- **原因**: `lecture11_data.zip` を展開せず中を開いているか、作業ディレクトリがずれている。
- **対策**: ZIPを必ず展開してから `lecture11.Rproj` をダブルクリックしてRStudioを開く。

### ⚠️ `pairwise.wilcox.test` で `paired = TRUE` を忘れる
- **原因**: デフォルトは `paired = FALSE`（対応なし）。
- **対策**: `exercise2.tsv` のような同一個体データでは必ず `paired = TRUE` を明示する！
:::
:::

# 全5回シリーズのまとめ：卒業研究・論文執筆に向けて

### 統計検定は「$p < 0.05$ を出すための呪文」ではなく、「データから真実を読み解く科学の言語」

- **1. 必ず最初にグラフ（箱ひげ図＋ドットプロット／交互作用プロット）で生データを見る！**
- **2. 実験デザイン（対応の有無・群の数・要因の数）と前提条件（正規性・等分散性）を確認してから検定を選ぶ！**
- **3. $p$ 値だけでなく「平均値・中央値の差の大きさ（生物学的意義）」と「標本サイズ $n$」をセットで考察する！**
- **4. 全5回のポータルページ・Rコードチートシート・ひな型Rmdは、今後の学生実験や卒業研究でもそのまま使えるリファレンスとして活用してください！**
