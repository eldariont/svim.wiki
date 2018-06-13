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

SVIM consists of three programs SVIM-COLLECT, SVIM-CONFIRM, and SVIM-COMBINE. SVIM-CONFIRM is optional and still under development.

### A) SVIM-COLLECT
SVIM-COLLECT analyzes read alignments to collect evidences for SVs. It can process long reads in a FASTA file or already-aligned reads in a BAM file.

#### FASTA input
To start with reads in a FASTA file:
```
python SVIM_COLLECT.py reads my_sample my_reads.fa my_genome.fa
```

SVIM-COLLECT will perform three steps: 1) Alignment of the reads with NGMLR, 2) Evidence detection and 3) Evidence clustering. All results will be written into the working directory `my_sample`:
* `my_sample/sv_evidences.obj` SV evidence clusters for further processing in SVIM_CONFIRM and SVIM_COMBINE
* `my_sample/evidences/*.bed` BED files with coordinates of evidence clusters, can be viewed in any text editor or the IGV genome browser

#### BAM input
To start with already aligned reads in a BAM file:
```
python SVIM_COLLECT.py alignment my_sample my_alignments.bam
```

Here, SVIM-COLLECT will perform only two steps: 1) Evidence detection and 2) Evidence clustering.

### C) SVIM_COMBINE
SVIM-COMBINE combines different SV evidence clusters and classifies them into 6 distinct SV classes.

```
python SVIM_COMBINE.py my_sample -i my_sample/sv_evidences.obj
```

SVIM_COMBINE will produce the following results:
* `my_sample/final_results.vcf` SV calls in VCF format
* `my_sample/candidates/candidates_*.bed` SV calls in BED format to view in any text editor or IGV

## Development status/Work in progress (as of June 13, 2018)

* Complete work on confirmation of SV evidence clusters (SVIM_CONFIRM)
* Genotyping of SVs (SVIM_CONFIRM)
* Expand documentation
* Joint SV calling and genotyping of trios