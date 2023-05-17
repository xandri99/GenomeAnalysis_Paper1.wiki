This guide offers a step-by-step walkthrough of the software instructions employed in this Genome Analysis project.
<br />

# 1. Preprocessing

## 1.1. Pre-Trimming Quality Control 
FastQC is the tool of choice for the initial quality control. It provides a quick and easy way to check raw sequence data from high throughput sequencing pipelines, helping us identify potential issues before further analysis.

The code used to perform this task can be found in the bash file [`qualityControlPre_bash.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/01_preprocessing/QCpost_bash.sh). The command used is:

```bash
fastqc -o ${OUTPUT_DIR} ${INPUT_DIR}/*
```

<br />

## 1.2. Trimming
We use Trimmomatic for trimming tasks. It's a flexible tool that works with Illumina paired-end and single-ended data, allowing us to specify trimming steps and parameters via the command line.

The code used to perform this task can be found in the bash file [`trimm_bash.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/01_preprocessing/trimm_bash.sh). The command used is:

```bash
trimmomatic PE -threads 2 ${INPUT_DIR}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ${INPUT_DIR}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
                          ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_1U_clean.fq.gz \
                          ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_2U_clean.fq.gz \
                          ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:30
```

<br />

## 1.3. Post-Trimming Quality Control 
After trimming with Trimmomatic, we run another round of quality control on the trimmed data, again using FastQC. The same as in 1.1., but the input now is the trimmed data, after getting trimmed by trimmomatic.




<br />
<br />

# 2. Genome Assembly
Genome assembly is the process of aligning and merging DNA fragments to reconstruct the original sequence. This is necessary because DNA sequencing technology can only read small pieces of DNA at a time.

## 2.1. Genome Assembly with Canu

CANU is a tool for assembling long reads from PacBio or Oxford Nanopore, which typically have higher error rates than short reads from Illumina.

The code used to perform this task can be found in the bash file [`Canu_bash.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/02_genome_assembly/Canu_bash.sh). The command used is:

```bash
canu -p pacbio -d ${OUTPUT_DIR} genomeSize=3.0m useGrid=true gridOptions="-A uppmax2023-2-8 -t 05:00:00" -pacbio-raw ${INPUT_DATA}/*.subreads.fastq.gz &>> mylogcanu

```

<br />

## 2.2. Genome Assembly with Spades _—EXTRA—_

SPAdes is a genome assembly algorithm which was designed for single cell and multi-cells bacterial data sets. Therefore, it might not be suitable for large genomes projects.
SPAdes works with Ion Torrent, PacBio, Oxford Nanopore, and Illumina paired-end, mate-pairs and single reads.

The code used to perform this task can be found in the bash file [`Spades_Illumina_Nanopore_bash.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/02_genome_assembly/Spades_Illumina_Nanopore_bash.sh). The command used is:

```bash
spades.py --threads 2 --pe1-1 ${INPUT_DATA}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz --pe1-2 ${INPUT_DATA}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
          --nanopore ${NANO_DATA}/E745_all.fasta.gz -o ${OUTPUT_DIR}
```

<br />
<br />

# 3. Assembly Quality Evaluation

## 3.1. Assembly Evaluation with Quast
QUAST evaluates genome/metagenome assemblies by computing various metrics. 

The code used to perform this task can be found in the bash file [`quast_canu_ae.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/03_assembly_evaluation/quast_canu_ae.sh). The command used is:

```bash
quast.py ${INPUT_DATA} -r ${REFERENCE_GENOME} -o ${OUTPUT_DIR} 

```

For Spades assembly, the code used to perform this task can be found in the bash file [`quast_spades_ae.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/03_assembly_evaluation/quast_spades_ae.sh). The command used is:

```bash
quast.py ${INPUT_DATA} -r ${REFERENCE_GENOME} -o ${OUTPUT_DIR} 

```

<br />

## 3.2. Assembly Evaluation with MUMmer _—EXTRA—_
MUMmer is an open source software package for the rapid alignment of very large DNA and amino acid sequences. 

The code used to perform this task can be found in the bash file [`mummerplot_canu_ae.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/03_assembly_evaluation/mummerplot_canu_ae.sh). The command used is:

```bash
mummer -mum -b ${REFERENCE_GENOME} ${INPUT_DATA} > ${OUTPUT_DIR}/canu_assembly.mum
mummerplot -Q ${INPUT_DATA} -t png -p ${OUTPUT_DIR}/canu_assembly_mummerplot  ${OUTPUT_DIR}/canu_assembly.mum
```

<br />

## 3.3. Assembly Evaluation with BCFtools _—EXTRA—_
BCFtools is a set of utilities that we use to manipulate variant calls in the Variant Call Format (VCF) and its binary counterpart BCF.

The code used to perform this task can be found in the bash file [`bcftools_canu_ae.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/03_assembly_evaluation/bcftools_canu_ae.sh). The command used is:

```bash

```

<br />
<br />

# 4. Structural and Functional Annotation with Prokka

Prokka is a software tool we use to rapidly annotate bacterial, archaeal, and viral genomes, producing standards-compliant output files.

The code used to perform this task can be found in the bash file [`prokka_canu_annotation.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/04_annotation/prokka_canu_annotation.sh). The command used is:

```bash
prokka --genus Enterococcus ${INPUT_DATA} --outdir ${OUTPUT_DIR}
```



<br />
<br />

# 5. RNA-Seq reads alignment against the assembled genome with BWA

BWA is a software package we use for mapping low-divergent sequences against a large reference genome. It consists of three algorithms: BWA-backtrack, BWA-SW, and BWA-MEM.

The code used to perform this task can be found in the bash file [`bwa_canu_aligner_automatic.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/05_aligner/bwa_canu_aligner_automatic.sh). In this case, an automatic sbatch submitter was implemented to automatize the job, but the command used from BWA and samtools was:

```bash
bwa mem ${REFERENCE_DATA} ${READ1} ${READ2} | samtools view -b | samtools sort -o ${OUTPUT_DIR}/trim_paired_${file}_aligned.bam
samtools index ${OUTPUT_DIR}/trim_paired_${file}_aligned.bam
```



<br />
<br />

# 6. Comparative Genomics with HTSeq

HTSeq is a tool we use for the analysis of high-throughput sequencing data.


The code used to perform this task can be found in the bash file [`htseq_canu_comparative_automatic.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/06_comparative_genomics/htseq_canu_comparative_automatic.sh). In this case, an automatic sbatch submitter was implemented to automatize the job, but the command used from HTSeq was:

```bash
htseq-count --format=bam --i=locus_tag --type=CDS ${BAM_FILE} ${GFF_FILE} > ${OUTPUT}

```





<br />
<br />

# 7. Expression Analysis with DESeq2

DESeq2 is used for differential gene expression analysis based on the negative binomial distribution. We use R to implement a script that also provides all necessary plots.

The code used to perform this task can be found in the bash file [`htseq_canu_comparative_automatic.sh`](https://github.com/xandri99/GenomeAnalysis_Paper1/blob/main/code/06_comparative_genomics/htseq_canu_comparative_automatic.sh). In this case, we used R to implement a script that could also provide all necessary plots.


