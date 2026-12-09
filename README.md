# Promoter methylation, expression and copy number in colorectal cancer

Companion data and code for *A two-slope framework for cross-cohort prioritization of promoter methylation–expression associations in colorectal cancer* by Yi Yu, Fan Liu, Yiyuan Hu and Henglin Zhang.

## Start with the results

| File | Contents |
| --- | --- |
| [Supplementary Tables S1–S26](Supplementary_Tables_S1_S26.xlsx) | Gene-level discovery screen (S1/S18), fixed candidates in Colonomics (S19), exact matches to published CpG–gene associations (S20), pooled single-cell measurement coverage (S21), Colonomics resampling (S22), rectal cancer validation (S25), and drug perturbations (S26). |
| [S27](Supplementary_Table_S27.xlsx) | Purity-adjusted slopes in the fixed promoter set. |
| [S28](Supplementary_Table_S28.xlsx) | Sensitivity to the slope strength and slope change cutoffs. |
| [S29](Supplementary_Table_S29.xlsx) | Promoter spans and fixed CpG coordinates. |
| [S30](Supplementary_Table_S30.xlsx) | Patient resampling in READ, selection-frequency thresholds and Colonomics dosage variability. |
| [Aggregate results](Supplementary_Aggregate_Results.xlsx) | Data for Figure 2, fixed probes and genes, purity summaries and replication contrasts. |

## Run the result checks

Download and extract [the code and CSV archive](CRC_promoter_methylation_code_and_results.zip). From the extracted directory, run `python verify_results.py` with Python 3. The standard-library check reads 14 result CSVs. It checks the discovery screen (8,150 genes), its fixed candidates (340), Colonomics qualifiers (159), highly selected promoters (40), READ qualification (34 of 38 evaluable), the matched comparisons, and strict single-cell coverage (447 CpGs across two patients, 221 observed in both). Patient-level models require separately obtained source files in the layouts described by the analysis scripts.

The [script index](SCRIPT_INDEX.csv) identifies 103 original workflow entries by relative path and SHA-256. The archive preserves the directory tree used by the scripts. It contains 96 study scripts byte-for-byte and two Colonomics scripts in which checks based on hard-coded sample labels were replaced by checks of the source QC metadata. The original and revised masks were compared across the 90 tumors. Five third-party QA utilities can be restored from the listed upstream commits with `python restore_upstream_tools.py`. The helper checks both the upstream digest and the restored file digest. The archive includes its own checksum manifest and README.

## Read the public tables alongside the source studies

Study-generated gene, CpG, cohort, cell-line and resampling results retain their original table labels. S27–S30 match the analysis workbooks byte-for-byte. The aggregate workbook changes its index text to point to this archive. The public S1–S26 workbook distinguishes aggregate study results from source-level records.

* **Colonomics (S12, S13a/b/g, S14f/g).** These worksheets provide access routes and corresponding scripts for tumor-level and leave-one-patient-out records. Access expression through [GSE44076](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE44076), methylation through [GSE131013](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE131013), and copy-number segments through [the original dataset](https://doi.org/10.34810/DATA169). The [cohort resource](https://www.colonomics.org/data/) describes access to additional files.
* **Brisbane (S17).** The specimen-matching worksheet identifies [E-MTAB-7036](https://www.ebi.ac.uk/biostudies/arrayexpress/studies/E-MTAB-7036) and [E-MTAB-8148](https://www.ebi.ac.uk/biostudies/arrayexpress/studies/E-MTAB-8148) and gives the reconstruction criteria and assay script locations. Candidate specimen links must be evaluated from the original annotations.
* **Single-cell data (S21, S24).** S21a contains pooled rows for each selection, S21b retains pooled fixed-CpG coverage and the strict number of patients paired, and S24a reports cross-patient overlap. S21c and S24b point to the original libraries and cell-matching workflow. The two-patient shared CpG count can be recovered from S21b by counting rows with `Strict patients paired` equal to 2. See [GSE97693](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE97693), the [DNA lineage trees](https://doi.org/10.1186/s13015-024-00264-4) and the [RNA copy-number study](https://doi.org/10.1101/gr.277608.122).
* **TCGA (S25d).** The clinical and aliquot worksheet directs readers to [TCGA-READ](https://portal.gdc.cancer.gov/projects/TCGA-READ), the [Pan-Cancer Atlas](https://gdc.cancer.gov/about-data/publications/pancanatlas) and the preparation scripts. [TCGA-COAD](https://portal.gdc.cancer.gov/projects/TCGA-COAD) was used for discovery. Study result tables are indexed by gene, matched gene pair, cohort or resampling draw.
* **Prior work (S11 and S20).** S11 preserves authors' overlap indicators and the source worksheet/row locators for the earlier screen. Original source-probe lists and reported screening values can be read at those locators. S20 reports the three exact matches between our fixed panel and [Hou et al., supplementary Table S4](https://doi.org/10.1186/s13073-026-01766-z). Match the specified gene and CpG coordinates in Table S4 to obtain its coefficient, standard error, P value and FDR. The source records sheet lists accessions and publications.
* **Other GEO resources.** [GSE41586](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE41586), [GSE57343](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57343) and [GSE132465](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132465) supply perturbation or cell-expression data used in designated analyses.

The [file manifest](MANIFEST.csv) gives byte sizes and SHA-256 digests of files distributed here. Original dataset DOIs and third-party licences apply to their respective sources.
