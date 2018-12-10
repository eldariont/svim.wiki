Welcome to the SVIM documentation!

_I'll try to keep this as up to date as possible. Please open an issue if you are missing any information on SVIM here._

## Basic usage

SVIM consists of three major steps:
- COLLECT detects signatures for SVs in long read alignments
- CLUSTER merges signatures that come from the same SV
- COMBINE combines clusters from different genomic regions and classifies them into distinct SV types

SVIM can process two types of input. Firstly, it can **detect SVs from raw reads** by aligning them to a given reference genome first. Alternatively, it can **detect SVs from existing read alignments** in SAM/BAM format.

### Read input
SVIM accepts uncompressed and gzipped FASTA or FASTQ files or a file list as input. The input file has to have one of the following supported file endings:
- FASTA: .fa, .fasta, .FA, .fa.gz, .fa.gzip, .fasta.gz, .fasta.gzip 
- FASTQ: .fq, .fastq, .FQ, .fq.gz, .fq.gzip, .fastq.gz, .fastq.gzip
- file list: .fa.fn, fq.fn

To start with reads in a FASTA file:
```
python SVIM.py reads my_sample my_reads.fa my_genome.fa                        # align PacBio reads with ngmlr, then call SVs
python SVIM.py reads --nanopore my_sample my_reads.fa my_genome.fa             # align Nanopore reads with ngmlr, then call SVs
python SVIM.py reads --aligner minimap2 my_sample my_reads.fa my_genome.fa     # align PacBio reads with minimap2, then call SVs
python SVIM.py reads --min_mapq 30 my_sample my_reads.fa my_genome.fa          # Use only high-quality alignments for SV calling (minimum mapping quality of 30)
python SVIM.py reads -h #display all parameters
```

To align the reads to the reference genome, SVIM needs the following tools to be installed and in the path:
- gunzip (for gzipped files)
- ngmlr
- minimap2
- samtools (for sorting the BAM output)

SVIM checks whether these tools are accessible before starting the alignment. If you don't have the tools installed, you can still pass a BAM file as input to SVIM (see below).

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