```usage: flextaxd [-h] [-db] [-o] [--dump] [--dump_mini] [--force] [--validate]
                [-tf] [-tt] [--taxid_base] [-mf] [-md] [-gt] [-gp] [-p]
                [--replace] [--clean_database] [--dbprogram] [--dump_prefix]
                [--dump_sep] [--dump_descriptions] [--visualise_node]
                [--vis_type] [--vis_depth] [--logs] [--verbose] [--debug]
                [--supress] [--quiet]

optional arguments:
  -h, --help            show this help message and exit

required:
  Required

  -db , --database      Custom taxonomy sqlite3 database file (fullpath)

basic:
  Basic commands

  -o , --outdir         Output directory
  --dump                Write database to names.dmp and nodes.dmp
  --dump_mini           Dump minimal file with tab as separator
  --force               use when script is implemented in pipeline to avoid
                        security questions on overwrite!
  --validate            Validate database format

read_opts:
  Source options

  -tf , --taxonomy_file
                        Taxonomy source file
  -tt , --taxonomy_type
                        Source format of taxonomy input file
                        (CanSNPer,QIIME,NCBI)
  --taxid_base          The base for internal taxonomy ID numbers, when using
                        NCBI as base select base at minimum 3000000 (default =
                        1)

mod_opts:
  Database modification options

  -mf , --mod_file      File contaning modifications parent,child,(taxonomy
                        level)
  -md , --mod_database
                        Database file containing modifications
  -gt , --genomeid2taxid
                        File that lists which node a genome should be assigned
                        to
  -gp , --genomes_path
                        Path to genome folder is required when using
                        NCBI_taxonomy as source
  -p , --parent         Parent from which to add (replace see below) branch
  --replace             Add if existing children of parents should be removed!
  --clean_database      Clean up database from unannotated nodes

output_opts:
  Output options

  --dbprogram           Adjust output file to certain output specifications
                        [kraken2, krakenuniq, ganon, centrifuge]
  --dump_prefix         change dump prefix reqires two names
                        default(names,nodes)
  --dump_sep            Set output separator default(NCBI) also adds extra
                        trailing columns for kraken
  --dump_descriptions   Dump description names instead of database integers

vis_opts:
  Visualisation options

  --visualise_node      Visualise tree from selected node
  --vis_type            Choices [newick, newick_vis, tree]
  --vis_depth           Maximum depth from node to visualise default 3, 0 =
                        all levels

Logging and debug options:
  --logs                Specify log directory
  --verbose             Verbose output
  --debug               Debug output
  --supress             Supress warnings
  --quiet               Dont show logging messages in terminal!```