# FlexTaxD supported formats

FlexTaxD currently supports the following input/output formats, see specifications below

### Input
* Tab delimeted 
* NCBI
* CanSNPer
* MPI(-style) (Renamed from v0.4.2 previously named QIIME)
     * QIIME supports QIIME and GTDB taxonomy (Genomeid - QIIME formatted annotation) see GTDB taxonomy format. 
     * SILVA Modification to allow silva taxonomy to be processed without modifications  (Supported from v0.4.1)

* Genome2taxid annotation format

### Output formats
* tab delimited
* NCBI formatted


## Tab delimeted taxonomy tree (FlexTaxD standard format)
The tree must contain headers to determine which of the columns contains the parent and header, the level column is optional
```
<header>parent                          \tchild                                     \tlevel\n
<node>Francisella tularensis             \tFrancisella tularensis tularensis         \tsubspecies\n
<node>Francisella tularensis tularensis  \tB.6                                       \tsubsubspecies\n
<node>Francisella tularensis             \tFrancisella tularensis holarctica         \tsubspecies\n
```

The genome annotation file will then contain the genome_id to taxonomy(node) name as annotation. The genome id has to match the names of the genomes in the genomes_path. In particular if with use of the create_kraken_database subscript. If the genome is already annotated, the annotation will be updated.
```
GCF_00005111.1    \tFrancisella tularensis tularensis
GCF_00005211.1    \tFrancisella tularensis tularensis
```

## QIIME
FlextaxD allows one additional level of annotation for QIIME formatted files using "x__"  x__subspecies for example se second row below
If further specifications are required use some other custom format (Tab delimeted or NCBI).
Observer that the genome is separated from the "tree" by tab
```
GCF_00005111.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis;x__Francisella_tularensis_tularensis
```

## NCBI
See format specifications at NCBI https://www.ncbi.nlm.nih.gov/taxonomy

## CanSNPer(1)
This format is similar to QIIME but only requires one line per new node, the tree can then be annotated with a Genome annotation file (see below) also handle tab separated trees (instead of ";" )
```
A
A;A2
A;A2;A3
```

# Genome annotation
Each GCF or local genome filename annotated directly to their most specified taxonomy node separated by tab
```
GCF_000001405.39    \tHomo sapiens
GCF_000002315.6     \tGallus gallus
Customgenomename.fasta    \tA3
```