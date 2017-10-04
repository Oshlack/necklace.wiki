
Here we provide a small example to demonstrate and test your installation of necklace. It should take about an hour or so to run and includes a subset of the read data from [this](https://trace.ncbi.nlm.nih.gov/Traces/sra/?study=SRP065967) public RNA-Seq dataset (which explores gene expression in lactating sheep). In the example we just look at genes and reads from sheep chromosome 14 using human chromosome 19 as our related species genome.

1. [download and install necklace](https://github.com/Oshlack/necklace/wiki/Getting-Started#installation).

2. Download the [Sheep demo data files](asserts/sheep_small_demo_data.tar.gz) (about 70MB) and untar:
`tar -zxvf sheep_small_demo_data.tar.gz`

3. Run necklace using the file data/data.txt:
`<path_to_necklace>/tools/bin/bpipe run <path_to_necklace>/necklace.groovy data/data.txt`

4. Take a look at the [output](output) to see what necklace produces and check that it's completed properly.

Please [report any issues](https://github.com/Oshlack/necklace/wiki/Having-Trouble%3F) you have to us.