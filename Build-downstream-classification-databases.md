# Create databases for downstream classifiers

## Build kraken2 database from GTDB database
`flextaxd --daabase bac120.db -o taxonomy --genomes_path refseq --dbprogram kraken2 --create_db --db_name bac120_krakendb --processes 20 --skip_download`

The skip_download function stops flextaxd from trying to download genomes annotated in the database that could not be found in the genomes_path