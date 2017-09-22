## Alignment and Sequence Files:
* superTranscriptome/SuperDuper.fasta - the assembled superTranscriptome sequences for each gene
* mapped_reads/<sample_name>.bam - reads mapped back to the superTranscriptome for each sample
* counts/blocks.gtf - the segmentation of superTranscripts based on splice junctions (similar to exons)

## Count Files:
* counts/gene.counts - gene-level counts for use in differential gene expression testing
* counts/block.counts - block-level counts for use in differential transcript usage testing

## General Information:
* stats/gene_info.txt - Number of genes found in the reference annotation, genome-based superTranscriptome (reference annotation and genome-guided assembly), and full superTranscriptome (reference annotation, genome-guided assembly and de novo assembly)
* stats/mapping_info.txt - As above, but for the number of reads aligning
* stats/size_info.txt - As above, but for the number of base pairs