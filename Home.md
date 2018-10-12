Welcome to the SVIM documentation!

## Dependencies

Python packages:
* pysam
* numpy
* scipy
* biopython
* networkx
* matplotlib

Alignment tools (for _reads_ mode):
* [NGMLR](https://github.com/philres/ngmlr "NGMLR repository")
* [minimap2](https://github.com/lh3/minimap2 "minimap2 repository")
* samtools

## Installation (with conda)

```shell
conda create --name svim python=3.6 pysam numpy scipy matplotlib Biopython networkx ngmlr minimap2 samtools
source activate svim
git clone https://github.com/eldariont/svim.git
cd svim
```

## Basic usage

SVIM consists of three major steps:
- COLLECT detects signatures for SVs in long read alignments
- CLUSTER merges signatures that come from the same SV
- COMBINE combines clusters from different genomic regions and classifies them into distinct SV types

SVIM can process two types of input. Firstly, it can detect SVs from raw reads by aligning them to a given reference genome first. Alternatively, it can detect SVs from existing read alignments in SAM/BAM format.

### FASTA input
To start with reads in a FASTA file:
```
python SVIM.py reads my_sample my_reads.fa my_genome.fa                        # align PacBio reads with ngmlr, then call SVs
python SVIM.py reads --nanopore my_sample my_reads.fa my_genome.fa             # align Nanopore reads with ngmlr, then call SVs
python SVIM.py reads --aligner minimap2 my_sample my_reads.fa my_genome.fa     # align PacBio reads with minimap2, then call SVs
python SVIM.py reads --min_mapq 30 my_sample my_reads.fa my_genome.fa          # Use only high-quality alignments for SV calling (minimum mapping quality of 30)
python SVIM.py reads -h #display all parameters
```

### BAM input
To start with already aligned reads in a BAM file:
```
python SVIM.py alignment my_sample my_alignments.bam
python SVIM.py alignment -h #display all parameters
```
### Output

All results will be written into the working directory `my_sample`:
* `my_sample/candidates/candidates_*.bed` SV calls in BED format to view in any text editor or IGV
* `my_sample/final_results.vcf` SV calls in VCF format

## Development status/Work in progress (as of October 12, 2018)

* Genotyping of SVs
* Expand documentation
* Joint SV calling and genotyping of trios