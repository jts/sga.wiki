This page is an example of an assembly workflow using sga, starting from raw reads and ending in a set of contigs.

For this example, we assume we have a set of 100bp sequence reads with 1% sequencing errors in a file called ```reads.fastq```. 

First, we preprocess the data to remove any uncalled bases ('N' or '.'). We can optionally filter out or trim low quality reads. In this example we filter out any reads with more than 3 very low quality bases using the '-f 4' option. 

```bash
sga preprocess -f 4 reads.fastq > reads.pp.fastq
```

Next, we build the FM-index for our reads:

```bash
sga index -d 2000000 -t 4 reads.pp.fastq
```
The ```-d 2000000``` option indicates we want to build the index 2 million reads at a time. This greatly lowers the memory usage for very large data sets. For reference, 2 million 100bp reads requires around 2GB of memory to index.

Next, we can optionally remove PCR/optical duplicates in our data set using the ```rmdup``` command. In sequencing runs with high levels of contamination (primers, mitochrondrial sequence, etc) this can substantially improve the running time of the subsequent steps.

```bash
sga rmdup -e 0.02 -t 4 reads.pp.fastq
```

The ```-e 0.02``` parameter indicates we consider two sequences to be duplicates if their sequences differ by less than 2%. The ```-t 4``` parameter indicates we should use four threads to perform the computation. The non-duplicate reads are placed in ```reads.pp.rmdup.fa``` by default. The index files are re-generated automatically so the ```index``` step does not need to be re-run.

Next, we correct sequencing errors in our reads:

```bash
sga correct -m 55 -e 0.05 -l 16 -r 5 -t 4 reads.pp.rmdup.fa
```

Here we required an overlap of at least 55bp (```-m```) and an edit distance of no more than 5% (```-e```) to consider two reads to be overlapping. The ```-l``` parameter speeds up the computation by requiring 16bp of exact match between overlapping reads. The ```-r``` parameter will iteratively correct very bad reads with up to 5 rounds of correction. The corrected reads are written to ```reads.pp.rmdup.ec.fa```.

After correction, we need to index the corrected reads:

```bash
sga index reads.pp.rmdup.ec.fa
```

We can filter out possible chimeric reads by requiring that every k-mer in a read (k=27 by default) is present at least twice in the data set. This can improve the assembly continuity.

```bash
sga qc -x 2 -t 4 reads.pp.rmdup.ec.fa
```
 
Now, we can construct the ASQG file which represents the string graph using the overlap command:

``` bash
sga overlap -m 55 -t 4 reads.pp.rmdup.ec.qcpass.fa
```

Finally we can assemble the reads into contigs:

``` bash
sga assemble -x 10 -b 5 -r 20 reads.pp.rmdup.ec.asqg.gz
```

The ```-x 10``` option indicates 10 rounds of dead-end clipping should be performed and ```-b 5``` indicates 5 rounds of bubble popping should be performed. The ```-r 20``` option resolves small repeats found at the end of reads by removing edges when the two linked reads both have an overlap that is 20bp longer than the repetitive edge. The final output is placed in ```contigs.fa```