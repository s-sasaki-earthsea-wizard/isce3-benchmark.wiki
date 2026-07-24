# isce3-benchmark wiki

isce3 GPU/CPU InSAR パイプラインのベンチマーク・プロファイリングで
得られた知見の解説記事置き場。リポジトリ本体の `reports/` が
「計測レポート (何を測ったか)」なのに対して、ここは
「**初等的な解説 (なぜそうなるのか、忘れた頃に読み返す用)**」を置く。

## 記事一覧

### 性能アンチパターン解説

- [発見E: OpenMPピクセル単位dynamicスケジューリングと不要なatomic](Finding-E-OpenMP-scheduling-anti-pattern)
  — RTC `_normalizeRtcArea` がワークフロー wall の ~11% を
  スケジューリングの手続きに費やしていた件。OpenMP の
  schedule/collapse/atomic の初等的な解説つき。
  (upstream 報告は isce3#338 決着待ち)

## 関連リンク

- [リポジトリ本体](https://github.com/s-sasaki-earthsea-wizard/isce3-benchmark)
  / [reports/](https://github.com/s-sasaki-earthsea-wizard/isce3-benchmark/tree/main/reports)
- upstream 活動: [isce3 PR #270](https://github.com/isce-framework/isce3/pull/270)
  (approved) / [isce3 #338](https://github.com/isce-framework/isce3/issues/338)
  (CUDA geocodeSlc RFC) / [GDAL #14968](https://github.com/OSGeo/gdal/issues/14968)
  (resolved, ships 3.13.0)
