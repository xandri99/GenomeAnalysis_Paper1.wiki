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


# 2. Assembly Quality Evaluation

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

## 3. Synteny with MUMmer

A MUMmerplot is a graphical representation of synteny, or the conservation of blocks of order within two sets of chromosomes that are being compared. 
The lines or dots that form a diagonal from the bottom left to the top right of the plot represent regions of the genome that are conserved between the two sequences being compared, in our case the assembly vs. the reference genome from NCBI. 
The length and density of these lines can give an idea of how much of the genome is conserved. Any lines or dots that deviate from the main diagonal represent genomic rearrangements. We can observe 4 very clear diagonals, 2 blue that represent inverse matches, and two red that represent forward aligned regions. 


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

# 5. Expression Analysis

The top 5 both down-regulated and up-regulated can be observed in the following tables:

## Top 5 up-regulated Genes

The top 5 up-regulated genes are involved in purine biosynthesis. The up-regulation of these genes suggests that the bacterium has an increased need for purine bases when growing in human serum, potentially due to the need for rapid replication or repair of DNA.


| Index | ID             | baseMean    | log2FoldChange | lfcSE          | stat         | pvalue         | padj             | Gene        | Gene Product                               |
|-------|----------------|-------------|----------------|----------------|--------------|----------------|------------------|-------------|--------------------------------------------|
| 1     | EFEADKAH_00588 | 9239.81256  | 9.54317279    | 0.173280977    | -55.0734013  | 0              | 0                | purS        | Phosphoribosylformylglycinamidine synthase subunit PurS |
| 2     | EFEADKAH_00587 | 35774.25671 | 9.18217937    | 0.470474202    | -19.5168605  | 7.8942302e-85  | 3.7977648e-84    | purQ        | Phosphoribosylformylglycinamidine synthase subunit PurQ |
| 3     | EFEADKAH_00589 | 37634.01975 | 9.02175404    | 0.391965032    | -23.0167318  | 3.1695578e-117 | 1.9494069e-116   | purC        | Phosphoribosylaminoimidazole-succinocarboxamide synthase |
| 4     | EFEADKAH_00586 | 110992.6824 | 8.95104646    | 0.445166917    | -20.1071691  | 6.3866376e-90  | 3.2049694e-89    | purL        | Phosphoribosylformylglycinamidine synthase subunit PurL |
| 5     | EFEADKAH_00585 | 51826.23057 | 8.83557518    | 0.345998931    | -25.5364233  | 7.7707769e-144 | 5.5721258e-143   | purF        | Amidophosphoribosyltransferase              |


## Top 5 down-regulated Genes
The top down-regulated genes appear to be involved in lactose metabolism and fatty acid synthesis. The down-regulation of these genes may indicate that these metabolic pathways are less crucial for the bacterium's survival in human serum.


| Index | ID             | baseMean    | log2FoldChange | lfcSE          | stat         | pvalue         | padj             | Gene        | Gene Product                               |
|-------|----------------|-------------|----------------|----------------|--------------|----------------|------------------|-------------|--------------------------------------------|
| EFEADKAH_01857   | 1652.86737328  | -6.19600818 | 0.158104215  | 39.1893926703  |       0      |lacS|Lactose permease|
| EFEADKAH_00193   | 18080.6176181  | -6.07017405 | 0.101018557  | 60.0896929271  |       0      |lacC_1|Tagatose-6-phosphate kinase|
| EFEADKAH_00839   | 28371.5583428  | -5.71050427 | 0.0873961558 | 65.3404513912  |       0      |acpA|Acyl carrier protein|
| EFEADKAH_00838   | 34568.3384612  | -5.67717732 | 0.0728777146 | 77.9000460012  |       0      |fabD|Malonyl CoA-acyl carrier protein transacylase|
| EFEADKAH_01343   | 4.81878453     | -5.62729288 | 1.4813415956 | 3.79878138535 | 0.0001454093 |-|hypothetical protein|



<br />

As it can be observed in this heat-map, 46 of the 50 included top genes are up-regulated, and only 4 are down-regulated.
<br />


|Heat Map                                                                                     | MA plot                      |
| ---------------------------------------------------------------- | -------------------------------------------------------------- |
| ![heatmap](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/edceb310-4295-4042-a091-a908f6292c1c) | ![MAplot](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/0cac3f9d-7db7-4bdb-b6df-92c5d39b001b) |



<br />

In the paper it is mentioned that "We identified 37 genes that significantly contributed to growth of E745 in human serum (Fig. 3 and Additional
file 8): twenty-nine genes were located on the chromosome and eight genes were present on plasmids." We can not comment on the location, since the plasmid analysis was not perfomed in this project, but we can say that 

<br />
<br />



# 6. Conclusion
The main goal of this project was to replicate and try to achieve the same results as in the presented paper, and study the gene expression in Enterococcus faecium, a bacterium that can cause bloodstream infections in hospital patients, to identify genes that are differentially expressed when the bacterium is grown in human serum as compared to rich medium.


The original paper's conclusions agree with the results displayed and commented on section 7. In the paper it is reported to have found that genes involved in carbohydrate metabolism and nucleotide biosynthesis are essential for the bacterium's growth in human serum, and that mutants lacking certain of these genes showed impaired growth and virulence.
They also found that a gene cluster with a role in purine biosynthesis was among the most up-regulated genes in E. faecium E745 upon growth in serum, which aligns with our results, where the top 5 up-regulated genes are involved in purine biosynthesis.

Therefore, we can conclude that our replication of the paper was successful.

