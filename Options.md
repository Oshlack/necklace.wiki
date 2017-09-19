
## Usage
```
<path_to_necklace>/tools/bin/bpipe [bpipe_command] [bpipe_options] [-p necklace_options] <path_to_necklace>/necklace.groovy <config_file>
```

## Bpipe commands and options
For a full list of bpipe commands and options type:
```
<path_to_necklace>/tools/bin/bpipe
```

Useful bpipe commands:
  * _**run**_ - run the pipeline!
  * _**test**_ - print the next stage in the pipeline which will be run (without actually running it). This is useful for debugging
  * _**retry**_ - reruns the pipeline using the same options as the previous run
  * _**test**_ - print the next stage in the pipeline which will be run (without actually running it). This is useful for debugging
  * _**history**_ - tells you previous bpipe commands you've run. This makes it easy to rerun the same command again
  * _**log**_ - a log of all the info bpipe outputs to stdout. This can be useful for monitoring jobs which are running in the background.
  * _**stop**_ - stop bpipe from running. 
Note that only need to provide ```[bpipe_options] [-p necklace_options] <path_to_necklace>/necklace.groovy <config_file>``` if you are running the bpipe commands run or test.


Bpipe options:
<path_to_necklace>/tools/bin/bpipe> <options> run
  * **_-n_** - limits the number of samples run in parallel
  * **_-r_** - will create a html report of the running time for the pipeline.
  * **_-p_** - set a necklace option (see below). e.g. -p "variable=value"

## Necklace Options