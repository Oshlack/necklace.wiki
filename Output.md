## Alignment and Sequence Files:
* superTranscriptome/SuperDuper.fasta - the assembled superTranscriptome sequences for each gene
* mapped_reads/<sample_name>.bam - reads mapped back to the superTranscriptome for each sample
* counts/blocks.gtf - the segmentation of superTranscripts based on splice junctions (similar to exons)

These files can be used for example, to visualise read coverage across a gene in IGV. To do this, load SuperDuper.fasta as the reference sequence using "Load Genome from File". Then load the sample bams and gtf as usual ("Load from file").

## Count Files:
* counts/gene.counts - gene-level counts for use in differential gene expression testing
* counts/block.counts - block-level counts for use in differential transcript usage testing

For follow on analyses, please refer the relevant bioconductor packages. For example: [edgeR](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf), [voom](https://www.bioconductor.org/packages/devel/bioc/vignettes/limma/inst/doc/usersguide.pdf) or [DESeq](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) for gene expression testing or for differential transcript usage: diffSpliceDGE (in edgeR), diffSplice (in voom) and [DEXSeq](https://bioconductor.org/packages/release/bioc/vignettes/DEXSeq/inst/doc/DEXSeq.pdf) 


## General Information:
* stats/gene_info.txt - Number of genes found in the reference annotation, genome-based superTranscriptome (reference annotation and genome-guided assembly), and full superTranscriptome (reference annotation, genome-guided assembly and de novo assembly)
* stats/mapping_info.txt - As above, but for the number of reads aligning
* stats/size_info.txt - As above, but for the number of base pairs