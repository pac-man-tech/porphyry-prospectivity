# Methodology

# Methodology

This document records every non-trivial decision made while building the
Arizona porphyry copper prospectivity model, along with the reasoning behind
each choice and the alternatives rejected. It is written incrementally by
phase; unnumbered sections at the bottom track open questions.

---

## 1. Data sources

| Dataset | Source | Records (AZ subset) | CRS (raw) | Notes |
|---|---|---|---|---|
| Porphyry Cu deposits | USGS MRDS | 52 → 37 unique cells | EPSG:4326 | Filter: `commod{1,2,3}` contains "copper" AND `dep_type` contains "porphyry" AND `state == "Arizona"` |
| Stream sediment geochem | USGS NGD (`ngdbsed-fUS04`) | 15,052 samples | EPSG:4326 | Elements retained: Cu, Mo, As, Pb, Zn, Au. Ag and W dropped for sparse coverage. |
| Regional geology | USGS SGMC v1.1 | 4,102 polygons | Albers Equal Area (ESRI:102039) | Layer `SGMC_Geology` from `.gdb` |
| Structures | USGS SGMC v1.1 | (see notebook 01) | Albers | Layer `SGMC_Structure` |
| Magnetic anomaly | NOAA EMAG2 V3 (upward continued) | 171 × 174 px AZ subset | EPSG:4326 | Range −250 to +562 nT |
| State boundary | Census TIGER 2023 | 1 polygon | EPSG:4269 | Used only to clip grid and raster |

**Analysis CRS.** All spatial operations are performed in **EPSG:32612** (UTM Zone 12N, meters). Arizona spans UTM 12N and 13N; we accept <0.5% distortion in eastern Arizona rather than introducing a third CRS. Data sources are reprojected on load and *not* reprojected back — the `data/processed/` artifacts may be in any of the above CRSs as long as the analysis notebook reprojects on read.

**Grid.** 10 km × 10 km square cells in EPSG:32612, clipped to the Arizona state polygon. 3,064 cells. Cell size is justified by the exploration-target scale of regional porphyry systems (typically 5–20 km across including alteration halos), fixed here to avoid MAUP-driven result changes.

---

## 2. Preprocessing decisions

### 2.1 Geochemistry — censored values

The NGD encodes censored values as negative numbers in the `qvalue` column (e.g., `-5` means "below 5 ppm"). Raw `qvalue` was preserved with sign, and split into three derived columns per element:

- `{el}` — measured value (NaN if censored)
- `{el}_lod` — detection limit (NaN if not censored)
- `{el}_censored` — boolean
- `{el}_imputed` — the model-ready value: measured if present, else LOD/2

**Why LOD/2.** The standard naive imputation for censored geochemical data. Alternatives rejected: (a) dropping censored samples — impossible, 84.7% of Mo is censored; (b) maximum-likelihood estimation — requires per-element distributional assumptions that the LOD campaign structure violates; (c) treating as zero — known to bias distributions downward by ~50% relative to LOD/2 for lognormal data. LOD/2 is the pragmatic middle; we accept its downward bias for Cu and Pb (LODs are low relative to background, so only ~1–3% of samples are affected) and abandon continuous treatment for elements where LODs dominate.

### 2.2 Geochemistry — per-element treatment strategy

Detection limits were inspected per element across the censored subset:

| Element | Distinct LODs | LOD range | % censored (of detected) | Treatment |
|---|---|---|---|---|
| Cu | 2 | 2–5 ppm | 1.1% | **Continuous** — LODs low, background well above |
| Pb | 3 | 4–20 ppm | 3.3% | **Continuous** — same reason |
| Zn | 3 | 200–500 ppm | 64.5% | **Dropped** — LODs above AZ background (~76 ppm) |
| Mo | 8 | 1–10 ppm | 84.7% | **Binary threshold** (`Mo > 5` ppm) |
| As | 12 | 0.6–1000 ppm | 83.9% | **Binary threshold** (`As > 20` ppm) |
| Au | 28 | 0.001–50 ppb | 88.7% | **Binary threshold** (`Au > 10` ppb) |

