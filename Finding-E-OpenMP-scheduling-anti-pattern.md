# OpenMPの落とし穴: ピクセル単位dynamicスケジューリングと不要なatomic (発見E解説)

> **このページについて**: isce3 の RTC (Radiometric Terrain
> Correction) で見つけた性能欠陥「発見E」の初等的な解説。数ヶ月後に
> 経緯を忘れた自分が、これを読めば技術的な中身と証拠の在り処を
> 思い出せることを目標にしている。upstream への報告は
> isce3#338 の決着待ち (2026-07-25 時点)。

## TL;DR (30秒版)

- isce3 の `_normalizeRtcArea` (RTC.cpp) は、**1ピクセルごとに**
  OpenMP の dynamic スケジューラに仕事を取りに行き、さらに
  **1ピクセルごとに不要な atomic 操作**をしていた。
- NISAR frequency-A スケール (2.9万×2.1万 px) では、この
  「仕事の受け取り手続き」だけで **12.4億回**発生し、RTC 時間の
  約20% (ワークフロー全体の約11%) を食っていた。
- 修正は実質8行: `schedule(dynamic) collapse(2)` を素の
  `omp parallel for` にして、atomic を三項演算子に置き換えるだけ。
- 効果: RTC-AP タイマー **-16.5%**、出力は**ビット同一**。
- 教訓は2つ: 「**ループ1回の仕事量よりスケジューリングの手続きが
  重くなっていないか**」「**その atomic は本当に競合を守っているか**」。

---

## 1. 何が起きていたか

対象コード (isce3 `develop` @ `bdf1f6fb9` 時点、要約):

```c++
// cxx/isce3/geometry/RTC.cpp — _normalizeRtcArea
_Pragma("omp parallel for schedule(dynamic) collapse(2)")
    for (int i = 0; i < length; ++i)
        for (int j = 0; j < width; ++j) {
            const float den = denominator(i, j);
            if (den == 0) {
                _Pragma("omp atomic write")
                    numerator(i, j) = NaN;
                continue;
            }
            _Pragma("omp atomic update")
                numerator(i, j) /= den;
        }
```

やっていること自体は単純で、「分子配列を分母配列で割る(分母が0なら
NaN)」という**メモリ帯域律速の軽い処理**。1ピクセルあたりの仕事は
load 2回・比較1回・除算1回・store 1回しかない。

問題は2つの OpenMP 指示句の使い方にある。

## 2. 前提知識: OpenMP のスケジューリングを1分で

`omp parallel for` はループの反復 (iteration) をスレッドに配る。
**配り方**が `schedule` 句:

| schedule | 配り方 | 向いている場面 |
|---|---|---|
| `static` (既定) | 開始前に等分して配り切る。実行中の調整なし | 1反復のコストが均一 |
| `dynamic, chunk` | スレッドが手が空くたびに chunk 個ずつ「取りに行く」 | 1反復のコストがバラバラ |
| `guided` | dynamic の亜種。最初大きく、だんだん小さく取る | 中間 |

大事なのは **dynamic の「取りに行く」は無料ではない**こと。仕事の
山は全スレッド共有のカウンタで管理されていて、取りに行くたびに
そのカウンタを atomic に進める (内部的には CAS: compare-and-swap)。
16スレッドが同じカウンタに殺到すれば、キャッシュライン争奪戦になる。

そして **`chunk` を省略した `schedule(dynamic)` の既定 chunk は 1**。
つまり「1反復ごとに毎回カウンタ争奪戦に参加する」という意味になる。

**喩え**: 給食の配膳で、`static` は「最初に班ごとにトレイの山を
分けておく」方式。`dynamic, 1` は「全員が1皿ずつ配膳口に並び直す」
方式。皿を運ぶ時間(実際の仕事)より列に並ぶ時間(スケジューリング)が
長くなったら本末転倒よね。それが今回起きていたこと。

## 3. 前提知識: `collapse(2)` は何をするか

```c++
#pragma omp parallel for collapse(2)
for (int i = 0; i < L; ++i)
    for (int j = 0; j < W; ++j) ...
```

