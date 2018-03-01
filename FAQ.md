# How can I run Necklace with multiple related species?

The configuration file passed to Necklace only allows one related species to be specified, however it is possible to use multiple related species with the following workaround. Necklace can be run multiple times, using the results from a previous run as the starting point. How to proceed:

1. Setup the configuration file (e.g. data.txt) with one related species and run Necklace as usual.
2. When the job has completed (or at least when Lace has finished running) copy the output of Lace, superTranscriptome/SuperDuper.fasta to the file for the genome-based superTranscriptome.
```mv superTranscriptome/SuperDuper.fasta genome_superTranscriptome/genome_superT.fasta```
If you wish, you may want to copy the entire working directory as a backup, as old results will be overwritten. This step will trick Necklace into taking the output of Lace as input for reclustering using the new related species.
3. Modify the configuration file (e.g. data.txt) with the next related species. Then remove the files associated with the previous related species in the working directory:
```rm -rf relatives_superTranscriptome```
4. Rerun the Necklace command exactly as before. It should not rerun the de novo or genome-guided assemblies. The job should remake the files for the related species and then progress onto the clustering, Lace reassembly and subsequent steps.
5. Repeat steps 2.-4. for as many species as necessary.


