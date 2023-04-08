# 1. Preprocessing

## 1.1. Pre-Trimming Quality Control 
Run the Bash file `qualityControlPre_bash.sh`. The bash command is 
```bash
#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J QC_pre_job
#SBATCH -o QC_pre_job.log
#SBATCH --mail-type=ALL
#SBATCH --mail-user bernat.xandri@gmail.com


# Variables
INPUT_DIR="/domus/h1/xandri/GenomeAnalysis_Paper1/data/raw_data/genomics_data/Illumina"
OUTPUT_DIR="/domus/h1/xandri/GenomeAnalysis_Paper1/working_directory/qualityControl_preTrimm/results_QCpre"


# Load modules
module load bioinfo-tools
module load FastQC


# Your commands
fastqc -o ${OUTPUT_DIR} ${INPUT_DIR}/*
```


## 1.2. Trimming
Run the Bash file `trimm_bash.sh`. The bash command is 
```bash
#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J trim_job
#SBATCH -o trim_job.log
#SBATCH --mail-type=ALL
#SBATCH --mail-user bernat.xandri@gmail.com


# Variables
INPUT_DIR="/domus/h1/xandri/GenomeAnalysis_Paper1/data/raw_data/genomics_data/Illumina"
OUTPUT_DIR="/domus/h1/xandri/GenomeAnalysis_Paper1/working_directory/trimmomatic_work/results_trimm"




# Load modules
module load bioinfo-tools
module load trimmomatic/0.39
which trimmomatic



# Commands
trimmomatic PE -threads 2 ${INPUT_DIR}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ${INPUT_DIR}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
                          ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_1U_clean.fq.gz \
                          ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz ${OUTPUT_DIR}/E745-1.L500_SZAXPI015146-56_2U_clean.fq.gz \
                          ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:30
```


## 1.3. Post-Trimming Quality Control 

The same as in 1.1., but the input now is the trimmed data.