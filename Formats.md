# FlexTaxD supported formats

FlexTaxD currently supports the following input/output formats, see specifications below

### Input
* Tab delimeted 
* NCBI
* CanSNPer1
* QIIME (Genomeid - QIIME formatted annotation) see GTDB taxonomy format.

### Output formats
* tab delimited
* NCBI formatted


## Tab delimeted
```
<header>parent                          \tchild                                     \tlevel\n
<node>Francisella tularensis             \tFrancisella tularensis tularensis         \tsubspecies\n
<node>Francisella tularensis tularensis  \tB.6                                       \tsubsubspecies\n
<node>Francisella tularensis             \tFrancisella tularensis holarctica         \tsubspecies\n
```
The genome annotation file will then contain the genome_id to taxonomy(node) name as annotation. The genome id has to match the names of the genomes in the genomes_path. In particular if with use of the create_kraken_database subscript. If the genome is already annotated, the annotation will be updated.
```
GCF_00005111.1\tFrancisella tularensis tularensis
GCF_00005211.1\tFrancisella tularensis tularensis
```

## QIIME
```
GCF_00005111.1\td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1\td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
```