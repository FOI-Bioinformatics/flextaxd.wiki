(This walkthrough is work in progress and is not yet fully described or thoroughly tested)

In this walkthrough we will show two ways of creating a Kraken2 16S database with FlexTaxD.

# 1 - Setup
## 1.1 - Environments

We will first setup a self-contained conda environment with flextaxd installed:

```
conda create -n flextaxd flextaxd 
```

(For user new to conda please see the [conda guide])

For this walkthrough we will also install [ncbi-genome-download] and [Kraken 2] - the read classifier we will use in this example. Please note that you can also use for example KrakenUniq or Ganon.


```
# Remember to activate the flextaxd environment
conda activate flextaxd
​
# Install a read classifier (here, Kraken 2 is used)
conda install kraken2
```
## 1.2 Fetch source files from https://zenodo.org/record/4409439
_Ali Alishum. (2021). DADA2 formatted 16S rRNA gene sequences for both bacteria & archaea (Version Version 4.1) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.4409439_
```
16S database files
wget https://zenodo.org/record/4409439/files/GTDB_arc_bact_taxo.txt
wget https://zenodo.org/record/4409439/files/GTDB_bac120_arc122_ssu_r95_Species.fa.gz

GTDB source directly
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/ar122_taxonomy.tsv
```

## 1.3 Prepare genomes

### version 1 for zedodo source
```awk '/^>/ {close(F) ; F = substr($1,2,length($1)-1)".fasta"} {print >> F}' GTDB_bac120_arc122_ssu_r95_Species.fa```

### version 2 for GTDB source directly 
The GTDB_bac120_arc122_ssu_r95_Species_GTDB.fa file was modified changing GB_GCF_00000000_1 "_[1-5]" to GCF_00000000.1  .[1-5] as this is the standard format from Genbank/Refseq and GTDB. The command below also removes the "GB_" and or "RS_" from the output. 
```
sed -i 's/_1 /.1 /g' GTDB_bac120_arc122_ssu_r95_Species_GTDB.fa
Then for 2-5

awk '/^>/ {close(F) ; F = substr($1,5,length($1)-1)".fasta"} {print >> F}' GTDB_bac120_arc122_ssu_r95_Species_GTDB.fa
```

Thanks to @HitMonk for the awk commands preparing the 16S datafile for FlexTaxD


## 1.4 Two ways of creating your Kraken2 16S database with FlexTaxD

### 2.1 Process version 1

prepare files
```
awk -F'(' '{print $1}' GTDB_arc_bact_taxo.txt | awk '{print $2"_"$3}' > GTDB_arc_bact_taxo_tree.txt
sed -i 's/Bacteria/root;Bacteria/g' GTDB_arc_bact_taxo_tree.txt
sed -i 's/Archaea/root;Archaea/g' GTDB_arc_bact_taxo_tree.txt
```

Make unique tree
```
cat GTDB_arc_bact_taxo_tree.txt | sort | uniq > GTDB_arc_bact_taxo_tree_unique.txt
```

### Run flextaxd

Create flextaxd taxonomy database
```
flextaxd -db 16S_database.db -tf GTDB_arc_bact_taxo_tree_unique.txt -tt CanSNPer --genomeid2taxid g2id.txt --dump --dbprogram kraken2 -o taxonomy --verbose --logs logs/zenodo
```

Create kraken database
```
flextaxd-create -db 16S_database.db --create_db --db_name GTDB_arc_bact_taxo_krakendb --genomes_path GBRS_genomes --dbprogram kraken2 -o taxonomy --verbose --processes 40
```

### 3.1 Process version 2
(Create file with base roots (Unless NCBI is used as source)
```base_tree.txt
parent  child   rank
root    cellular_organism       no rank
cellular_organism       Archaea domain
cellular_organism       Bacteria        domain
```


### Create FlexTaxD databases
```
flextaxd -db base.db -tf base_tree.txt --verbose --logs logs/GTDB
flextaxd -db bac120.db -tf bac120_taxonomy.tsv -tt QIIME --verbose --logs logs/GTDB
flextaxd -db ar122.db -tf ar122_taxonomy.tsv -tt QIIME --verbose --logs logs/GTDB
cp base.db GTDB_16S_database.db
```



### Merge databases 
```
flextaxd -db GTDB_16S_database.db -md bac120.db --parent "Bacteria" --verbose --logs logs/GTDB
flextaxd -db GTDB_16S_database.db -md ar122.db --parent "Archaea" --verbose --logs logs/GTDB
```

### Dump database
```
flextaxd -db GTDB_16S_database.db --dump -o taxonomy --dbprogram kraken2 --verbose --logs logs/GTDB
flextaxd-create -db GTDB_16S_database.db --create_db --db_name GTDB_orig_krakendb --genomes_path genomes --dbprogram kraken2 -o taxonomy --verbose
```