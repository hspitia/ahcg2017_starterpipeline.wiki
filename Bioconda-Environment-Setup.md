## Introduction

The simplest way to deploy an environment with all of the requirements to execute the pipeline as a user with no root privileges is through bioconda. Here you will be guided to an installation and configuration of a bioconda environment with the bioinformatic required tools for the pipeline.

## Bioconda installation

### Installing Anaconda

```{sh}
# Go to home directory
cd ~
# Get the Anaconda Python distribution installer
wget https://repo.continuum.io/archive/Anaconda3-5.0.1-Linux-x86_64.sh
# Execute the installer and follow the instructions
bash Anaconda3-4.4.0-Linux-x86_64.sh
```
### Adding bioconda channels

```{sh}
. .bashrc
conda config --add channels r
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
```

## Installing required packages

```{sh}
conda install -y samtools trimmomatic bowtie2 picard control-freec openjdk r-gplots r-ggplot2 r-gsalib r-reshape gatk
```

### Installing GATK

Due to licensing policies, it is not enough to install GATK using `conda install`. GATK ditribution files must be downloaded and registered into the bioconda environment.

```{sh}
# Get GATK latest version package
wget "https://software.broadinstitute.org/gatk/download/auth?package=GATK" -O GenomeAnalysisTK-3.8-0.tar.bz2
# Uncompress GATK package
tar xvf GenomeAnalysisTK-3.8-0.tar.bz2
# Register GATK into bioconda environment
gatk-register ~/GenomeAnalysisTK-3.8-0-ge9d806836/GenomeAnalysisTK.jar
# Remove GATK installer files
rm -fr ~/GenomeAnalysisTK-3.8-0-ge9d806836 GenomeAnalysisTK-3.8-0.tar.bz2
```



```{sh}
cd ~
wget https://repo.continuum.io/archive/Anaconda3-5.0.1-Linux-x86_64.sh
bash Anaconda3-4.4.0-Linux-x86_64.sh
. .bashrc
conda config --add channels r
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
conda install -y samtools trimmomatic bowtie2 picard control-freec openjdk r-gplots r-ggplot2 r-gsalib r-reshape gatk
wget "https://software.broadinstitute.org/gatk/download/auth?package=GATK" -O GenomeAnalysisTK-3.8-0.tar.bz2
tar xvf GenomeAnalysisTK-3.8-0.tar.bz2
gatk-register ~/GenomeAnalysisTK-3.8-0-ge9d806836/GenomeAnalysisTK.jar
rm -fr ~/GenomeAnalysisTK-3.8-0-ge9d806836 GenomeAnalysisTK-3.8-0.tar.bz2
```