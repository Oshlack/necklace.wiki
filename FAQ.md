# How can I run Necklace with multiple related species?

The configuration file passed to Necklace only allows one related species to be specified, however it is possible to use multiple related species with the following workaround. Necklace can be run multiple times, using the results from a previous run as the starting point. How to proceed:

1. Setup the configuration file (e.g. data.txt) with one related species and run Necklace as usual.
2. When the job has completed (or at least when Lace has finished running) copy the output of Lace, superTranscriptome/SuperDuper.fasta to the file for the genome-based superTranscriptome.
```mv superTranscriptome/SuperDuper.fasta genome_superTranscriptome/genome_superT.fasta```
If you wish, you may want to copy the entire working directory as a backup, as old results will be overwritten. This step will trick Necklace into taking the output of Lace as input for reclustering using the new related species.
3. Modify the configuration file (e.g. data.txt) with the next related species. Then remove the files associated with the previous related species in the working directory:
```rm -rf relatives_superTranscriptome```
4. Rerun the Necklace command exactly as before. It should not rerun the de novo or genome-guided assemblies. The job should remake the files for the related species and then progress onto the clustering, Lace reassembly and subsequent steps.
5. Repeat steps 2.-4. for as many related species as necessary.

# Can I run Necklace without a related species, for example on human?

Yes, the workaround here is to specify human as the related species, as Necklace expects a file to be provided. On species such as human, the pipeline has the potential to find novel gene annotations (such as novel exons), but be aware that Necklace has not been designed for this type of analysis and may miss potentially interesting novel genes due to its filtering (for example fusion genes).

# Can I run Necklace with a different version of Java? 

As long as bpipe executes with the version of Java you have, you may still run Necklace even without Java 1.8. However, you will be required to run de novo assembly yourself (using whatever assembler you prefer) and should pass the assembly filename to Necklace (see [Options](Options)).
