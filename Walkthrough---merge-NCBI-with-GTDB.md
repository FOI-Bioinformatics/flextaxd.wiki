In this walkthrough we demonstrate how to exchange the Bacteria and Archaea branches of the NCBI taxonomy with the [GTDB] taxonomy. Additionally, we will use FlexTaxD to build a read classifier database based on this edited taxonomy.

# 1 - Setup

## 1.1 - Environments

We will first setup a self-contained conda environment with flextaxd installed:

```
conda create -n flextaxd flextaxd 
```

(For user new to conda please see the [conda guide](https://bioconda.github.io/user/install.html) )

For this walkthrough we will also install [ncbi-genome-download] and [Kraken 2] - the read classifier we will use in this example. Please note that you can also use for example KrakenUniq or Ganon.


```
# Remember to activate the flextaxd environment
conda activate flextaxd
​
# Install the tool for downloading reference sequences
conda install ncbi-genome-download
​
# Install a read classifier (here, Kraken 2 is used)
conda install kraken2
```

## 1.2 - Download reference sequences
​
In this example, we download a __lot__ of reference sequences. The final Kraken 2 database will **require around 500 GB** to build using these references. Consider choosing only a subset of the references if you don't have access to that amount of RAM, for example only archaea, bacteria, viral, and protozoa. This will also save you a lot of time.

Download complete genomes from NCBI refseq/genbank
```
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq archaea -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq bacteria -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq fungi -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq invertebrate -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq plant -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq protozoa -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq vertebrate_mammalian -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq vertebrate_other -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq viral -H
#ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq metagenomes -H  (unsupported in refseq, not included in example)
```

* From ftp://ftp.ncbi.nih.gov/pub/taxonomy
    * NCBI taxonomy names.dmp, nodes.dmp
    * nucl_gb accession2taxid
* From https://gtdb.ecogenomic.org/downloads
    * GTDB bac120_taxonomy
    * GTDB ar122_taxonomy

```
mkdir source/ncbi
cd source/ncbi
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz

mkdir source/gtdb
cd source/gtdb
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/ar122_taxonomy.tsv

unzip taxdmp.zip
```

# 2 Create FlexTaxD databases 
Using NCBI taxonomy as base start with creating the base taxonomy
NCBI - All
GTDB - Archaea
GTDB - Bacteria

## 2.1 Create the NCBI database with downloaded genomes
* OBS if server memory is limited (less than 500+GB) download a subselection of genes or for example represenative genes/genomes from GTDB
https://data.ace.uq.edu.au/public/gtdb/data/releases/release95/95.0/

*A function to do this automatically is under implementation as of 2020-11-12

As the nucl_gb accession file only contain chr/cont/scaffold - id to taxid, the script must match annotations to a local file (hence the nessesity to download genomes first)
```
## Step back to your project folder
cd ../../  
## Run flextaxd using NCBI nodes.dmp and names.dmp as source for taxonomy
flextaxd -db databases/NCBI_taxonomy_20201014.db -tf source/ncbi/nodes.dmp -tt NCBI --genomeid2taxid source/ncbi/nucl_gb.accession2taxid.gz --verbose --log NCBI_GTDB_merge_log --genomes_path ncbi/2020-10-13/complete-chromosome/refseq/
```

## Recommended

create a copy of the NCBI database for downstream work (as the database will be changed)
``` 
cp NCBI_taxonomy_20201014.db NCBI_GTDB_merge.db
```
alternatively use mv if no backup is required

## 2.2 Create GTDB flextaxd-databases - for later merging with the NCBI database.
```
flextaxd -db databases/bac120_gtdb.db -tf source/gtdb/bac120_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge_log
flextaxd -db databases/ar122_gtdb.db -tf source/gtdb/ar122_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge_log
```

## 2.3 This step is recommended because GTDB has renamed and moved nodes which may otherwise result in either nodes with no connections or duplicated parents
```
flextaxd -db NCBI_GTDB_merge.db --clean_database --verbose --log NCBI_GTDB_merge_log 
```

If database has no annotations add "--taxonomy_type NCBI" to keep top level nodes to be able to merge for example Archaea and or Virus at a later stage without having to add the node.


## 3 Replace Bacteria and Archaea nodes with GTDB (flextaxd)-databases
```
## Observe that --replace is nessesary in all cases where downstream nodes doesn´t match up perfectly!
flextaxd -db NCBI_GTDB_merge.db -md databases/ar122_gtdb.db --parent Archaea --replace --verbose --logs NCBI_GTDB_merge_log
flextaxd -db NCBI_GTDB_merge.db -md databases/bac120_gtdb.db --parent Bacteria --replace --verbose --logs NCBI_GTDB_merge_log
```

## *Optional step - 3.1 Add in specifications for species of interest
```
flextaxd -db NCBI_GTDB_FT_merge.db -md databases/francisella.db --parent Francisellceae --replace --verbose --logs NCBI_GTDB_merge_log
``` 

### 4. Export taxonomy to NCBI format
```
flextaxd -db NCBI_GTDB_FT_merge.db -o taxonomy --dump
```

# Optional, build classification database with Kraken2/Ganon

### 4.1 Create kraken2 database
### * OBS if RAM is limited on your server limit the number of input genomes 
(The final kraken2 database of all ncbi complete and chromosome sequences plus all annotated GTDB genomes will require near 500GB of memory)

### 4.2 * Optional Download additional GTDB genomes not in genome_path
GTDB contains many genomes that are not complete nor in the refseq database, therefore there is an option to download annotated genomes with no reference in the given genome_path. Files will be downloaded to genome_path/downloads
```
flextaxd-create -db NCBI_GTDB_FT_merge.db --genomes_path genomes/ --download -p 50 --verbose --log download_logs
```

### 4.3 Export taxonomy files for kraken2 database build
```
flextaxd -db NCBI_GTDB_FT_merge.db -o taxonomy --dbprogram kraken2 --dump
```

### 4.4 Create a kraken2 database using flextax-create
```
flextaxd-create -db NCBI_GTDB_FT_merge.db -o taxonomy --genomes_path genomes/ -p 60 --verbose --log build_kraken_logs --create_db --db_name NCBI_GTDB_FT_merge_krakendb --dbprogram kraken2
``` 
### 5. Create a ganon database using flextax-create
```
flextaxd -db NCBI_GTDB_FT_merge.db -o taxonomy --dbprogram ganon --dump

flextaxd-create -db NCBI_GTDB_FT_merge.db -o taxonomy --genomes_path genomes/ -p 60 --verbose --log build_kraken_logs --create_db --db_name NCBI_GTDB_FT_merge_krakendb --dbprogram ganon
```