# 1. Preprocessing

##  Pre-Trimming and Post-Trimming Quality Control 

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

## Assembly Evaluation with MUMmer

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



