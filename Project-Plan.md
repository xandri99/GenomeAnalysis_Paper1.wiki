# Overview of the Project

The aim of our project is to replicate the analysis described by the paper "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum".
This paper is focused on understanding the factors that contribute to the fitness of _Enterococcus faecium_ in human serum. This is a major cause of nosocomial infections and poses significant challenges due to acquired resistance to multiple antibiotics. The authors employ a combination of RNA sequencing (RNA-seq) and transposon sequencing (Tn-seq) approaches to identify genes that contribute to growth of _E. faecium_ in human serum.

In order to achieve our goals, we will perform the following analysis, with the specified softwares:

1. RNA-seq analysis:
>  * Preprocessing: trimming and quality control (before and after) of raw RNA-seq reads (FastQC and Trimmomatic)
>  * Genome Assembly to reference genome (Spades and Canu)
>  * Structural and functional Annotations (sequencesProkka)
>  * Differential expression analysis (Htseq and DESeq2)

2. Tn-seq analysis:
  * Preprocessing: trimming and quality control (before and after) of raw Tn-seq reads (FastQC and Trimmomatic)
  * Genome Assembly to reference genome (Spades and Canu)
  * Structural and functional Annotations (sequencesProkka)
  * Differential expression analysis (Htseq and DESeq2)

3. Integration of RNA-seq and Tn-seq data:
  * Comparison of Differential expression analysis (expressed genes and essential genes)





## What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

## What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)

## How will you organize your data? (see “Project Organization”)


# Analysis & Schedule

| Day    | Deadline | Process                              | Data Used                          | Software        | Estimated Time | Status    |
| ------ | -------- | -----------------------------------  | ---------------------------------- | --------------- | -------------- | --------- |
| 23/03  | 23/03    | Seminar                              | -                                  | -               | 2h             | Completed |
| 25/03  | 29/03    | Write Project Plan                   | -                                  | -               | 5h             | On-going  |
| 28/03  | 13/04    | Read Quality Control                 | Illumina                           | FastQC          | 10min          | Pending   |
| 30/03  | 13/04    | Reads Preprocessing + quality check  | Illumina                           | Trimmomatic     | 50min          | Pending   |
| 4/04   | 13/04    | Genome Assembly                      | Illumina & PacBio                  | Spades & Canu   | 6.5h           | Pending   |
| 7/04   | 13/04    | Assembly Evaluation                  | Data from the Assembly             | Quast           | 15min          | Pending   |
| 10/04  | 13/04    | Structural and functional Annotations| Data from the Assembly             | sequencesProkka | 5min           | Pending   |
| 14/04  | 02/05    | Aligner                              | DNA & bacterial RNA                | BWA             | 45min          | Pending   |
| 18/04  | 02/05    | Differential Expression              | Count features                     | Htseq           | 7h             | Pending   |
| 24/04  | 02/05    | Differential Expression              | Comparison                         | Deseq2          | unknown        | Pending   |
| 30/04  | 17/05    | Work on Github                       | All data from the experiments      | Github          | 10h            | On-going  |
| 10/05  | 17/05    | Prepare Slide Show                   | All relevant data                  | Google Slides   | 3h             | Pending   |



* Maybe a step for Synteny comparison with closely related genomes should be added in the project plan.


# Data management plan


```bash
project_directory/
│
├── raw_data/
│   ├── RNA-seq/
│   │   ├── sample_1.fastq.gz
│   │   ├── sample_2.fastq.gz
│   │   └── ...
```
