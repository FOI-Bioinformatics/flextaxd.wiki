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

# Create GTDB databases
```
flextaxd -db databases/bac120_gtdb.db -tf source/gtdb/bac120_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge
flextaxd -db databases/ar122_gtdb.db -tf source/gtdb/ar122_taxonomy.tsv -tt QIIME --verbose --log NCBI_GTDB_merge
```

# Create NCBI database
