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




## 1.3. Post-Trimming Quality Control 
