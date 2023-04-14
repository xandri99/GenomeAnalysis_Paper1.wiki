# Overview of the Project

The aim of our project is to replicate the analysis described by the paper "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum".
This paper is focused on understanding the factors that contribute to the fitness of _Enterococcus faecium_ in human serum. This is a major cause of nosocomial infections and poses significant challenges due to acquired resistance to multiple antibiotics. The authors employ a combination of RNA sequencing (RNA-seq) and transposon sequencing (Tn-seq) approaches to identify genes that contribute to growth of _E. faecium_ in human serum.

In order to achieve our goals, we will perform the following analysis, with the specified softwares:

1. RNA-seq analysis:
>   - [x] Preprocessing: trimming and quality control (before and after) of raw RNA-seq reads (FastQC and Trimmomatic)
>   - [x] Genome Assembly to reference genome with Spades
>   - [ ] Genome Assembly to reference genome with Canu
>   - [ ] Structural and functional Annotations (sequencesProkka)
>   - [ ] Differential expression analysis (Htseq and DESeq2)

2. Tn-seq analysis:
>   - [ ] Preprocessing: trimming and quality control (before and after) of raw Tn-seq reads (FastQC and Trimmomatic)
>   - [ ] Genome Assembly to reference genome (Spades and Canu)
>   - [ ] Structural and functional Annotations (sequencesProkka)
>   - [ ] Differential expression analysis (Htseq and DESeq2)

3. Integration of RNA-seq and Tn-seq data:
>   - [ ] Comparison of Differential expression analysis (expressed genes and essential genes)



<br/><br/>


# Analysis & Schedule

| Day    | Deadline | Process                              | Data Used                          | Software        | Estimated Time | Status            |
| ------ | -------- | -----------------------------------  | ---------------------------------- | --------------- | -------------- | ----------------- |
| 23/03  | 23/03    | Seminar                              | -                                  | -               | 2h             | &check;Completed|
| 25/03  | 29/03    | Write Project Plan                   | -                                  | -               | 5h             | On-going          |
| 28/03  | 13/04    | Read Quality Control                 | Illumina                           | FastQC          | 10min          | Pending           |
| 30/03  | 13/04    | Reads Preprocessing + quality check  | Illumina                           | Trimmomatic     | 50min          | Pending           |
| 4/04   | 13/04    | Genome Assembly                      | Illumina & PacBio                  | Spades & Canu   | 6.5h           | Pending           |
| 7/04   | 13/04    | Assembly Evaluation                  | Data from the Assembly             | Quast           | 15min          | Pending           |
| 10/04  | 13/04    | Structural and functional Annotations| Data from the Assembly             | sequencesProkka | 5min           | Pending           |
| 14/04  | 02/05    | Aligner                              | DNA & bacterial RNA                | BWA             | 45min          | Pending           |
| 18/04  | 02/05    | Differential Expression              | Count features                     | Htseq           | 7h             | Pending           |
| 24/04  | 02/05    | Differential Expression              | Comparison                         | Deseq2          | unknown        | Pending           |
| 30/04  | 17/05    | Work on Github                       | All data from the experiments      | Github          | 10h            | On-going          |
| 10/05  | 17/05    | Prepare Slide Show                   | All relevant data                  | Google Slides   | 3h             | Pending           |



* Maybe a step for Synteny comparison with closely related genomes should be added in the project plan.


<br/><br/>
# Data management plan

In this project we will be using different types of data: The raw data that is provided for us, the outputs and configuration files form all the analysis executed, and the code that we will need for the correct development.

The data will be organized as following, in my private directory in UPPMAX computational cluster.
```bash

project_directory/
│
├── code/
│ ├── 01_preprocessing/
│ ├── 02_assembly/
│ ├── 03_alignment/
│ ├── 04_annotations/
│ ├── 05_differential_expression/
│ ├── 06_comparison/
│ └── README.md
│
├── raw_data/
│ ├── genomics_data/
│ │ ├── Illumina/
│ │ │ └── ...
│ │ ├── Nanopore/
│ │ │ └── ...
│ │ └── PacBio/
│ │   └── ...
│ │
│ └── transcriptomics_data/
│   ├── RNA-Seq_BH/
│   │ └── ...
│   ├── RNA-Seq_Serum/
│   │ ├── ...
│   │ └── untrimmed/
│   │   └── ...
│   ├── Tn-Seq_BHI/
│   │ └── ...
│   ├── Tn-Seq_HSerum/
│   │ └── ...
│   └── Tn-Seq_Serum/
│     └── ...
│
├── analysis/
│ ├── 01_preprocessing/
│ │ └── ...
│ ├── 02_assembly/
│ │ └── ...
│ ├── .../
│ └── README.md
│
├── results/
│ ├── 01_preprocessing/
│ │ └── ...
│ ├── 02_assembly/
│ │ └── ...
│ ├── .../
│ └── README.md
│
├── working_directory/
│ └── README.md
└── README.md

```
