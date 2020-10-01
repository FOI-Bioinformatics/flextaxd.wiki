# Create (FlexTaxD) databases

## Build database from GTDB

1. Download the latest genome-taxonomy from GTDB https://gtdb.ecogenomic.org/downloads

`wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv`

2. Build database
`flextaxd --database bac120.db --taxonomy_file bac120_taxonomy.tsv --taxonomy_type QIIME`

3. Dump the GTDB database to NCBI(kraken2 minimum formatted) names.dmp and nodes.dmp files
`flextaxd --database bac120.db --dbprogram kraken2 -o taxonomy --dump`

flextaxd-create --database MasterDatabase_v0.3.2.db -o taxonomy_v0.3.2 --genomes_path source/refseq/ --create_db --dbprogram kraken2 --db_name MasterDatabase_v0.3.2_krakendb --log logs/ --verbose --processes 60 --kraken_processes 60 --skip_download

# Create databases for downstream classifiers

## Build kraken2 database from GTDB database
`flextaxd --daabase bac120.db -o taxonomy --genomes_path refseq --dbprogram kraken2 --create_db --db_name bac120_krakendb --processes 20 --skip_download`

The skip_download function stops flextaxd from trying to download genomes annotated in the database that could not be found in the genomes_path