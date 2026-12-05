# GWAS & oculomics resources

A public catalogue connecting genetic association data with questions about eye health, blood molecules, proteins and cardiovascular disease.

## The research in one picture

[![Conceptual map connecting public genetic association results with eye measurements, blood molecules, proteins, and eye and heart conditions. Lines represent possible research connections, not proven causes or a single shared group of participants.](assets/research-data-map.svg)](assets/research-data-map.svg)

**Reading the figure:** each outer box is a type of measurement or health outcome. The centre represents GWAS summary results: statistical evidence about how genetic variants relate to a trait across a study population. The connecting lines show questions researchers can investigate across studies. Select the figure to open it at full size.

**GWAS** means *genome-wide association study*. **Oculomics** studies how measurements from the eye relate to health elsewhere in the body.

## Full dataset directory

All 12 resources from the original catalogue are listed below with their original data-source and paper links. Follow the provider links for available files, releases and access instructions. The repository hosts the catalogue and figure; the underlying GWAS files are obtained from their providers.

The workspace counts below refer to the **23 November 2026 snapshot**, not files uploaded to this repository. For complete provenance, exact accessions, limitations and additional imaging resources, see the **[full technical catalogue](CATALOGUE.md)**.

| Study or resource | What it contains | Data sources and papers |
| :--- | :--- | :--- |
| **Qiang et al. 2025 — plasma metabolome GWAS** | Genetic associations with plasma metabolites; the recorded workspace snapshot includes all 313 listed summary files. | [Figshare data record](https://doi.org/10.6084/m9.figshare.29390471.v1) · [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC12449471/) |
| **METSIM — metabolite GWAS** | Metabolite GWAS catalogue covering 1,391 traits; the workspace snapshot includes six selected traits. | [METSIM PheWeb](https://pheweb.org/metsim-metab/phenotypes) · [paper](https://doi.org/10.1038/s41467-022-29143-5) |
| **GeneRISK — lipidomics GWAS** | GWAS of 179 lipid traits; four selected lipid-species files are recorded in the workspace. | [GWAS Catalog study GCST90277243](https://www.ebi.ac.uk/gwas/studies/GCST90277243) · [GCST90277291](https://www.ebi.ac.uk/gwas/studies/GCST90277291) · [GCST90277304](https://www.ebi.ac.uk/gwas/studies/GCST90277304) · [GCST90277346](https://www.ebi.ac.uk/gwas/studies/GCST90277346) · [study paper](https://doi.org/10.1038/s41467-023-42532-8) |
| **Cadby et al. 2022 — molecular lipid species** | Genetic associations with molecular lipid species; two selected source files are recorded. | [GCST90024949](https://www.ebi.ac.uk/gwas/studies/GCST90024949) · [GCST90025147](https://www.ebi.ac.uk/gwas/studies/GCST90025147) · [paper](https://doi.org/10.1038/s41467-022-30875-7) |
| **Zhao et al. 2023 — circulating protein pQTLs** | Genetic associations with circulating proteins (pQTLs); selected FGF19 and IL-6 resources. | [FGF19, GCST90274787](https://www.ebi.ac.uk/gwas/studies/GCST90274787) · [IL-6, GCST90274815](https://www.ebi.ac.uk/gwas/studies/GCST90274815) · [paper](https://doi.org/10.1038/s41590-023-01588-w) |
| **Zekavat et al. 2024 — OCT retinal layers** | Genetic associations with retinal-layer thickness measured using OCT eye scans. | [Ocular Knowledge Portal dataset](https://ocular.hugeamp.org/dinspector.html?dataset=Zekavat2021_RetinalLayerThickness_EU) · [paper](https://doi.org/10.1126/scitranslmed.adg4517) |
| **Jackson et al. 2025 — spatial OCT thickness** | Genetic associations with spatial patterns of retinal thickness (six functional principal components). | [GWAS Catalog accessions](https://www.ebi.ac.uk/gwas/studies/GCST90455721) · [OSF record](https://doi.org/10.17605/OSF.IO/KZUGV) · [paper](https://doi.org/10.1038/s41467-024-55635-7) |
| **Beyeler et al. 2024 — fundus vasculometry** | Summary statistics for 17 retinal blood-vessel traits measured from fundus images. | [Zenodo archive](https://zenodo.org/records/12779552) · [paper](https://doi.org/10.1038/s41467-024-52334-1) |
| **FinnGen R13 — disease outcomes** | Disease-outcome summary statistics, including coronary heart disease, macular degeneration and aortic stenosis. | [R13 summary-statistics access](https://www.finngen.fi/en/access_results) · [official R13 manifest](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_manifest.tsv) · [Risteys endpoint definitions](https://r13.risteys.finngen.fi/) |
| **1000 Genomes Phase 3 — LD reference** | A genetic-variation reference used to account for correlations between nearby variants (linkage disequilibrium). | [IEU local-LD guide and download](https://mrcieu.github.io/ieugwasr/articles/local_ld.html) · [1000 Genomes data](https://www.internationalgenome.org/data/) |
| **Chen/TARGET 2023 — aortic stenosis** | Aortic-stenosis GWAS summary statistics from the Chen/TARGET study. | [Zenodo dataset](https://zenodo.org/records/7829401) · [paper](https://doi.org/10.1093/eurheartj/ehad142) |
| **IAMDGC/Fritsche 2016 — advanced AMD** | Public advanced macular-degeneration association data; missing genome-wide effect estimates limit some analyses. | [Original summary file](https://csg.sph.umich.edu/abecasis/public/amd2015/Fritsche_2015_AdvancedAMD.txt.gz) · [study paper](https://doi.org/10.1038/ng.3448) |

## How to access and use the data

1. Choose a resource above and open its original provider page.
2. Select the study, phenotype and release you need, and follow the provider’s download and access instructions.
3. Check the genome build, ancestry, units, alleles, sample overlap and source checksums before combining results. The [technical catalogue](CATALOGUE.md) records study-specific details.

Summary statistics describe associations across a study; they are not individual patient records. Separate GWAS do not form a same-person retinal–molecular dataset, and associations alone do not establish causation.

## Contributing

Suggest a dataset or correction through an [issue](https://github.com/Inamullah-Colab/gwas-oculomics-resources/issues/new) or pull request. Include the paper or DOI, stable accession, phenotype, ancestry, genome build and source access terms.

## Related research

- [RetiSEM framework](https://github.com/Inamullah-Colab/ReitSEM)
- [Research portfolio](https://inamullah-colab.github.io/)
