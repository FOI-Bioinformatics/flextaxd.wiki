# Download necessary files

* Download complete genomes from NCBI refseq/genbank

```
ncbi-genome-download -p 20 -r 50 -l complete -F fasta -s refseq archaea -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq bacteria -H
ncbi-genome-download -p 20 -r 50 -l complete -F fasta -s refseq fungi -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq invertebrate -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq plant -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq protozoa -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq vertebrate_mammalian -H
ncbi-genome-download -p 20 -r 50 -l complete,chromosome -F fasta -s refseq vertebrate_other -H
ncbi-genome-download -p 20 -r 50 -l complete -F fasta -s refseq viral -H
#ncbi-genome-download -p 20 -r 50 -l complete -F fasta -s refseq metagenomes -H  (unsupported in refseq, not included in example)
```

* From ftp://ftp.ncbi.nih.gov/pub/taxonomy
* * NCBI taxonomy names.dmp, nodes.dmp
* * nucl_gb accession2taxid
* From https://gtdb.ecogenomic.org/downloads
* * GTDB bac120_taxonomy
* * GTDB ar122_taxonomy

```
source/ncbi
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdmp.zip
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz

source/gtdb
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_taxonomy.tsv
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/ar122_taxonomy.tsv

unzip taxdmp.zip
```

## Create GTDB databases
```
flextaxd -db databases/bac120_gtdb.db -tf source/gtdb/bac120_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge_log
flextaxd -db databases/ar122_gtdb.db -tf source/gtdb/ar122_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge_log
```

## Create the NCBI database with downloaded genomes annotated and clean up nodes with no annotations.
```
flextaxd -db databases/NCBI_taxonomy_20201014.db -tf source/ncbi/nodes.dmp -tt NCBI --genomeid2taxid source/ncbi/nucl_gb.accession2taxid.gz --verbose --log NCBI_GTDB_merge_log --genomes_path ncbi/2020-10-13/complete-chromosome/refseq/

## This step is nessesary because GTDB has renamed and moved nodes which will otherwise result in either nodes with no connections or duplicated parents
flextaxd -db testdb.db --clean_database --verbose --log NCBI_GTDB_merge_log
```

## Replace Bacteria and Archaea nodes with GTDB databases
```
## Observe that --replace is nessesary in all cases where downstream nodes doesn´t match up perfectly!
flextaxd -db NCBI_GTDB_merge.db -md databases/ar122_gtdb.db --parent Archaea --replace --verbose --logs NCBI_GTDB_merge_log
flextaxd -db NCBI_GTDB_merge.db -md databases/bac120_gtdb.db --parent Bacteria --replace --verbose --logs NCBI_GTDB_merge_log
```

## Add in specifications for species of interest
```
flextaxd -db NCBI_GTDB_merge.db -md databases/francisella.db --parent Francisellceae --replace --verbose --logs NCBI_GTDB_merge_log
``` 

## Create kraken2 database