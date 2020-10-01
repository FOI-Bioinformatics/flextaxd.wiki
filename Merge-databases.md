# Tutorial - how to merge databases

This page does not handle the actual build of individual databases, see "Create FlexTaxD databases"

## Merge GTDB Archaea and Bacterial tree onto a base the NCBI taxonomy

If there are annotations in Archaea or Bacteria add --replace to make sure that old annotations won´t screw up your new taxonomy

```flextaxd -db MergedDB.db --merge_database databases/GTDB_archaea_r95.db --parent Archaea --replace

flextaxd -db MergedDB.db --merge_database databases/GTDB_bacteria_r95.db --parent Bacteria --replace```

## Your database should now consist of a database with NCBI nodes for all kingdoms but Archaea and Bacteria