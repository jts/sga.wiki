SGA is implemented as a set of subcommands. The main subcommands are:

* ```preprocess``` - Prepare a set of sequence reads for assembly
* ```index``` - Build the FM index for a set of sequence reads
* ```merge``` - Merge two indices together. This can be used to build a distributed indexing pipeline.
* ```overlap``` - Find overlaps between reads to construct a string graph
* ```correct``` - Correct base calling errors in a set of reads
* ```rmdup``` - Remove duplicate sequences
* ```qc``` - Remove possible chimeric reads
* ```assemble``` - Construct contigs from a string graph

Detail usage information for each command is printed from the --help option. For example, this command will print the options for the index subprogram:

```bash
  sga index --help
```

Example pages:

* [[Distributed construction of an FM index from multiple input files]]
* [[Example assembly workflow]]