`collapse(2)` は二重ループを **L×W 個の1次元反復空間に平坦化**して
から配る。それ以上のことはしない (タイリングもリダクションもない)。
平坦化は 1:1 対応で、「どの反復がどの (i,j) を担当するか」は
schedule 句に関係なく一意に決まる。

今回の文脈で重要な帰結: `collapse(2)` + `dynamic,1` は
「**L×W 回、つまりピクセル数ぶんだけ配膳口に並ぶ**」ことを意味する。
frequency-A は 29240×21232 ≈ 6.2億 px で、正規化は2回呼ばれるから
**約12.4億回のディスパッチ**になる。

## 4. 前提知識: `omp atomic` はいつ必要か

`omp atomic` は「複数スレッドが**同じメモリ位置**に書き込みうる」
ときに read-modify-write を不可分にする道具。x86 では `lock cmpxchg`
などの CAS ループに落ちる (実際、BEFORE ビルドの .o を objdump すると
このループに lock/cmpxchg が18箇所ある)。

ここで元のコードを見返すと、書き込み先は常に `numerator(i, j)` で、
**その (i,j) を担当する反復は世界にひとつしかない** (前節の 1:1
対応)。つまり**そもそも競合が存在しない**。atomic は何も守って
おらず、1ピクセルごとに CAS の税金だけ払っていた。

> ここは誤解されやすいので強調: atomic を外しても「運が良ければ
> 壊れない」のではなく、**構成上、外す前から競合ゼロ**。だから
> 修正前後で出力は決定的に一致する (後述の md5 検証はその確認)。

## 5. 修正

```c++
    // Each (i, j) is read and written by exactly one iteration, so no
    // atomics are required. Row-wise static scheduling avoids per-pixel
    // dynamic dispatch overhead.
    _Pragma("omp parallel for")
        for (int i = 0; i < length; ++i)
            for (int j = 0; j < width; ++j) {
                const float den = denominator(i, j);
                numerator(i, j) = den == 0
                        ? NaN
                        : numerator(i, j) / den;
            }
```

- `schedule(dynamic) collapse(2)` → 素の `omp parallel for`
  (= 行単位 static)。行数(数万)はスレッド数(16)より十分多く、
  1ピクセルのコストは均一なので、static で負荷不均衡の心配はない。
- atomic 2つ → 三項演算子1つ。
- 各スレッドが連続した行を舐めるのでメモリアクセスも素直になる。

## 6. 計測でどう確かめたか (A→B→A 設計)

「ビルドし直したら速くなった気がする」では証拠にならないので:

- **BEFORE** = 素の `develop` (`bdf1f6fb9`)、**AFTER** = +パッチ。
  同一ホスト・同一入力・同一ビルド設定で **A→B→A** の順に各3ラン
  (BEFORE 計6 / AFTER 計3)。最初と最後に同じ A を置くのは、キャンペーン
  中の環境ドリフト(熱・他プロセス等)を検出するため。実測ドリフトは
  median 比 1.9% で問題なし。
- 各フェーズで `perf record` (cpu-clock:u) を1本ずつ取り、
  「どの関数が消えたか」をシンボルレベルで確認。
- 全ランで出力 GTiff 4本の md5 を記録。

結果 (NISAR frequency-A 実グラニュール、16コア):

| 指標 | BEFORE (n=6) | AFTER (n=3) | Δ |
|---|---|---|---|
| RTC-AP median | 966.2 s | 806.5 s | **-16.5%** |
| GEO-AP median (RTC含む C++ 呼び出し) | 1506.1 s | 1338.8 s | **-11.1%** |
| ワークフロー wall median | 28:28 | 26:43 | -6.1% |

- 分布は**非重複** (AFTER 最遅 834.5 s < BEFORE 最速 902.2 s)。
- perf では `gomp_iter_dynamic_next` (10.91%) と `_normalizeRtcArea`
  の outlined 関数 (9.86%) が AFTER で**消滅**。他シンボルの share が
  上がるのは総時間が縮んだ再配分で、絶対量 (thread-seconds) は不変。
- GTiff 4本 × 全9ラン md5 完全一致 = ビット同一。
- 総 wall の改善が -6.1% に留まるのは、wall の ~11% がパッチと無関係な
  Python 側 I/O 待ちだから (分母の希釈)。

