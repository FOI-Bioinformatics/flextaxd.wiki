# Reqirements
Python >=3.6
ncbi-genome-download

# Installation

## Using conda

Install mamba in your base conda environment. 
```
conda install mamba -n base -c conda-forge
```

We will then use mamba to create a self-contained conda environment with flextaxd, kraken2 and ncbi-genome-download:

```
mamba create -c conda-forge -c bioconda -n flextaxd flextaxd kraken2 ncbi-genome-download
```

(For user new to conda please see the [conda guide])

## From source

```
## Manual install python - download git release https://github.com/FOI-Bioinformatics/flextaxd and run
python setup.py install
```