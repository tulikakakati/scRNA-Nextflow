# scRNA-Nextflow-Pipeline

A reproducible **Nextflow pipeline** for processing **single-cell RNA-seq (scRNA-seq)** data on any HPC cluster.  
This repository is designed as a **learning and practical resource** for researchers who want to run scalable, containerized scRNA-seq analysis with **Nextflow + Singularity/Apptainer**.

## ✨ Features
- Portable across **any HPC cluster** (Slurm, PBS, LSF examples included)
- Supports **FASTQ preprocessing, QC, and pipeline execution**
- Containerized with **Singularity/Apptainer** for reproducibility
- Example **samplesheet (`samples.csv`)** and parameters included
- Educational — step-by-step instructions for beginners

## 🚀 Quick Start
```bash
# Clone repo
git clone https://github.com/<your-username>/scRNA-Nextflow-Pipeline.git
cd scRNA-Nextflow-Pipeline

# Create Nextflow environment
micromamba create --name nextflow_env -c bioconda nextflow
micromamba activate nextflow_env

# Run example pipeline
nextflow run pipeline/main.nf -profile singularity -params-file config/runParams.yml