**Why Zn was dropped.** The lowest Zn LOD (200 ppm) is above the typical Arizona stream-sediment Zn background (~76 ppm). A censored Zn value therefore contains *no information* — the sample could be anywhere from 1 to 199 ppm and we'd never know. The measurement is censored below a value higher than the signal. Nothing to recover; drop the element.

**Why Mo, As, Au became binary.** These elements are censored at 84–89%, and their LODs span an order of magnitude or more across campaigns (Au: 0.001 to 50 ppb). A "Mo = 5 ppm" measurement from 1978 and a "Mo = 5 ppm" from 2005 aren't comparable — the first might be just above LOD, the second might be 5× LOD. Converting to *"is this sample anomalously enriched above threshold T?"* removes the cross-campaign LOD contamination at the cost of losing ordinal information. For pathfinder elements in a *presence-of-anomaly* prospectivity problem, this is the right trade.

**Why Au was not filtered to low-LOD samples.** The tempting move — keep only the 7,649 samples from low-LOD campaigns was rejected because the map of low-LOD samples shows strong spatial clustering (they're from specific USGS project footprints, not random). Filtering would convert a random spatial bias (messy but honest) into a *spatially structured* bias (specific districts over-represented). Worse than doing nothing.

**Threshold classification rule.** For each element and threshold T:
- Measured and > T → `True`
- Measured and ≤ T → `False`
- Censored and LOD > T → `NA` (we cannot rule out that the true value exceeds T)
- Censored and LOD ≤ T → `False` (definitively below T)

The `NA` class is not a problem to fix; it is the *honest* answer. A sample reported as "<1000 ppm As" with a "20 ppm" anomaly threshold carries no information about whether the true value exceeds 20. Every downstream model must be able to handle NaN in these columns — and if it can't, that's a red flag about the model, not about the data.

### 2.3 Geochemistry — sample density and the streetlamp problem

After spatially joining samples to the 10 km grid:

- 1,545 of 3,064 cells (50.4%) contain ≥1 sample.
- 1,519 cells (49.6%) contain zero samples.
- Among cells with samples, the distribution is heavily right-skewed: median 4, mean 9.7, max 180.

**Deposit cells are 4–5× more densely sampled than non-deposit cells:**

| Metric | Deposit | Non-deposit | Ratio |
|---|---|---|---|
| Mean samples/cell | 20.9 | 4.7 | 4.4× |
| Median samples/cell | 5 | 1 | 5× |
| % cells with 0 samples | 19% | 50% | 0.38× |

This is the **streetlamp problem**: historical geochemical surveys followed known mining districts, not a random spatial sampling design. Two consequences follow:

1. **`n_samples` (per-cell sample count) is NOT a valid feature.** It encodes "was this area historically explored?" which is a proxy for "is a deposit here?" but is useless for prospectivity on unexplored ground. It stays out of the feature matrix.
2. **The presence/absence of geochem in a cell is contaminated by the same bias.** The 50% of cells that are unsampled include a mix of (a) truly barren ground and (b) prospective ground that was never surveyed. Downstream models must be tested for whether they are learning geochemical signatures or survey coverage. The mitigation strategy is documented in 4.

**Sample location duplicates.** 13,371 unique lat/lon pairs across 15,052 samples; 936 locations carry >1 sample, max 81 at a single coordinate. The "samples per cell" figure is therefore *sample-campaign pairs*, not unique locations. This is appropriate for characterizing survey coverage but must be disclosed when interpreting per-cell geochemical summaries.

**Two samples dropped at the NM border.** Lab IDs 7202 and 8007 (`lon ≈ -109.0473`) fell outside the Census-derived Arizona polygon by <5 m. Negligible; excluded from cell assignment.

### 2.4 Outliers

38 Cu measurements exceed 1,000 ppm. Nine sit within 10 km of a known deposit; thirteen more than 25 km away. Kept in the dataset. Outlier removal was rejected because (a) high-Cu samples near deposits are *signal*, not noise; (b) tree-based models are robust to outliers in the target-encoded regime; (c) any threshold-based removal would introduce a sensitivity knob that must then be reported.



### 2.5 Geochem aggregation to grid cells

For each 10 km cell, continuous elements (Cu, Pb) are aggregated to mean and max. Mean captures the area-wide enrichment halo, which is the primary predictive signal for porphyry systems. Max adds peak-anomaly information that mean hides; it is retained as a secondary feature and its independent contribution is tested in Phase 3. Median and standard deviation were considered but rejected: with a median of 4 samples per cell, both are dominated by sampling-count variance rather than geological signal. p90 was rejected because 90% of cells have fewer than 10 samples.

For binary-thresholded elements (Mo, As, Au), two features are retained per element: fraction of measurable samples above the anomaly threshold, and fraction of all samples censored above the threshold (unknown). This pair lets downstream models distinguish "anomalous with confidence" from "anomalous but mostly unknown" — a distinction that a naive single-fraction aggregation would erase.

Cells with zero geochem samples receive NaN in every geochemical feature column. NaN is preserved rather than filled (with 0 or with an imputation) because "no sample measured" is not equivalent to "no copper present." Downstream models that cannot consume NaN natively (Random Forest) will apply a sentinel imputation within their own training pipeline in Phase 4; the trade-off is documented there.

After running 2.5, I noticed - "Non-null coverage varies by feature: Cu/Pb aggregates cover 1,522 of 1,545 sampled cells (23 cells had no measurable Cu/Pb), while As_frac_above covers only 976 — censoring above the 20 ppm As anomaly threshold removes As information from 37% of sampled cells. This asymmetry is preserved rather than imputed. Also, Au_frac_above and Au_frac_unknown were dropped from the feature set after confirming that the entire dataset contains only 9 above-threshold Au samples; the resulting features are near zero-variance with insufficient positive examples for the model to learn from. This is a consequence of the Au censoring problem documented in 2.2.

### 2.6 Smoke test — feature-class separation

Class separation was quantified via Cohen's d across all cells with
non-null values:

| Feature | n(dep) | n(non) | Cohen's d | Interpretation |
|---|---|---|---|---|
| Cu_mean  | 29 | 1493 | +0.98 | large — primary signal |
| Cu_max   | 29 | 1493 | +0.65 | medium-large — anomaly peak |
| Pb_mean  | 29 | 1493 | +0.05 | negligible standalone — kept for ratio |
| Mo_frac_above | 29 | 1493 | +0.48 | medium — pathfinder signal |
| As_frac_above | 15 | 961  | +0.21 | small, wide CI — test empirically |
| Au_frac_above | 30 | 1459 | ~0     | dropped — sparse (9 True across dataset) |

Cu_mean is the strongest single-feature separator, consistent with the geological expectation that every porphyry deposit lies within a Cu enrichment halo. Pb_mean does not separate classes on its own (expected: Pb is a skarn/epithermal pathfinder, not porphyry) butis retained for ratio features. Au features were dropped due to insufficient positive samples (2.2). As_frac_above is trained on only 15 deposit cells — statistically fragile and flagged for the ablation experiment in Phase 4.


### 2.7 Magnetics — zonal statistics

Magnetic anomaly was aggregated to 10 km cells via `rasterstats.zonal_stats`
with `all_touched=True` (approx. 8–9 pixels per cell at the raster's native
resolution). Aggregations: mean, min, max, std.

Geological rationale: the classical porphyry Cu magnetic expression is a magnetic low (from potassic alteration destroying magnetite) surrounded by a magnetic high, producing a steep gradient. At 10 km cells we cannot resolve the ring pattern, so `mag_mean` and `mag_min` capture the alteration-related depression while `mag_std` captures the gradient between alteration and host. `mag_max` is retained as a candidate but flagged as least diagnostic — magnetic highs are as often barren mafics as they are porphyry halos.

Limitation: the EMAG2 V3 product used here is upward-continued to ~4 km altitude, attenuating shallow magnetic features. Sharp porphyry-scale magnetic expressions are expected to be smoothed out at this resolution. A future iteration with raw aeromagnetics would be expected to sharpen
the deposit-scale signature.

Class separation for magnetic features (Cohen's d):

| Feature | n(dep) | n(non) | Cohen's d | Direction | Interpretation |
|---|---|---|---|---|---|
| mag_mean | 37 | 3027 | −0.26 | deposits lower | Magnetic low — classical porphyry alteration signature |
| mag_min  | 37 | 3027 | −0.33 | deposits lower | Strongest feature — captures alteration core |
| mag_max  | 37 | 3027 | −0.17 | deposits lower | Weak; highs often from barren mafics |
| mag_std  | 37 | 3027 | +0.16 | deposits higher | Within-cell gradient — deposits straddle alteration boundaries |

All four effect directions match classical porphyry Cu magnetic geology. Magnitudes are small (|d| ≤ 0.33), consistent with three expected attenuations: (i) upward continuation to ~4 km altitude
smooths shallow anomalies; (ii) 16-pixel averaging inside 10 km cells dilutes the ring pattern; (iii) porphyry deposits are magnetite-heterogeneous (some have magnetite-bearing cores, some have destroyed magnetite), so class-mean separation is weak even though class-conditional direction is consistent. The four features are retained in the model; redundancy between mag_mean and mag_min will be assessed via Phase 5 SHAP.

### 2.8 Geology — rock-type fractions and distances

Rock types were aggregated to 10 km cells as **area fractions**
(gpd.overlay of grid × SGMC polygons, then polygon-fragment area divided by cell area). Centroid-label assignment was rejected because porphyry systems commonly sit at lithological contacts — a cell's *composition* is more informative than which rock type happens to contain its centroid. The 23 SGMC `MAJOR1` rock types were mapped to 11 porphyry-relevant categories:

| Category | SGMC `MAJOR1` values | Role |
|---|---|---|
| intrusive_felsic | Granite, Granitic | Source — Laramide plutons |
| intrusive_intermediate | Diorite, Hypabyssal-dacite | Source — Cu-fertile granodiorites |
| intrusive_mafic | Hypabyssal-basalt | Low — rarely porphyry-related |
| volcanic_felsic | Rhyolite | Host — common ore host |
| volcanic_mafic | Basalt | Low — unfavorable host |
| volcanic_undifferentiated | Volcanic | Mixed |
| sedimentary_carbonate | Limestone | Reactive host |
| sedimentary_clastic | Conglomerate, Sandstone, Shale, Arenite, Mudstone | Neutral host |
| sedimentary_unconsolidated | Gravel, Sand, Silt | Cover — buries deposits |
| metamorphic | Metasedimentary, Metavolcanic, Gneiss, Quartzite, Quartz-feldspar-schist | Variable |
| other | blank, Water | Rare |

Distances (km, from cell centroid to nearest feature polygon/line)
were computed for three feature types:

1. **`dist_intrusion_any_m`** — nearest igneous-intrusive polygon,
   any age (815 polygons)
2. **`dist_intrusion_laramide_m`** — nearest intrusion whose
   AGE_MIN or AGE_MAX contains `Late-Cretaceous`, `Paleocene`, or
   `Eocene` (198 polygons). This is a proxy for the Laramide
   magmatic pulse (~80–50 Ma) that produced Arizona porphyry Cu
   deposits. SGMC does not support finer period-level isolation;
   the proxy accepts intrusions whose age *range* overlaps the
   Laramide window, which is inclusive rather than strict.
3. **`dist_fault_any_m`** — nearest SGMC structure of any type
   (4,300 faults). Fault-type splitting was not attempted because
   thrust vs. normal vs. detachment distinctions leave 105–124
   polygons per type; distance signal would be sparse outside
   large fault corridors. `dist_fault_any_m` captures the fluid-
   focusing role regardless of kinematic type.

Class separation for geological features (Cohen's d):

| Feature | n(dep) | n(non) | Cohen's d | Interpretation |
|---|---|---|---|---|
| dist_intrusion_laramide_m | 37 | 3027 | −1.31 | **Strongest feature in the model.** Deposits average 5.9 km from Laramide intrusions vs 57.6 km background. |
| dist_intrusion_any_m | 37 | 3027 | −1.07 | Strong. Laramide filter improved separation — key validation. |
| frac_sedimentary_carbonate | 37 | 3027 | +0.65 | Strong, but may be outlier-driven (Bisbee/Ray) — flagged for Phase 3. |
| frac_intrusive_felsic | 37 | 3027 | +0.67 | Strong — deposits sit in granitic source rocks. |
| frac_volcanic_felsic | 37 | 3027 | +0.62 | Strong — rhyolite host. |
| dist_fault_any_m | 37 | 3027 | −0.60 | Deposits near faults — fluid focusing. |
| frac_sedimentary_clastic | 37 | 3027 | −0.52 | Negative — clastic sedimentary is poor host. |
| frac_metamorphic | 37 | 3027 | +0.36 | Weak positive — metamorphic hosts. |
| frac_sedimentary_unconsolidated | 37 | 3027 | −0.20 | Cover signal — gravel buries deposits. |
| frac_intrusive_mafic | 37 | 3027 | −0.14 | Weak negative — mafic intrusions not fertile. |
| frac_other | 37 | 3027 | −0.11 | Sanity check — unclassified bucket has near-zero signal. |
| frac_volcanic_mafic | 37 | 3027 | −0.10 | Weak negative — basalt not a host. |
| frac_volcanic_undifferentiated | 37 | 3027 | +0.10 | Weak — "Volcanic" without detail is ambiguous. |
| frac_intrusive_intermediate | 37 | 3027 | −0.08 | **Surprising** — see MAJOR1 taxonomy note below. |

The Laramide age filter produced a *stronger* separator than any-age intrusions (d = −1.31 vs −1.07), confirming that Laramide magmatism — not Proterozoic or Miocene magmatism — is what predicts porphyry Cu occurrence in Arizona. This is the single most important validation that the geological model is encoded correctly in the pipeline.

**Note on `frac_intrusive_intermediate`:** expected positive (Cu-fertile diorite/granodiorite sources), observed weak negative (d = −0.08). Explanation: SGMC's `MAJOR1` field labels most Laramide plutons as `Granite` regardless of true composition. Cu-fertile granodiorites are therefore absorbed into `frac_intrusive_felsic`, and `frac_intrusive_intermediate` captures only small mafic phases and older plutons. Feature is retained as a diagnostic but excluded from the primary feature set.

**Note on `dist_intrusion_laramide_m` and label structure:** For deposit cells where the deposit polygon is itself inside a Laramide intrusion polygon, this feature may be near zero by construction. This is geologically correct — porphyry deposits occur in intrusions — but the local structure near deposit cells is specifically what spatial CV in Phase 4 is designed to test. If the model generalizes to Laramide intrusions *without* known deposits, the feature is genuinely predictive; if it only fits the deposit-intrusion coincidence, spatial CV will show it.

>> 11 of 3,064 cells have <99% geology coverage, none of which are deposit cells. Zero-coverage cells sit at the state border where SGMC does not extend. Fractions remain unnormalized (they naturally sum to <1), preserving the information 'we have incomplete geological mapping here' rather than masking it.

### 2.9 Spatial cross-validation

Random K-fold CV is invalid for this dataset because spatially adjacent
cells share >90% of their feature values (Tobler's law). Random splits
would place spatially-near cells in both train and test, inflating
metrics by 20–40 F1 points on this class of problem.

We use **leave-one-district-out CV with 30 km envelopes**:

- Deposit cells were clustered into districts via DBSCAN (eps=40 km).
  This produced 5 districts with ≥3 deposits (Miami-Globe-Superior,
  Sierrita-Green Valley, Morenci, Bagdad, Oracle-San Manuel) plus
  isolated deposits and one 2-deposit cluster.
- The 5 large districts become individual CV folds. All remaining
  isolated deposits (9 cells across Ajo, Bisbee, Kingman, Silver Bell,
  and 5 others) were combined into a "scattered" fold.
- For each fold, the held-out set is **all cells within 30 km of any
  deposit in that fold** — deposits plus their background envelope.
- Cells more than 30 km from every known deposit (2,461 cells, 80.3%
  of grid) are always in the training set.

The 30 km envelope size is chosen so that no porphyry's alteration halo
(typically <15 km radius) is ever split between train and test.
Consequently the model never sees any partial signature of a held-out
district's deposits.

| Fold | Cells | Deposits | Background |
|---|---|---|---|
| miami          | 123 | 12 | 111 |
| sierrita       |  85 |  6 |  79 |
| morenci        |  58 |  4 |  54 |
| bagdad         |  59 |  3 |  56 |
| oracle_sanman  |  54 |  3 |  51 |
| scattered      | 224 |  9 | 215 |
| (no fold)      | 2461 | 0 | 2461 |

Each fold answers a distinct geological question: Can the model find
the largest district (Miami) without training on any Miami deposits?
Can it find the single largest AZ porphyry (Morenci)? Can it identify
isolated porphyries (scattered) given training only on dense districts?

**Reporting caveat:** fold sizes are imbalanced (3–12 deposits). Per-fold metrics are reported individually; aggregate metrics use deposit-weighted averaging so that miami's 12 positives count more than bagdad's 3. Fold metrics for bagdad and oracle_sanman carry wide confidence intervals
due to small positive sample count and are reported as ranges where appropriate.


### 2.91 Log transforms

Features were log-transformed with log1p (natural log of x+1) if and
only if |skewness| exceeded 1.0 AND the feature was strictly non-negative.
Transformed features (suffix _log): Cu_mean, Cu_max, Pb_mean, Pb_max,
dist_intrusion_laramide_m, dist_intrusion_any_m, dist_fault_any_m.
Mag_max and mag_std were checked individually and transformed only if
their skew exceeded the same threshold.

**Not transformed, with explicit reasons:**

- Cu_Pb_logratio — already on log scale by construction (§2.10)
- Mo_frac_above, As_frac_above, *_frac_unknown — bounded [0,1],
  log1p(0) undefined for the many true zeros
- mag_mean, mag_min — signed (nT can be negative over magnetic lows);
  log undefined. Physical units (nT) are already interpretable and
  tree models are invariant to monotone transforms of scale.
- frac_* — bounded [0,1], sum to ≤1, log1p distorts the interpretation

Log1p was preferred over log because many features have structural
zeros (cells with no intrusive rocks have frac = 0; cells whose
centroid lies inside a Laramide intrusion have distance = 0),
and log1p handles zeros gracefully.

**Raw and logged versions were NOT both kept.** A monotone transform
of a feature carries no independent information for a tree model, and
keeping both would halve the interpretability of Phase 5 SHAP feature
importance by splitting importance across two identical columns. Raw
versions remain in `grid_features` (for Phase 3 EDA display and
Phase 5 partial-dependence plots) but are excluded from FEATURE_COLS_FINAL.

### 2.92 Feature scaling

No global feature scaling was applied. Tree-based models (Random
Forest, XGBoost, LightGBM) are scale-invariant. A logistic regression
baseline (Phase 4) uses StandardScaler within a per-fold
sklearn Pipeline so that scaling statistics are fitted on training
data only, avoiding test-set leakage into feature preprocessing.

### 2.923 Geochemistry — continuous

Cu_mean_log and Cu_max_log both show the deposit class shifted one full peak-width to the right of the non-deposit class, matching the Cohen's d values of +0.98 and +0.65 from the Phase 2.6 smoke test. The geological reading is direct: porphyry Cu systems are surrounded by kilometer-scale Cu enrichment halos formed by hydrothermal fluid flow, and cells inside those halos should show elevated stream-sediment Cu. The feature is capturing that halo.

The distributions overlap between log1p ≈ 4.0 and 5.9 (Cu ≈ 55–365 ppm). That overlap has at least four interpretations, and I cannot distinguish them from the histogram alone: (i) unmapped porphyries mislabeled as background (the presence-only problem from methodology §3), (ii) contaminated stream sediments near historical mining, (iii) non-porphyry Cu-bearing geology (skarns, supergene zones), or (iv) cells with one or two samples where the mean is unreliable. Distinguishing these is a Phase 5 error-analysis task, not a Phase 3.1 task.

Note also that a small number of deposit cells sit below log1p ≈ 4.5 (Cu < 90 ppm). These are likely deposits buried under post-mineral cover or located up-drainage from their stream-sediment sample site. This is the presence-only problem in reverse and will constrain how well Cu_mean_log can predict on its own.

Pb_mean_log and Pb_max_log do not show this pattern — the median lines for deposits and non-deposits are nearly coincident and the distributions overlap almost completely, consistent with d = +0.05 and +0.00. This is expected: Pb is a skarn/epithermal pathfinder, not a porphyry pathfinder. Non-deposit cells with extreme Pb (up to 24,000 ppm) are likely galena veins or old smelter contamination.

Cu_Pb_logratio shows moderate separation (d = +0.51) — its red median sits visibly to the right of the blue median, matching the porphyry-vs-skarn discrimination it was designed for. It is retained as a feature.

Action: all five features retained. The overlap is not a defect to fix; it's the reason the problem is non-trivial and why the model needs the Laramide-intrusion distance feature (d = −1.31) to disambiguate the middle cases.

### 2.293 — Correlations and redundancy

Spearman correlations across all 24 features reveal four redundancy clusters
for Phase 4 ablation to test: (i) Cu_mean_log and Cu_max_log at r=0.9;
(ii) Pb_mean_log and Pb_max_log at r=0.9; (iii) mag_mean and mag_max at r=1.0
(effectively identical); (iv) dist_intrusion_laramide_m and dist_intrusion_any_m
at r=0.8. These are expected — they represent the same underlying
measurement (Cu, Pb, magnetic field, intrusion proximity) at different
quantiles. Redundancy was NOT resolved by correlation-based feature
selection (that would leak test-fold information); it is scheduled for
CV-fold ablation in Phase 4.

One unexpected correlation is `dist_intrusion_any_m × dist_fault_any_m_log = −0.6`,
reflecting the extensional Basin-and-Range fault systems of western Arizona
where intrusions are sparse. Flagged for Phase 5 investigation.

Rock-type fraction correlations in the naive Spearman view are heavily
contaminated by the compositional closure constraint. CLR-corrected
correlations replace the naive ones for any geological interpretation
(see `reports/figures/corr_fractions_clr.html`).
---

## 3. Known limitations

1. **Presence-only labeling.** A `deposit = 0` cell means "no *known* deposit in MRDS," not "no deposit." Buried or undrilled porphyry systems exist and are labeled as negatives. The model's performance should be interpreted as *ranking known deposits*, not as predicting the full deposit population.

2. **MRDS quality is uneven.** Deposit coordinates are typically accurate to a few hundred meters, sometimes worse. Deposit types are occasionally misclassified (skarns and polymetallic veins sometimes tagged "porphyry"). We accept this noise; a deposit-label cleaning pass is documented in a later section.

3. **Sampling bias is not fully correctable.** The streetlamp problem (2.3) is documented, quantified, and mitigated by (i) excluding `n_samples` as a feature and (ii) spatial CV. It is *not* eliminated. A model built on this data will inherit residual bias toward previously-explored ground; this is disclosed and future work should consider stratification by survey area.

4. **Geochemical censoring loses information.** Binary-thresholded Mo, As, and Au cannot distinguish a sample at 5.1 ppm from one at 500 ppm. Ordinal strength of anomaly is lost. For prospectivity (which is fundamentally a *ranking* problem), the loss is acceptable; for deposit-grade modeling it would not be.

5. **UTM 13N districts are distorted.** Eastern Arizona (>−109°W) is computed in UTM 12N, introducing <0.5% linear distortion. This has no effect on 10 km binning at the resolution of Arizona but is disclosed for completeness.

6. **MAUP.** A different grid origin or cell size would produce different per-cell statistics. Grid origin and cell size are fixed and justified here; robustness to grid size is not tested.

---

## 4. Open questions / assumptions to verify

- **Does geochem actually add predictive power beyond geology + geophysics?** The comparison between a "geology+magnetics only" model and a "geology+magnetics+geochem" model, evaluated under leave-one-district-out spatial CV, is the definitive test of whether the residual streetlamp bias in geochem is dominating. If the gain is real under spatial CV, it's geological signal; if it only appears under random CV, it's survey-coverage leakage. **Planned in Phase 4.**

- **Do deposit cells and non-deposit cells differ systematically in the *composition* of geochemistry after conditioning on sample count?** If geochem-composition difference collapses once you control for `n_samples`, then even the geochemical *values* are contaminated by density. Worth a scatter/regression in Phase 3.

- **Are the 37 deposit cells truly mutually independent?** Several are in the Miami-Globe-Superior district within 15 km of each other. If so, they are one signal, not 37. Leave-one-district-out CV should be designed to respect district boundaries — currently only leave-one-cell-out is planned.

- **Do Cu and Pb continuous values correlate with LOD campaign rather than geology?** Assumed not (LODs low relative to background) but not formally tested.

---

## Appendices

*(Sections E–G of Phase 1, and Phase 2 onwards, will be appended as they are completed.)*
