## Bpipe
Bpipe commands:
``` 
<path_to_necklace>/tools/bin/bpipe> <command>
```
  * _**run**_ - run the pipeline!
  * _**test**_ - print the next stage in the pipeline which will be run (without actually running it)
  * _**history**_ - tells you previous bpipe commands you've run. This makes it easy to rerun the same command again
  * _**log**_ - a log of all the info bpipe outputs to stdout. This can be useful for monitoring jobs which are running in the background.

Bpipe options:
<path_to_necklace>/tools/bin/bpipe> <options> run
  * **_-n_** - limits the number of samples run in parallel
  * **_-r_** - will create a html report of the running time for the pipeline.
  * **_-p_** - set a necklace option (see below). e.g. -p "variable=value"

## Necklace Options