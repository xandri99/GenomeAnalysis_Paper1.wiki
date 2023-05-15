# 1. Preprocessing

##  Pre-Trimming and Post-Trimming Quality Control 


We used this tool to preproces the Illumina read sequences, which underwent a trimming process, resulting in variations in their lengths. 
The pre-quality check results indicated a high quality of the sequences with an absence of any adapters. Following the Trimmomatic operation, the quality of the reads remained consistent in the post-trimming analysis. 

We don't observe the results that would usually be expected, which can potentially indicate that the data was already trimmed, so this whole process was unnecessary.


|                  | Read File 1                                                                                     | Read File 2                                                                                    |
| ---------------- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| Before Trimming  | ![Pre-1](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/ccb2f470-9c67-4b33-9ace-b26975bf8745) | ![Pre-2](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/6237c0f2-572d-42e7-bcaf-36ae12eb086c) |
| After Trimming   | ![Post-1](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/c2886b53-ad45-456d-927f-113be422590a) | ![Post-2](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/21002bc4-8373-464e-81e4-f2b04b358f80) |


<br />
<br />


# 3. Assembly Quality Evaluation

## Assembly Evaluation with Quast

|                               |     CANU       |     SPADES     |
| ----------------------------- | :------------: | :------------: |
| Genome statistics             | pacbio.contigs |    contigs     |
| Genome fraction (%)           |     85.21      |     81.635     |
| Duplication ratio             |     1.039      |     1.004      |
| Largest alignment             |    137654      |     95273      |
| Total aligned length          |    2582278     |    2385761     |
| NGA50                         |     29113      |     23522      |
| LGA50                         |       27       |       34       |
| # misassemblies               |      188       |       65       |
| Misassembled contigs length   |    2763567     |    1873016     |
| # mismatches per 100 kbp      |     391.89     |     361.76     |
| # indels per 100 kbp          |     18.77      |     14.18      |
| # N's per 100 kbp             |       0        |       0        |
| # contigs                     |       9        |      203       |
| Largest contig                |    2763567     |     114283     |
| Total length                  |    3135573     |    2928787     |
| Total length (>= 1000 bp)     |    3135573     |    2903953     |
| Total length (>= 10000 bp)    |    3135573     |    2527261     |
| Total length (>= 50000 bp)    |    2979568     |    1407167     |

Ee can perform a brief analysis of the results obtained from the CANU and SPADES genome assembly methods. Here are some key observations:

* **Genome Fraction**: CANU achieved a genome fraction of 85.21%, while SPADES achieved a slightly lower value of 81.635%. This indicates that CANU produced a higher coverage of the genome compared to SPADES.
* **Misassemblies**: The number of misassemblies indicates the presence of structural errors or rearrangements in the assembly. CANU reported 188 misassemblies, while SPADES had 65 misassemblies. This suggests that SPADES had a lower number of structural errors in the assembly compared to CANU.
* **Contig Statistics**: CANU produced a smaller number of contigs (9) compared to SPADES (203). Additionally, CANU generated a single contig with the largest size of 2,763,567 base pairs, while SPADES had a largest contig size of 114,283 base pairs. This suggests that CANU produced a more contiguous assembly with fewer contigs and larger contig sizes.


The Genome Fraction, which was higher in the CANU assembly, suggests that CANU was able to capture a larger portion of the organism's genomic information. This could potentially lead to a more comprehensive understanding of the organism's genetic makeup, including the identification of more genes and genomic features.

## Assembly Evaluation with MUMmer

A MUMmerplot is a graphical representation of synteny, or the conservation of blocks of order within two sets of chromosomes that are being compared. 
The lines or dots that form a diagonal from the bottom left to the top right of the plot represent regions of the genome that are conserved between the two species being compared. The length and density of these lines can give you an idea of how much of the genome is conserved. Any lines or dots that deviate from the main diagonal represent genomic rearrangements.


![canu_assembly_mummerplot](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/20e0fe59-0ce7-4660-9ecd-9243afa202f0)


<br />
<br />


# 4. Structural and Functional Annotation with Prokka

| Organism                          | Enterococcus species strain |
|-----------------------------------|-----------------------------|
| Contigs                           | 9                           |
| Bases                             | 3,135,573                   |
| CDS                               | 3,118                       |
| rRNA                              | 18                          |
| tRNA                              | 70                          |
| tmRNA                             | 1                           |



| Index | Contig ID      | End Position |
| ----- | -------------- | ------------ |
| 1     | tig00000001    | 2763567      |
| 2     | tig00000002    | 216001       |
| 3     | tig00000003    | 28874        |
| 4     | tig00000004    | 14735        |
| 5     | tig00000005    | 40014        |
| 6     | tig00000006    | 15016        |
| 7     | tig00000007    | 16045        |
| 8     | tig00000008    | 24837        |
| 9     | tig00000009    | 16484        |



<br />
<br />

# 7. Expression Analysis with DESeq2


## Top 5 Genes

| Gene |      ID          | baseMean          | log2FoldChange    | lfcSE             |
| ------- | -------------- | ----------------- | ----------------- | ----------------- |
|hypothetical protein| EFEADKAH_00044 | 6624.9896082817   | -2.33201132324496 | 0.0587728113117629 |
| yfiY | EFEADKAH_00096 | 7663.66677434536  | -3.84092202751619 | 0.0610938892068033 |
| argS | EFEADKAH_00119 | 122604.928707169  | -3.09210199857637 | 0.0546852634244515 |
|rpsB | EFEADKAH_00124 | 56925.6006322234  | 2.80052597021614  | 0.0589248981976666 |
| xpkA_1| EFEADKAH_00140 | 4867.05710330391  | -2.59579662370273 | 0.0659328451018512 |



![histogram](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/45d9d9e1-6b82-4afc-9817-d12c5bdb7436)
![MAplot](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/0cac3f9d-7db7-4bdb-b6df-92c5d39b001b)
![heatmap](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/25525a61-8270-4558-88d0-381518921252)


