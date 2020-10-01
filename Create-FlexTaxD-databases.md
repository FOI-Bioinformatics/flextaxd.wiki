# Create (FlexTaxD) databases
 
## Build database from GTDB

1. Download the latest genome-taxonomy from GTDB https://gtdb.ecogenomic.org/downloads

`wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv`

2. Build database
`flextaxd --database bac120.db --taxonomy_file bac120_taxonomy.tsv --taxonomy_type QIIME`

3. Dump the GTDB database to NCBI(kraken2 minimum formatted) names.dmp and nodes.dmp files
`flextaxd --database bac120.db --dbprogram kraken2 -o taxonomy --dump`