Welcome to the SVIM documentation!

## Dependencies

Python packages:
* pysam
* numpy
* scipy
* biopython
* networkx
* matplotlib

Alignment tools:
* [NGMLR](https://github.com/philres/ngmlr "NGMLR repository") or any other alignment method producing BAM files
* samtools

## Installation (with conda)

```shell
conda create --name svim python=3.6 pysam numpy scipy matplotlib Biopython networkx ngmlr samtools
source activate svim
git clone git@github.com:eldariont/svim.git
cd svim
```

## Basic usage


