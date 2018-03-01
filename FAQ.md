# How can I run Necklace with multiple related species

The configuration file passed to Necklace only allows one related species to be specified, however it is possible to use multiple related species with the following workaround. Necklace can be run multiple times, using the results from a previous run as the starting point:

1. Set the configuration file up with one related species and run Necklace as usual.
2. When the job has completed (or at least when Lace has finished running) copy the output of Lace, superTranscriptome/SuperDuper.fasta to the file for the genome-based superTranscriptome.
```mv superTranscriptome/SuperDuper.fasta genome_superTranscriptome/genome_superT.fasta```
If you wish, you may want to copy the entire working directory as a backup, as old results will be overwritten. 