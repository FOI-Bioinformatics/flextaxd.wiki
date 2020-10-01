# Create (FlexTaxD) databases
 
## Create FlexTaxD database from GTDB

The GTDB source file contains genome annotations, these will be imported automatically (genomeid2taxid not required)

1. Download the latest genome-taxonomy from GTDB https://gtdb.ecogenomic.org/downloads

`wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv`

2. Build database
`flextaxd --database bac120.db --taxonomy_file bac120_taxonomy.tsv --taxonomy_type QIIME`

3. Dump the GTDB database to NCBI(kraken2 minimum formatted) names.dmp and nodes.dmp files
`flextaxd --database bac120.db --dbprogram kraken2 -o taxonomy --dump `

## Create FlexTaxD database from NCBI

1. Download the latest ncbi nodes.dmp and names.dmp

2. Download NCBI genome annotation file (nucl_accession) (Optional, custom annotations can be added)

3. Build database - the names.dmp file will be automatically deteced (must be in same path as nodes.dmp)
OBS! A genomes_path is required to annotate the NCBI database, only genomes existing in the refseq folder will be annotated
`flextaxd --database NCBI.db --taxonomy_file nodes.dmp --taxonomy_type NCBI --genomeid2taxid nucl_accession.gz` --genomes_path refseq

4. Optional do not add --genomeid2taxid on database build and add custom genome annotation afterwards.
`flextaxd --database NCBI.db --genomeid2taxid custom_annotation_file.txt`


```
Required files from NCBI (ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy):
from taxdmp.zip
    names.dmp
    nodes.dmp
nucl_gb.accession2taxid.gz (ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz)
```
```
flextaxd
    --taxonomy_file taxonomy/nodes.dmp  ## Path to taxonomy nodes.dmp
    --taxonomy_type NCBI                ## NCBI formatted input
    --genomes_path refseq/bacteria/     ## path to ncbi-genome-download folder with bacteria (or other folder structures)
    --genomeid2taxid taxonomy/nucl_gb.accession2taxid.gz ## accession numbers to taxid annotation
    --database NCBI_taxonomy.db         ## Name of the database where all information will be kept (for future use or reuse of flextaxd)
    -o NCBI_database                    ## Output folder
    --dump                              ## Print out names.dmp and nodes.dmp from flextaxd database
```


## Custom databases
To build an entierly custom database, create a source file follow one of the input formats (se formats) and create a FlexTaxD database

`flextaxd --database custom.db --taxonomy_file custom.input.txt --taxonomy_type CanSNPer --genomeid2taxid annotation_file.txt`

## Validate database format (recommended for custom databases)
To ensure your newly created database has the correct tree structure run 

`flextaxd --database custom.db --validate`


#####
#    Customize the NCBI taxonomy tree
#####

The most common database to start with is the NCBI taxonomy tree, however there are many known caveats to the NCBI tree in particular in the Bacterial kingdom,
FlexTaxD allows modifications of the NCBI taxonomy by replacing nodes with correct structures.

Creating a custom taxonomy database using the NCBI taxonomy tree instead of FlexTaxD as base
```
Required files from NCBI (ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy):
from taxdmp.zip
    names.dmp
    nodes.dmp
nucl_gb.accession2taxid.gz (ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz)
```
### Create a custom taxonomy database from the NCBI taxonomy
```
flextaxd
    --taxonomy_file taxonomy/nodes.dmp  ## Path to taxonomy nodes.dmp
    --taxonomy_type NCBI                ## NCBI formatted input
    --genomes_path refseq/bacteria/     ## path to ncbi-genome-download folder with bacteria (or other folder structures)
    --genomeid2taxid taxonomy/nucl_gb.accession2taxid.gz ## accession numbers to taxid annotation
    --database NCBI_taxonomy.db         ## Name of the database where all information will be kept (for future use or reuse of flextaxd)
    -o NCBI_database                    ## Output folder
    --dump                              ## Print out names.dmp and nodes.dmp from flextaxd database
```


### Modify the NCBI database using a previously created flextaxd (example database from another source (CanSNPer.db))
Replace the Francisella node in the NCBI database with the node structure from a CanSNP database containing the Francisella CanSNPer tree.
```
## Step one: create your database containing required modifications
flextaxd --taxonomy_file cansnper_tree.txt --taxonomy_type CanSNPer --genomeid2taxid cansnper_genometotaxid_annotation.txt --database canSNPer_database/CanSNPer.db

## Step two: create your custom taxonomy database from NCBI
flextaxd --database NCBI_taxonomy.db --mod_database canSNPer_database/CanSNPer.db --parent "Francisella"

## Step three: dump your database
flextaxd --dump
```
