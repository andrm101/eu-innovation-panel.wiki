# EU Regional Innovation Panel

**Non-causal, descriptive archetype taxonomy of EU NUTS2 regional innovation ecosystems.**
242 regions · 27 member states · k=2 data-driven archetypes · full manuscript + Streamlit dashboard.

Base study of a three-project research programme — its Gold layer (PCA scores) feeds directly into [EU-MegaCampus-Siting](https://github.com/andrm101/eu-megacampus-siting)'s site-intelligence scoring.

## Abstract

Regional innovation capacity in the European Union exhibits persistent structural heterogeneity across NUTS2 regions. This paper characterises that heterogeneity using a data-driven archetype taxonomy derived from 242 EU NUTS2 regions across all 27 member states. Composite dimension scores for prosperity, talent, digital infrastructure, and innovation cluster intensity are constructed via principal component analysis (PCA) and combined through k-means clustering (k=2, silhouette=0.409). Two structurally distinct archetypes emerge: *Catching-up & peripheral regions* (n=108, 45% of the sample, 82 transition regions) and *Advanced innovation regions* (n=134, 55%, 4 transition regions). All 16 features distinguish archetypes at FDR-corrected significance (Benjamini-Hochberg, α=0.05), with large effect sizes (Cohen's d ≥ 0.8) for 13 features. GDP per capita (d=+2.32), human capital (d=+2.06), and enterprise digital adoption (d=+1.81) show the strongest associations. Spatial analysis confirms strong autocorrelation in archetype membership (Global Moran's I = 0.515, p < 0.001), with 82 spatially coherent advanced-innovation clusters and no significant catching-up clusters. Country fixed-effects decomposition shows that archetype separation persists within countries (within-country d ≥ 0.67 for all four dimension scores), though approximately half the gross effect is attributable to between-country differences. A co-specialisation typology across four sector dimensions reveals that energy-utility over-representation without innovation co-specialisation is the dominant structural profile of catching-up regions (n=78, 74% A1).

**All findings are observational and descriptive; no causal claims are made.** This is a strict project convention, auto-enforced by a `vocab_guard.py` forbidden-token check on every artifact — see [Methodology & Hypothesis Testing](Methodology-and-Hypothesis-Testing).

## Key results

| Question | Test / Statistic | Result |
|---|---|---|
| How many archetypes? | Silhouette-optimal k-means, k=2–5 | k=2, silhouette=**0.409** (best) |
| Which features separate archetypes? | Cohen's d + Mann-Whitney U, BH-FDR corrected | 16/16 features significant; 13 large-effect (d≥0.8) |
| Is archetype membership spatially clustered? | Global Moran's I, 999-permutation test | I=**0.515**, p=0.001 (yes) |
| Does separation survive within-country comparison? | Country-demeaned Cohen's d | Retains 35–45% of effect within-country |
| Is Ward hierarchical clustering consistent with k-means? | Adjusted Rand Index | ARI=0.615 (moderate agreement) |

## Figures

![Cluster scatter — archetype separation in PCA score space](images/p5_cluster_scatter.png)
*k=2 archetypes projected onto prosperity/talent score space.*

![Archetype radar profile across four dimension scores](images/p5_archetype_radar.png)
*Mean dimension-score profile per archetype (prosperity, talent, infrastructure, cluster intensity).*

![LISA cluster map — local spatial autocorrelation of archetype membership](images/p6b_lisa_map.png)
*Local Indicators of Spatial Association: 82 high-high (advanced) clusters, 0 significant low-low clusters.*

![Cohen's d effect sizes for archetype-separating features](images/p6_cohens_d.png)
*Standardised mean differences (A2 − A1) with bootstrap 95% CIs, BH-FDR corrected.*

![Co-specialisation typology map](images/p6d_cospec_map.png)
*10-pattern sectoral co-specialisation typology across NUTS2 regions.*

![PCA variance explained](images/p4_pca_variance_explained.png)
*Variance explained by principal components underlying the talent and innovation-cluster dimension scores.*

## Architecture

```mermaid
flowchart TD
    Raw["data/raw — Eurostat, CORDIS, OECD"] --> P2["P2 Ingestion — Silver: 242 x 43"]
    P2 --> P3["P3 EDA — Moran's I, 9 figures"]
    P3 --> P4["P4 PCA — 4 scores, Gold: 242 x 66"]
    P4 --> P5["P5 Clustering — k=2 archetypes"]
    P5 --> P6["P6 Barriers/Enablers + spatial + country FE + co-specialisation"]
    P6 --> P7["P7 Dashboard — Streamlit, 5 tabs"]
    P6 --> P8["P8 Regional Profiles"]
    P8 --> P9["P9 Manuscript"]
    P4 --> Downstream["Consumed by EU-MegaCampus-Siting"]
```

## Reproducing this study

```bash
docker build -t eu-innov:latest .
make reproduce   # ~90-120 min, all phases
make audit       # verify pipeline_audit.json == PASS
make dashboard   # localhost:8501
```

Full details in the repo's `REPRODUCE.md` and `CLAUDE.md`.

## Pages

- [Methodology & Hypothesis Testing](Methodology-and-Hypothesis-Testing)
