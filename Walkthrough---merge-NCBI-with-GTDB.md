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
    * names.dmp, nodes.dmp
    * nucl_gb accession2taxid
* From https://gtdb.ecogenomic.org/downloads
    * GTDB bac120_taxonomy
    * GTDB ar122_taxonomy

Download the NCBI taxonomy:
```
# Standing in your working directory
mkdir -p source/ncbi
cd source/ncbi
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz

unzip taxdmp.zip
# Go back to working directory
cd ../../ 
```

Download the GTDBtaxonomy:
```
mkdir source/gtdb
cd source/gtdb
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/ar122_taxonomy.tsv
```

## 1.4 - Checkpoint
​
Great, you have now downloaded reference sequences from NCBI and taxonomies from both NCBI and GTDB. Your working directory should look something like this:
```
.
├── data
│   ├── human_readable
│   │   └── [omitted for brevity]
│   └── refseq
│       └── [omitted for brevity]
└── source
    ├── gtdb
    │   ├── ar122_taxonomy.tsv
    │   └── bac120_taxonomy.tsv
    └── ncbi
        ├── citations.dmp
        ├── delnodes.dmp
        ├── division.dmp
        ├── gc.prt
        ├── gencode.dmp
        ├── merged.dmp
        ├── names.dmp
        ├── nodes.dmp
        ├── nucl_gb.accession2taxid.gz
        ├── readme.txt
        └── taxdmp.zip
```

If everything is in order, great! You are now ready to move on to creating the FlexTaxD databases.

# 2 - Create FlexTaxD databases 

Now we will merge the NCBI and GTDB taxonomies, with NCBI as the 'base' taxonomy. First, we create a FlexTaxD taxonomy database for each of the three downloaded taxonomies - the NCBI (1), and the GTDB Archaea (2) and Bacteria (3) taxonomies.

## 2.1  FlexTaxD database (source: NCBI) 

As the nucl_gb accession file only contain chr/cont/scaffold - id to taxid, the script must match annotations to a local file (hence the nessesity to download genomes first)

Create a NCBI-based FlexTaxD taxonomy database from names.dmp and nodes.dmp:
​
```
# Standing in your working directory
flextaxd -db databases/NCBI_GTDB_merge.db -tf source/ncbi/nodes.dmp -tt NCBI --genomeid2taxid source/ncbi/nucl_gb.accession2taxid.gz --verbose --logs NCBI_GTDB_merge_log --genomes_path data/refseq/
```
**Optionally**, create a copy of the NCBI database for downstream work (as the database will be changed):

``` 
# Standing in your working directory
cp databases/NCBI_GTDB_merge.db databases/NCBI_taxonomy.db
```

## 2.2 - GTDB FlexTaxD databases
​
Create FlexTaxD databases based on the GTDB taxonomies for Archaea and Bacteria. These will later be merged with the NCBI database from the previous step.
​
```
# Standing in your working directory
flextaxd -db databases/bac120_gtdb.db -tf source/gtdb/bac120_taxonomy.tsv -tt QIIME --verbose --logs NCBI_GTDB_merge_log
flextaxd -db databases/ar122_gtdb.db -tf source/gtdb/ar122_taxonomy.tsv -tt QIIME --verbose --logs NCBI_GTDB_merge_log
```

## 2.3 - Clean the database
This step is recommended because GTDB has renamed and moved nodes (with respect to NCBI) which may otherwise result in either nodes with no connections or duplicated parents.

This function also remove any nodes in the database (and their paths) with no annotated genome.

```
flextaxd -db NCBI_GTDB_merge.db --clean_database --verbose --log NCBI_GTDB_merge_log 
```

If no genomes were annotated in 2.1 add the parameter "--taxonomy_type NCBI". This will make sure to keep top level nodes (under root) so that a database with Archaea for example can be merged without the need to add an Archaea node under root (clean_database with no annotations will otherwise remove all nodes but root). 

## 3 - Merge the NCBI and GTDB FlexTaxD taxonomy databases

We are now ready to replace the Bacteria and Archaea nodes in the base taxonomy (NCBI) with the GTDB taxonomies.

(--replace will remove all data below given parent, but save any matching taxids of the source database)
```
## Observe that --replace is nessesary in all cases where downstream nodes doesn´t match up perfectly!
flextaxd -db NCBI_GTDB_merge.db -md databases/ar122_gtdb.db --parent Archaea --replace --verbose --logs NCBI_GTDB_merge_log
flextaxd -db NCBI_GTDB_merge.db -md databases/bac120_gtdb.db --parent Bacteria --replace --verbose --logs NCBI_GTDB_merge_log
```

## 3.1 - Add in specifications for species of interest (**Optional**)

Here we exemplify how to add a high-definition taxonomy for a node of interest. In this example, the branch rooted at the family Francisellaceae in the merged FlexTaxD database is exchanged with a FlexTaxD database containing only the updated Francisellceae taxonomy tree (francisella.db).

For details about how to add custom annotations see [Modify databases tutorial](https://github.com/FOI-Bioinformatics/flextaxd/wiki/Modify-databases-tutorial)

```
# Standing in your working directory
flextaxd -db databases/NCBI_GTDB_merge.db -md databases/francisella.db --parent Francisellaceae --replace --verbose --logs NCBI_GTDB_merge_log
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


​
[GTDB]: https://gtdb.ecogenomic.org/
[ncbi-genome-download]: https://github.com/kblin/ncbi-genome-download
[Kraken 2]: https://github.com/DerrickWood/kraken2
[conda guide]: https://bioconda.github.io/user/install.html