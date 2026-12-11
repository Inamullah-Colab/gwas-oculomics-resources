# Retinal imaging, circulating lipids and macular disease

This thesis project uses summary-level Mendelian randomization (MR) to ask whether genetically predicted retinal traits are associated with circulating lipids, age-related macular degeneration (AMD) or coronary disease, and whether lipid instruments are associated with retinal imaging traits. The retinal phenotypes include vessel measurements from fundus images and individual layers measured by optical coherence tomography (OCT).

Start with the [study workflow](WORKFLOW.md) for the datasets, allele conventions, analysis order, software, input requirements and replication criteria. All paths below start in `retinal-organ-mr-thesis/`.

| Analysis | Main entry points | What the code estimates or checks |
|---|---|---|
| Summary MR | [Pilot](outputs/run_pilot.R) · [Screen](work/eye_screen/screen.R) | Single-SNP and multi-SNP estimates, heterogeneity, strength and multiplicity across specified families |
| Regional colocalization | [Retained loci](outputs/extract_retained_regions.ps1) · [Proxy-LD SuSiE](outputs/run_proxy_susie.R) · [FADS follow-up](work/eye_screen/coloc.R) | Shared and distinct regional signals, with study and LD provenance |
| Linked-participant RetiSEM | [Linkage preflight](outputs/run_pilot.R) | A verified shared cohort is required. Historical row-order IDs cannot establish linkage. This study reports a preflight only. |
| Summary-only RetiSEM-style analysis | [Summary preflight](outputs/run_pilot.R) | Assesses identification of the specified pathway from summary statistics. The study panel had insufficient retinal anchors for a path fit. |
| Separate and joint lipid MR | [Finnish joint model](outputs/fit_joint_lipids.R) · [Canadian joint model](work/retina_panel/fit_panel.R) · [Canadian separate models](work/retina_panel/fit_separate.R) | Marginal and conditional strength for arachidonate and arachidonoyl-GPC across fundus, OCT and AMD |
| Cross-cohort checks and figures | [LIFE OCT](work/cohort_heatmap/life_checks.R) · [Comparison table](work/cohort_heatmap/tables.py) · [Named-lipid replay](work/paper/named.py) | Compares matching traits and MR directions and records which side of the comparison changes |

For a small reproducibility check, follow **Replay the named-lipid analysis** in the workflow. It uses five summary-level input tables from the manuscript's electronic supplement. The upstream analyses also require the original study releases, aligned variant caches and LD resources described there.

This folder distributes study code and documentation. The manuscript and its electronic supplement are distributed separately.
