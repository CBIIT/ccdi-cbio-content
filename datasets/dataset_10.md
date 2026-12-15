## UCSF Pediatric Malignancies (phs002430)
The UCSF Pediatric Malignancies dataset is a whole genome sequencing and RNA-Seq characterization of pediatric solid tumors, patient-derived xenografts (PDXs), and PDX-derived cell lines. Sample level data include tumor–normal paired variant calls, segmented copy number, structural variants, and RNA-Seq expression for 359 samples across 239 patients. Controlled access data is available via dbGaP authorization under accession number [phs002430](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/study.cgi?study_id=phs002430.v1.p1). Reference genome: GRCh38/hg38. The dataset supports methods described in Sayles et al. Cancer Discovery 2019 (PMID 30266815). More participant information can be found in a follow-up study in Clinical Cancer Research 2024 (PMID 37703185).


### Clinical Data
Clinical data include Cancer Type (higher level ICD-O groupings such as 'Osseous and chondromatous neoplasms', 'Myomatous neoplasms', 'Lymphoid leukemias'), Cancer Type Detailed (specific ICD-O-3 histology such as Osteosarcoma NOS, Alveolar Rhabdomyosarcoma, Hepatoblastoma NOS), General Tumor Type (broad grouping: Sarcoma, CNS Tumor, Neuroblastoma, Hepatoblastoma, Leukemia/Lymphoma, Other), Sample Type, Sample Class (Primary Tumor / PDX / Cell Line), Sample Description, Anatomic Site, Treatment History (chemotherapy, radiation), and Overall Survival. Diagnoses for the 8 commercial osteosarcoma cell lines (143B, HOS, MG63, MG63.3, SAOS2, SJSA, U2OS, and hFOB1.19) were sourced from Cellosaurus.


### Mutation Data
Somatic mutations were called on tumor–normal paired WGS using Mutect2 and annotated with the Variant Effect Predictor (VEP) plus vcf2maf conversion. Standard cBioPortal MAF filtering applies, and cBioPortal automatically excludes variants classified as Silent, Intron, IGR, 3'UTR, 5'UTR, 3'Flank, and 5'Flank (except TERT promoter mutations).


### Copy Number Data
Segment level log2 copy number calls were provided as source WGS output (data_cna_hg38.seg). Segment data were intersected with UCSC hg38 refGene coordinates and assigned gene level continuous log2 values via overlap weighted mean. Both continuous (data_log2_CNA.txt) and discrete (data_CNA.txt) matrices are provided.

Discrete CNV calls use GISTIC-like thresholds aligned with Sayles et al. 2019:
* Amplification (+2): log2 > 2.0 (~ CN > 8, per Sayles 2019 high-level amp)
* Gain (+1): log2 > 0.3
* Neutral (0): -0.3 to 0.3
* Shallow deletion (-1): -1.0 to -0.3
* Deep deletion (-2): log2 < -1.0


### Structural Variant Data
Structural variants were called on WGS using both Manta and Delly, then merged to a consensus set of high confidence calls (both callers required). Consensus SVs were converted to standard cBioPortal SV format with breakpoint gene annotations.
