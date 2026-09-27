# Methodology & Hypothesis Testing

This project is explicitly **non-causal and cross-sectional**. The statistical tests below establish *descriptive, associational* structure in the data — they do not identify causal mechanisms. Causal language ("causes", "effect of X on Y", "driven by") is auto-forbidden project-wide via `src/utils/vocab_guard.py`.

## 1. Dimension score construction

| Score | Construction | Notes |
|---|---|---|
| `score_cost` (prosperity) | Z-score of log₁p(GDP/capita, PPS) | log₁p reduces right-skew (raw skewness = 1.42) |
| `score_talent` | PC1 of HRST/1,000, tertiary attainment, employment rate | Explains 74.4% of talent-block variance |
| `score_infra` | Mean z-score of broadband penetration + enterprise internet use | Mean preferred over PCA — equivalent under equal covariance for 2 features |
| `score_cluster` | PC1 of GERD, BERD, EPO patents, GVA ICT share, 4 sector LQs | Explains 52.5% of innovation-block variance |

Nine features with skewness > 1.0 were log₁p-transformed prior to scoring. 86/242 regions (35.5%) flagged as transition regions (GDP/capita < 75% of EU27 mean).

## 2. Archetype discovery (k-means clustering)

**H0:** There is no cluster structure in the standardised 4-dimension score space beyond what is expected from a single homogeneous population.

- K-means (`n_init=50`, `max_iter=500`, `random_state=42`), swept k=2–5, model selected by maximum average silhouette coefficient (Rousseeuw, 1987) subject to k≤5 and silhouette ≥ 0.35.

| k | Silhouette | Calinski-Harabász | Davies-Bouldin | ARI vs. Ward |
|---|---|---|---|---|
| **2** | **0.409** | **258.1** | **0.896** | 0.615 |
| 3 | 0.338 | 231.0 | 0.997 | 0.815 |
| 4 | 0.241 | 185.0 | 1.237 | 0.454 |
| 5 | 0.229 | 160.6 | 1.376 | 0.507 |

**Result:** k=2 rejected the single-population null on all three internal validity indices simultaneously (highest silhouette and CH, lowest DB). Robustness cross-checked against Ward hierarchical clustering (ARI=0.615, moderate agreement — the two methods disagree mainly at the interface zone between archetypes, which is expected rather than a validity failure).

## 3. Feature-level group differences

**H0:** For each of the 16 structural features, the distribution is identical between Archetype 1 (catching-up) and Archetype 2 (advanced).

- **Test:** Mann-Whitney U (non-parametric, no normality assumption), two-sided.
- **Multiple comparisons correction:** Benjamini-Hochberg FDR, α = 0.05, across all 16 features.
- **Effect size:** Cohen's d (A2 − A1) with 999-iteration percentile bootstrap 95% CIs; interpreted via Cohen's (1988) conventions (|d|<0.2 negligible, 0.2–0.5 small, 0.5–0.8 medium, >0.8 large).

**Result:** All 16/16 tests reject H0 at FDR-corrected α=0.05. 13 of 16 features show large effects. Strongest: GDP/capita (d=+2.32), HRST (d=+2.06), enterprise internet use (d=+1.81). One feature (energy/utilities location quotient) shows a **negative** large effect (d=−1.09), i.e. over-represented in catching-up regions.

- **Discriminative validity check:** L2-regularised logistic regression (C=0.5, `lbfgs`) on the 16 features → archetype label achieves 99.2% training accuracy, confirming the features jointly separate the two groups (L2 regularisation required — unregularised MLE fails to converge due to near-complete separation).

## 4. Spatial autocorrelation

**H0:** Archetype membership (and each dimension score) is spatially randomly distributed across NUTS2 regions — no spatial autocorrelation.

- **Test:** Global Moran's I on Queen contiguity weights (libpysal, row-standardised), significance via 999-permutation conditional randomisation (Anselin, 1995). Queen contiguity chosen over distance-band weights because NUTS2 region area varies from 316 km² (Malta) to 98,984 km² (Lappi) — distance weights would be scale-sensitive. 21 regions with no Queen neighbours (mostly islands) excluded from spatial statistics.

| Variable | Global Moran's I | p-value |
|---|---|---|
| Archetype membership | **0.515** | 0.001 |
| Prosperity score | 0.751 | 0.001 |
| Talent score | 0.496 | 0.001 |
| Infrastructure score | 0.697 | 0.001 |
| Cluster score | 0.341 | 0.001 |

**Result:** H0 rejected for every variable — strong positive spatial autocorrelation throughout.

**Local structure (LISA, p≤0.05):** 82 High-High clusters (advanced regions clustering together), 0 significant Low-Low clusters, 21 High-Low and 18 Low-High spatial outliers, 121 not significant. Interpretation: Archetype 2 (advanced) forms coherent spatial clusters; Archetype 1 (catching-up) is comparatively spatially dispersed.

## 5. Country fixed-effects decomposition

**H0:** Archetype separation is entirely a between-country phenomenon — within-country regional variation carries no discriminative signal once country means are removed.

- **Method:** Country-demean every score/feature (region value − country mean), recompute Cohen's d on demeaned values, express as % of the original (non-demeaned) effect retained.

**Result:** Demeaned effects retain 35–45% of gross effect size on average (talent features most within-country-driven: HRST 43%, tertiary attainment 55%, KIS location quotient 63%). A demeaned logistic regression (no explicit country dummies — country FE implicit in demeaning) still achieves 70.7% accuracy, and 14/27 countries show a genuine mix of both archetypes. H0 rejected — regional-level structure survives country-level control, though roughly half the gross association is attributable to between-country rather than within-country variation.

## 6. Sectoral co-specialisation typology

Rule-based classification (not a null-hypothesis test) using 4 sector location quotients (LQ > 1.0 threshold): ICT services, knowledge-intensive services, hi-tech manufacturing, energy/utilities. 10-pattern hierarchy from "Diversified innovation" (all 3 non-energy sectors > 1.0) down to "Non-specialised" (none > 1.0).

**Result:** 78.5% of regions specialise in ≥1 sector; 39.3% co-specialise in ≥2. "Energy/utilities only" is the dominant pattern (n=78, 74% Archetype 1) — catching-up regions are structurally energy-anchored without innovation co-specialisation. "Diversified innovation" (n=33, 91% Archetype 2) is the clearest advanced-region signature.

---

**Software:** scikit-learn (clustering, logistic regression), libpysal + esda (Moran's I, LISA), scipy/statsmodels (Mann-Whitney U, BH-FDR). All estimators seeded (`random_state=42`); see `src/utils/logging_config.py` for the seed audit trail.

**Full derivation and results narrative:** `reports/p9_manuscript.md` (4,341 words, 2 appendices including a k=3 sensitivity solution).
