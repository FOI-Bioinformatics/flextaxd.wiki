# Create databases for downstream classifiers
Information on how to create FlexTaxD databases can be found here [Create FlexTaxD databases](https://github.com/FOI-Bioinformatics/flextaxd/wiki/Create-FlexTaxD-databases) or a tutorial on how to modify the NCBI database [Modify databases tutorial](https://github.com/FOI-Bioinformatics/flextaxd/wiki/Modify-databases-tutorial)

## Dependencies
To build databases additional installation of requested program will be required (kraken2, krakenuniq, ganon etc). However this is not nessesary to use FlexTaxD as default

## Build kraken2 database from GTDB database

### 1. First make sure you have exported your FlexTaxD database in the correct format (kraken2)
`flextaxd --database GTDB.db --dbprogram kraken2 -o taxonomy --dump`

#### Download genomes 
This can be done preferably with ncbi-genome-downloads, however FlexTaxD will by default try to download all GCF or GCA annotations not available in the genomes_path directory structure
`flextaxd --database GTDB.db -o taxonomy --genomes_path refseq/ --dbprogram kraken2 --create_db --db_name bac120_krakendb --processes 20`

### 2. Create the database (without downloading)
The kraken2 database will have the name specified by --db_name <relative/full_path>
The output dir must point to the directory where the names.dmp and nodes.dmp files are placed (same as -o for the --dump command)

`flextaxd --database GTDB.db -o taxonomy --genomes_path refseq/ --dbprogram kraken2 --create_db --db_name bac120_krakendb --processes 20 --skip_download`
