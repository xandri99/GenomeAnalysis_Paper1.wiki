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

## Synteny with MUMmer

A MUMmerplot is a graphical representation of synteny, or the conservation of blocks of order within two sets of chromosomes that are being compared. 
The lines or dots that form a diagonal from the bottom left to the top right of the plot represent regions of the genome that are conserved between the two species being compared. The length and density of these lines can give an idea of how much of the genome is conserved. Any lines or dots that deviate from the main diagonal represent genomic rearrangements.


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

# 7. Expression Analysis



## Top 20 Genes


Table with the top 20 genes with the highest log2FoldChange. 3 of this top genes have been annotated as hypothetical proteins.


| Index | ID             | baseMean    | log2FoldChange | lfcSE          | stat         | pvalue         | padj             | Gene        | Gene Product                               |
|-------|----------------|-------------|----------------|----------------|--------------|----------------|------------------|-------------|--------------------------------------------|
| 1     | EFEADKAH_00588 | 9239.81256  | -9.54317279    | 0.173280977    | -55.0734013  | 0              | 0                | purS        | Phosphoribosylformylglycinamidine synthase subunit PurS |
| 2     | EFEADKAH_00587 | 35774.25671 | -9.18217937    | 0.470474202    | -19.5168605  | 7.8942302e-85  | 3.7977648e-84    | purQ        | Phosphoribosylformylglycinamidine synthase subunit PurQ |
| 3     | EFEADKAH_00589 | 37634.01975 | -9.02175404    | 0.391965032    | -23.0167318  | 3.1695578e-117 | 1.9494069e-116   | purC        | Phosphoribosylaminoimidazole-succinocarboxamide synthase |
| 4     | EFEADKAH_00586 | 110992.6824 | -8.95104646    | 0.445166917    | -20.1071691  | 6.3866376e-90  | 3.2049694e-89    | purL        | Phosphoribosylformylglycinamidine synthase subunit PurL |
| 5     | EFEADKAH_00585 | 51826.23057 | -8.83557518    | 0.345998931    | -25.5364233  | 7.7707769e-144 | 5.5721258e-143   | purF        | Amidophosphoribosyltransferase              |
| 6     | EFEADKAH_00584 | 45692.71385 | -8.43969982    | 0.254574739    | -33.1521496  | 5.2734674e-241 | 6.2824852e-240   | purM        | Phosphoribosylformylglycinamidine cyclo-ligase |
| 7     | EFEADKAH_00582 | 66359.4666  | -8.36790126    | 0.294896239    | -28.3757477  | 4.0287988e-177 | 3.5132984e-176   | purH        | Bifunctional purine biosynthesis protein PurH |
| 8     | EFEADKAH_00581 | 74084.25611 | -8.26160989    | 0.275924118    | -29.9416011  | 5.6597019e-197 | 5.5068354e-196   | purD        | Phosphoribosylamine--glycine ligase           |
| 9     | EFEADKAH_00583 | 16485.92399 | -8.21193647    | 0.288380248    | -28.4760712  | 2.3180992e-178 | 2.0332082e-177   | purN        | Phosphoribosylglycinamide formyltransferase   |
| 10    | EFEADKAH_00528 | 28098.14441 | -7.78278839    | 0.093187596    | -83.5174281  | 0              | 0                | - | hypothetical protein|
| 11    | EFEADKAH_00313 | 7252.74784  | -7.57164935    | 0.122287526    | -61.9167761  | 0              | 0                | gspA_1      | General stress protein A                    |
| 12    | EFEADKAH_00310 | 7549.0671   | -7.54921572    | 0.110931744    | -68.0527992  | 0              | 0                | gspA_1      | General stress protein A                    |
| 13    | EFEADKAH_02156 | 7297.95726  | -7.49418055    | 0.22997356     | -32.5871398  | 6.2391043e-233 | 7.3176471e-232   | celB        | PTS system cellobiose-specific EIIC component |
| 14    | EFEADKAH_00311 | 4994.79368  | -7.42217716    | 0.127391425    | -58.2627689  | 0              | 0                | gspA_2      | General stress protein A                    |
| 15    | EFEADKAH_02307 | 147448.4692 | -7.34183088    | 0.091014959    | -80.6662     | 0              | 0                | dppE        | Dipeptide-binding protein DppE              |
| 16    | EFEADKAH_00314 | 20017.99263 | -7.33296132    | 0.20594496     | -35.6064131  | 1.1147592e-277 | 1.5544983e-276   | yghA        | putative oxidoreductase YghA                 |
| 17    | EFEADKAH_02309 | 13785.4676  | -7.19212335    | 0.087267112    | -82.4150493  | 0              | 0                | oppB        | Oligopeptide transport system permease protein OppB |
| 18    | EFEADKAH_00663 | 7804.76964  | -6.99930094    | 0.104482618    | -66.990099   | 0              | 0                | folT_1      | Folate transporter FolT                     |
| 19    | EFEADKAH_02207 | 67.00543    | -6.72842591    | 0.755978158    | -8.90029141  | 5.5700253e-19  | 1.2169600e-18    | - | hypothetical protein|
| 20    | EFEADKAH_00939 | 316.98394   | -6.72167153    | 0.354720328    | -18.9492144  | 4.4822497e-80  | 2.0930999e-79    | - | hypothetical protein|

<br />

All this 20 listed genes are up-regulated in the bacteria that grow in the serum, as it can be observed in this heat-map. If we study the heat-map, we can see that 46 of the 50 included genes are up-regulated, and only 4 are down-regulated.
<br />


|Heat Map                                                                                     | MA plot                      |
| ---------------------------------------------------------------- | -------------------------------------------------------------- |
| ![heatmap](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/edceb310-4295-4042-a091-a908f6292c1c) | ![MAplot](https://github.com/xandri99/GenomeAnalysis_Paper1/assets/65783989/0cac3f9d-7db7-4bdb-b6df-92c5d39b001b) |



<br />

In the paper it is mentioned that "We identified 37 genes that significantly contributed to growth of E745 in human serum (Fig. 3 and Additional
file 8): twenty-nine genes were located on the chromosome and eight genes were present on plasmids." We can not comment on the location, since the plasmid analysis was not perfomed in this project, but we can say that 





