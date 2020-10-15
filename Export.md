# Export options in FlexTaxD

FlexTaxD was implemented mainly to allow merge of different databases formats, but also to minimize replication and therefore disk use. A number of different export formats are available.

## Recommended

### NCBI

The default export will export a minimal output in NCBI format (observe that adjustments are needed to fit different database programs)

`flextaxd --dump`

The most minimalistic output is a tab separated parent-child relation table this is recommended for storage (other than sqlite3 tables). For this to be possible to import, the parameter --dump_descriptions need to be added. This will print the name of each node instead of their sqlite3 index number "tax number"

`flextaxd --dump_mini --dump_descriptions`

### Specific export options

Many programs assume a certain format, so when implementing a custom minimal format some compromises has to be made

## Kraken2
Kraken2 assume that the file has at least one unsusable column which means that one extra "empty" column needs to be added (otw the second column is trimmed off)

`flextaxd --dbprogram kraken2 --dump`

### other programs
* krakenuniq
* ganon
* centrifuge

## Other options
`--dump_sep "mysep"` - if a separator other than default or (NCBI) is requested