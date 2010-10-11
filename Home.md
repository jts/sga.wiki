SGA is implemented as a set of subcommands. The main subcommands are:

* index - Build the FM index for a set of sequence reads
* merge - Merge two indices together. This can be used to build a distributed indexing pipeline.
* overlap - Find overlaps between reads to construct a string graph
* correct - Correct base calling errors in a set of reads
* rmdup - Remove duplicate sequences
* assemble - Construct contigs from a string graph

Together these commands can be used as a pipeline for sequence assembly. See the example workflow