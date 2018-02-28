## Usage
```
<path_to_necklace>/tools/bin/bpipe run [options] <path_to_necklace>/necklace.groovy <config_file>
```
## Options
  * **_-n \<arg\>_**  - the number of threads
  * **_-p de_novo_assembly_file=\<file_name.fasta\>_** - Pass a de novo assembly fasta file to use instead of running Trinity.
  * **_-p genome_guided_assembly_file=\<file_name.gtf\>_** - Pass a genome-guided assembly gtf file to use instead of running StringTie.
  * **_-p trinity_options="\<options\>"_** - This string will be passed as the options to Trinity. See [Trinity documentation](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity) for full options. Default: "--max_memory 50G --normalize_reads" 
  * **_-p stringtie_options="\<options\>"_** - This string will be passed as the options to StringTie. See [StringTie documentation](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual) for full options. Default: no options
  * **_-r_** - create a html report of the running time for the pipeline.
  * **_-p blat_minIdentity=\<value\>_** - set the minIdentity option for blat when aligning de novo assembled contigs to the genome-based superTranscriptome. Default=98
   * **_-p blat_minScore=\<value\>_** - set the minScore option for blat when aligning de novo assembled contigs to the genome-based superTranscriptome. Default=200
   * **_-p rel_blat_minScore=\<value\>_** - set the minScore option for blat when aligning the genome-based superTranscriptome of the related species against the species of interest (translated sequence). Default=200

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
