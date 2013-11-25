To generate a preqc report for your data, run these four commands:

```
sga preprocess *.fastq > mygenome.fastq
sga index -a ropebwt --no-reverse -t 4 mygenome.fastq
sga preqc -t 8 mygenome.fastq > mygenome.preqc
sga-preqc-report.py mygenome.preqc sga/src/examples/*.preqc
```