## 7. おまけの教訓: もっともらしい仮説は計測で潰れる (SIMD の件)

当初チーム内には「atomic は SIMD ベクトル化も阻害しているはずだから、
除去すれば二重に効く」という仮説があった。**これは反証された**:

- AFTER 相当のループを同一コンパイラ (GCC 13.3, -O2/-O3) で単体
  コンパイルしても**ベクトル化されない**。NaN ガード付きの条件分岐を
  GCC が if-conversion してくれないため (無条件の `num /= den` なら
  `divps` にベクトル化されることは確認済み)。
- よって -16.5% は**全量ディスパッチ+atomic 除去**の効果。

「メカニズムの説明が2通り思いつくときは、分離して検証するまで
どちらが効いたか主張しない」こと。ベクトル化したければ、無条件除算
+NaN マスクの後処理に書き直す別修正が要る (future work)。

## 8. 自分のコードで同じ穴を見つけるチェックリスト

1. `schedule(dynamic)` に **chunk 指定がない**ループはないか?
   → 1反復が数百ナノ秒級の軽さなら、まず static か大きめ chunk。
2. `collapse` と `dynamic` を併用したとき、**反復空間のサイズ**は
   いくつになっているか? (ピクセル数 = 億単位なら危険信号)
3. その `omp atomic` は**本当に複数スレッドが同一アドレスに書く**のか?
   反復→書き込み先が 1:1 なら不要。
   (ただし scatter-add — 複数反復が同じ集計先に加算する形 — の
   atomic は必要。isce3 だと `_addArea` 系がそれ。)
4. perf で `gomp_iter_dynamic_next` / `__kmp_*` (libgomp/libomp の
   ディスパッチ系シンボル) が上位に来ていないか? これが数%以上
   見えたらスケジューリングの税金を疑う。
5. 修正の効果検証は A→B→A + 出力ハッシュ比較まで込みで。
   「速くなった」と「壊れてない」はセットで示す。

## 9. 証拠と関連リンク

- 修正ブランチ:
  [perf/rtc-normalize-schedule](https://github.com/s-sasaki-earthsea-wizard/isce3/tree/perf/rtc-normalize-schedule)
  (fork) —
  [a3b7fccff](https://github.com/s-sasaki-earthsea-wizard/isce3/commit/a3b7fccff)
  (本体) +
  [e53666f94](https://github.com/s-sasaki-earthsea-wizard/isce3/commit/e53666f94)
  (SIMD 主張撤回のコメント修正)。upstream PR 時は squash して
  1 コミット化予定 (a3b7fccff のメッセージにも旧 SIMD 主張が残る
  ため)。
- A/B 証拠一式: `logs_nucbox-evo-t1/ab_rtc_normalize/`
  (SUMMARY.md / 全ランログ / perf / md5) — **計測ホストのローカルのみ**
  (logs は gitignore)。証拠昇格 PR で `artifacts/` に公開予定。
- issue ドラフト (英語) と経緯ノートは isce3 checkout 側の
  `.claude-notes/` (ローカル):
  `2026-07-25-finding-e-issue-draft-body.md`,
  `2026-07-24-gcov-pyspy-profile.md` — freqB プロファイルで
  ディスパッチが user CPU の ~39% を占めて見えたのが発見の端緒
  (小さい問題ほど手続きの比率が誇張される、も一つの教訓)。
- 計測インフラ: [issue #18](https://github.com/s-sasaki-earthsea-wizard/isce3-benchmark/issues/18)
  (Stage 2a GCOV profile) / [PR #23](https://github.com/s-sasaki-earthsea-wizard/isce3-benchmark/pull/23)
  (py-spy/perf ハーネス)
- 同型ループの注意: `_applyRtcMinValueDb` (RTC.cpp:255) は真の同型で
  同じ修正が効く。sigma-naught ellipsoid ループ (RTC.cpp:1032 付近) は
  **別物** — 1反復が重く可変 (orbit 補間 + Newton 反復) なので
  dynamic に妥当性があり、隣の atomic は必要な scatter-add。
  一括りに「全部 static にすればいい」ではない。
- upstream 状況: isce3#338 (CUDA geocodeSlc RFC) 決着後に
  per-finding issue として報告予定。
