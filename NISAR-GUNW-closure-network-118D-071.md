# NISAR GUNW loop-closure network — DES track 118, frame 71 (Boso, Japan)

Companion page for an Earthdata Forum post: a five-acquisition loop-closure QC experiment on provisional NISAR L2 GUNW products. All products are PROVISIONAL (processing version P05023) — calibrated and partially validated, pending broader validation; see the official [known-issues page](https://nisar-docs.asf.alaska.edu/provisional-known-issues/).

## Summary

- Five acquisitions over the Boso Peninsula, Japan (descending track 118, frame 71; 2026-05-29, 06-10, 06-22, 07-04, 07-16; cycles 021–025). All C(5,2) = 10 interferometric pairs were processed with ISCE3 v0.25.16 (matching the PGE `softwareVersion`), using the processing settings recovered from the production runconfigs embedded in the distributed products, with pair-specific inputs, identifiers, and TEC files substituted.
- The four self-run nearest-neighbour pairs reproduce the distributed GUNWs to numerical noise: p95 of the median-removed phase difference ≤ 2.4e-5 rad over the overlapping grid, with identical connected-component partitions.
- Integer-cycle closure residuals were evaluated on all C(5,3) = 10 triangles over trusted pixels (finite, non-zero phase, cc > 0 in all three legs). A voting solver attributes a non-zero closure to a specific pair where at least two of that pair's observable triangles agree, sign included, and the attributed errors reproduce every observed triangle; 0.355 % of pixels with sufficient triangle coverage remain ambiguous.
- **Key result**: the distributed granule of the 12-day pair 2026-06-10 → 06-22 carries a −1-cycle (−2π, ~11.9 cm LOS at L-band) offset over a coastal strip on the east coast of the Izu Peninsula (near Ito): 7,842 trusted pixels at 80 m posting, bounding box ~6.9 × 11.2 km. The same strip carries a +1-cycle offset in the 48-day skip pair 2026-05-29 → 07-16. The strip and the main landmass share the same connected-component label (`connectedComponents` = 1).
- Across the trusted domain, 99.1–99.9 % of the pixels in each of the ten triangles had zero-cycle closure.

## Figures

### Triangle closure map (2026-05-29 / 06-10 / 06-22)

Integer-cycle closure of one triangle containing the flagged pair. The −1-cycle region on the Izu east coast is visible against a zero-cycle background.

![Triangle closure map](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/closure_20260529_20260610_20260622.png)

### Pair attribution — 2026-06-10 → 06-22 (distributed granule)

Pixels attributed −1 cycle by the voting solver, concentrated in the water-separated coastal strip.

![Pair attribution 06-10 to 06-22](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/pair_cycles_20260610_20260622.png)

### Pair attribution — 2026-05-29 → 07-16 (48-day skip pair)

The same strip attributed +1 cycle, plus two small patches in the northeast of the frame.

![Pair attribution 05-29 to 07-16](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/pair_cycles_20260529_20260716.png)

## Input scenes (all P05023)

RSLC inputs, one per acquisition:

- `NISAR_L1_PR_RSLC_021_118_D_071_4005_DHDH_A_20260529T092830_20260529T092849_P05023_N_P_J_001`
- `NISAR_L1_PR_RSLC_022_118_D_071_4005_DHDH_A_20260610T092829_20260610T092848_P05023_N_P_J_001`
- `NISAR_L1_PR_RSLC_023_118_D_071_4005_DHDH_A_20260622T092828_20260622T092847_P05023_N_P_J_001`
- `NISAR_L1_PR_RSLC_024_118_D_071_4005_DHDH_A_20260704T092828_20260704T092847_P05023_N_P_J_001`
- `NISAR_L1_PR_RSLC_025_118_D_071_4005_DHDH_A_20260716T092827_20260716T092846_P05023_N_P_J_001`

Distributed GUNW granules used as the production reference:

- `NISAR_L2_PR_GUNW_021_118_D_071_022_4000_SH_20260529T092830_20260529T092849_20260610T092829_20260610T092848_P05023_N_P_J_001`
- `NISAR_L2_PR_GUNW_022_118_D_071_023_4000_SH_20260610T092829_20260610T092848_20260622T092828_20260622T092847_P05023_N_P_J_001` (flagged)
- `NISAR_L2_PR_GUNW_023_118_D_071_024_4000_SH_20260622T092828_20260622T092847_20260704T092828_20260704T092847_P05023_N_P_J_001`
- `NISAR_L2_PR_GUNW_024_118_D_071_025_4000_SH_20260704T092828_20260704T092847_20260716T092827_20260716T092846_P05023_N_P_J_001`

## Reproduction outline

1. Fetch the five RSLC granules from ASF, plus ancillaries: NISAR DEM v1.2, water mask v0.5 (ASF CMR), and one IMAGEN TEC file (JPL global ionospheric TEC maps) per reference date; troposphere disabled.
2. Extract the embedded production runconfig from a distributed GUNW and generate one runconfig per pair, substituting only the pair-specific inputs, identifiers, and TEC files.
3. Run the ISCE3 v0.25.16 InSAR workflow for all 10 pairs (~1.25 h/pair on a 16-thread CPU node).
4. Validate the four nearest-neighbour pairs against the distributed GUNWs (median-removed phase difference, coherence difference, connected-component agreement on the overlapping grid).
5. Evaluate integer-cycle closure on all 10 triangles over trusted pixels and run the voting attribution. Caveat: per-acquisition constant shifts and spatially constant per-pair offsets span the null space of the closure system and are not observable.

Analysis scripts are part of a currently private research repository; contact the author (or comment in the forum thread) if you would like the pixel masks, per-triangle closure maps, or the self-processed skip-pair interferograms (these can be published, e.g., via Zenodo, on request).

## Follow-up: connected components and the unwrap log (2026-08-26)

Added in response to the discussion in the forum thread.

In the flagged 2026-06-10 → 06-22 product, every valid pixel of the analysis window carries a **single connected-component label** (`connectedComponents` = 1), identically in the ASF granule and in the production-equivalent self-run. The inconsistency is therefore internal to one labeled component, not an offset between labeled disconnected islands.

There is also a **map-space validity mismatch** inside that single component: of its 1,572,616 pixels (ASF granule), **341,816 are labeled-but-invalid** — invalid by the GUNW mask/phase/coherence criteria (subswath digit 0 in the `mask` layer for at least one RSLC, `coherenceMagnitude` NaN, `unwrappedPhase` exactly 0.0), yet carrying the positive CC label. (In the GUNW `mask` encoding, bits 0–7 pack a water flag and the reference/secondary subswath numbers as decimal digits; a subswath digit of 0 marks an invalid sample in that RSLC. The self-run splits the same total within 15 px.) In map space the CC = 1 set is contiguous — 1,572,609 of 1,572,616 pixels form one 8-connected blob — with the labeled-but-invalid band joining the flagged coastal strip, the northern tip of Izu Oshima (real but low-coherence samples, median ~0.12), and the mainland into one labeled region.

A caution on causality: in ISCE3 v0.25.16 unwrapping and the bridge decision run on the radar-geometry RUNW *before* geocoding, and `connectedComponents` is transferred to the map grid separately with nearest-neighbour interpolation (`insar.py`, `geocode_insar.py`). The band above is therefore a GUNW map-space observation and is **not** claimed as the cause of the one-cluster decision; what it does show is that a single GUNW connected-component label is not, by itself, evidence of connectivity through valid GUNW samples.

In the figure below: dark = outside the component, teal = CC 1 with valid samples, sand = CC 1 on labeled-but-invalid pixels, red outline = the closure-flagged −1-cycle region. The sand band is not valid data.

![ASF vs self-run connectedComponents split by sample validity, flagged region outlined](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/cc_20260610_20260622.png)

The self-run unwrap log is consistent with that partition; bridging was enabled in the runconfig (`bridge_algorithm_enabled: true`, `bridge_radius: 500`) but reports not being applied:

```
journal (isce3.unwrap.bridge_phase.bridge_unwrapped_phase):
 -- Bridge algorithm : 1 clusters
journal (isce3.unwrap.bridge_phase.bridge_unwrapped_phase):
 -- Bridge algorithm is not applied since all components are connected.
```

### Data files

- [attributed_cycles_20260610_20260622.tif](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/attributed_cycles_20260610_20260622.tif) — attributed integer cycles for the distributed 12-day pair (GeoTIFF, float32, EPSG:32654, 80 m; 0 = clean, −1 = attributed cycle error, NaN = undecided)
- [attributed_cycles_20260529_20260716.tif](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/attributed_cycles_20260529_20260716.tif) — same for the 48-day skip pair (+1 cycle regions)
- [attribution_118D_071.npz](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/attribution_118D_071.npz) — full per-pixel attribution for all 10 pairs: `errors` (pair × y × x), `resolved`/`ambiguous`/`undetermined` masks, `pair_labels`, grid definition (`x`, `y`, `dx`, `dy`, `epsg`), and provenance (input granules, script git SHA, creation time)

The attribution is a closure-consistent sparse hypothesis, not ground truth: per-acquisition constant cycle shifts and spatially constant per-pair offsets span the null space of the closure system and are not observable here. Do not treat NaN (undecided) pixels as clean.

## Workaround validation (2026-08-28)

In the forum thread, the NISAR team confirmed that the unwrapper did not respect the subswath valid mask before estimating connected components, and suggested a user-side workaround: mask `connectedComponents` with the subswath valid mask, then relabel with standard image-processing tools. Validated here on the flagged granule:

```python
valid = (mask % 100) // 10 != 0   # reference-RSLC subswath digit
valid &= mask % 10 != 0           # secondary-RSLC subswath digit
relabeled, n = scipy.ndimage.label((cc == 1) & valid,
                                   structure=np.ones((3, 3)))
```

Result: 388 components (8-connectivity; 4-connectivity gives the same picture). The mainland becomes a 1,219,904 px component, and the coastal strip separates cleanly as its own 8,693 px component — with **98.1 %** (7,731/7,884) of the closure-flagged −1-cycle pixels inside it. The workaround and the closure network delimit the same unwrap-suspect unit.

![Relabeled connected components after masking with the subswath valid mask](https://raw.githubusercontent.com/wiki/s-sasaki-earthsea-wizard/isce3-benchmark/cc_workaround_20260610_20260622.png)

## Contact

Syota Sasaki (Earthsea Wizard) — forum thread: https://forum.earthdata.nasa.gov/viewtopic.php?t=8137
