# FlexTaxD supported formats

FlexTaxD currently supports the following input/output formats, see specifications below

### Input
* TSV file - tab delimited (FlexTaxD default format) 
* NCBI
* MP - All parent levels included (Renamed to MP from QIIME in version 0.4.3)
     * MP supports Greengenes QIIME and GTDB taxonomy see specifications below. 
     * CanSNPer
     * SILVA Modification to allow silva taxonomy to be processed without modifications  (Supported from v0.4.1)

### Selection guide (Format selection based on source)
```
Resource    --taxonomy_type 
Greengenes  - MP   (Planned support    from version 0.4.4)
GTDB        - MP   (Renamed from QIIME from version 0.4.3)
QIIME       - MP   (Renamed from QIIME from version 0.4.3)
SILVA       - SILVA
CanSNPer    - CanSNPer
NCBI        - NCBI
```

# Format specifications

## TSV - Tab delimeted taxonomy tree (FlexTaxD standard format)
The tree must contain headers to determine which of the columns contains the parent and header, the rank column is optional
```
<header>parent                          \tchild                                     \trank\n
<node>Francisella tularensis             \tFrancisella tularensis tularensis         \tsubspecies\n
<node>Francisella tularensis tularensis  \tB.6                                       \tsubsubspecies\n
<node>Francisella tularensis             \tFrancisella tularensis holarctica         \tsubspecies\n
```

The genome annotation file will then contain the genome_id to taxonomy(node) name as annotation. The genome id has to match the names of the genomes in the genomes_path. In particular if with use of the create_kraken_database subscript. If the genome is already annotated, the annotation will be updated.
```
GCF_00005111.1    \tFrancisella tularensis tularensis
GCF_00005211.1    \tFrancisella tularensis tularensis
```
## MP-style
MP-style - Multiple Parent style or Greengenes-style
- Full taxonomy for every node (multiple parents)
- All taxonomy strings are strictly 7 (plus one) level and prefixed
[(Domain/Kingdom),Phylum,Class,Order,Family,Genus,Xlevel]

### GTDB
FlextaxD allows one additional level of annotation for QIIME formatted files using "x__"  x__subspecies for example se second row below
If further specifications are required use some other custom format (Tab delimeted or NCBI).
Observer that the genome is separated from the "tree" by tab
```
GCF_00005111.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis
GCF_00005211.1    \td__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Francisellales;f__Francisellaceae;g__Francisella;s__Francisella tularensis;x__Francisella_tularensis_tularensis
```

### Greengenes (Will be supported from version 0.4.4)
```
160827    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;
535071    \tk__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Legionellales;f__Francisellaceae;g__Francisella;s__cantonensis; 
```

### SILVA
```
Bacteria;Proteobacteria;Gammaproteobacteria;Francisellales;Francisellaceae;Francisella;\t26657\tgenus\t132
```

### CanSNPer
This format is similar to MPI-style but only requires one line per new node, the tree can then be annotated with a Genome annotation file (see below) also handle tab separated trees (instead of ";" )
```
A
A;A2
A;A2;A3
```

## NCBI
See format specifications at NCBI https://www.ncbi.nlm.nih.gov/taxonomy

```
cellular organism    \t|    \troot       \t|    \tno rank
Bacteria    \t|    \tcellular organism   \t|    \tkingdom
Archaea    \t|    \tcellular organism    \t|    \tkingdom
```


# Genome2taxid annotation format
Each GCF or local genome filename annotated a taxonomy node separated by tab (\t)
```
GCF_000001405.39    \tHomo sapiens
GCF_000002315.6     \tGallus gallus
Customgenomename.fasta    \tA3
```

# Output formats
* TSV - TAB delimited
* NCBI formatted (first three columns)
    * Adjusted NCBI format for downstream use (Kraken2, Centrifuge etc) contains additional columns
* MPI-style (Upcoming feature from version 0.4.4)