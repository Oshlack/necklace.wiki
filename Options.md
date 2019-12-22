## Usage
```
<path_to_necklace>/tools/bin/bpipe run [options] <path_to_necklace>/necklace.groovy <config_file>
```
## Options
  * **_-n \<arg\>_**  - the number of threads
  * **_-p de_novo_assembly_file="\<file_name.fasta\>"_** - Pass a de novo assembly fasta file to use instead of running Trinity.
  * **_-p genome_guided_assembly_file="\<file_name.gtf\>"_** - Pass a genome-guided assembly gtf file to use instead of running StringTie.
  * **_-p fastqInputFormat=\"\<pattern\>\"_** - A pattern to describe the file naming of the gzipped fastq files, where the wildcard % is used to match the sample ID and * is used to match the paired end. For example a filename format such as "ExperimentID_SampleID_R1/2.fq.gz" could be specified with the pattern, \"ExperimentID\_Sample%\_R*.fq.gz\" Default: \"%\_*.gz\" ie. the form: SampleName_ReadEnd.fastq/fq.gz
  * **_-p trinity_options="\<options\>"_** - This string will be passed as the options to Trinity. See [Trinity documentation](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity) for full options. Default: "--max_memory 50G --normalize_reads --no_version_check --trimmomatic" 
  * **_-p stringtie_options="\<options\>"_** - This string will be passed as the options to StringTie. See [StringTie documentation](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual) for full options. Default: no options
  * **_-p stringtie_merge_options="\<options\>"_** - This string will be passed as the options to StringTie --merge. See [StringTie documentation](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual) for full options. Default: no options
  * **_-p hisat2_options="\<options\>"_** - This string will be passed as the options to Hisat2. See [Hisat2 documentation](https://ccb.jhu.edu/software/hisat2/manual.shtml) for full options. Default: no options
  * **_-p blat_options="\<options\>"_** - This string will be passed to blat, when the de novo assembly is aligned against the genomic superTranscripts. Default: "-minScore=200 -minIdentity=98".
  * **_-p blat_related_options="\<options\>"_** - This string will be passed to blat, when the de novo assembly is aligned against the related species. Default: "-t=dnax -q=prot -minScore=200 -maxIntron=0".
  * **_-p featurecount_gene_options="\<options\>"_** - This string will be passed to featureCounts when counting reads in genes. See [featureCounts documentation](http://bioinf.wehi.edu.au/featureCounts/) for full options. Default: "--primary -p".
  * **_-p featurecount_block_options="\<options\>"_** - This string will be passed to featureCounts when counting reads in blocks. See [featureCounts documentation](http://bioinf.wehi.edu.au/featureCounts/) for full options. Default: "--primary -p -fraction -O".
  * **_-r_** - create a html report of the running time for the pipeline.

All the options above beginning with '-p', can alternatively be specified in the configuration file (without the '-p'). Also see the variables specified at the top of necklace.groovy to see what is settable.

## Bpipe commands
In addition to "run" bpipe has a number of useful command to check on and control jobs. Usage:
```
<path_to_necklace>/tools/bin/bpipe [command]
```
Useful commands:
  * _**run**_ - run the pipeline!
  * _**test**_ - print the next stage in the pipeline which will be run (without actually running it). This is useful for debugging
  * _**retry**_ - reruns the pipeline using the same options as the previous run
  * _**test**_ - print the next stage in the pipeline which will be run (without actually running it). This is useful for debugging
  * _**history**_ - tells you previous bpipe commands you've run. This makes it easy to rerun the same command again
  * _**log**_ - a log of all the info bpipe outputs to stdout. This can be useful for monitoring jobs which are running in the background.
  * _**stop**_ - stop bpipe from running. 

For a full list of bpipe commands and options type:
```
<path_to_necklace>/tools/bin/bpipe
```
