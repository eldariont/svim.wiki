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
SVIM also accepts read alignments in BAM format. Currently, read alignments need to be sorted by read name (`samtools sort -n`).

To start with a BAM file:
```
python SVIM.py alignment my_sample my_alignments.bam
python SVIM.py alignment -h #display all parameters
```
## Output

SVIM writes all its results into the given working directory (`my_sample` in our examples).

### `SVIM_{date}_{time}.log`
Log file with runtime information (similar to command line output)

### `candidates/candidates_*.bed`
Final SV calls in BED format to view in any text editor or IGV. For deletions (`candidates_deletions.bed`), inversions (`candidates_inversions.bed`) and novel element insertions (`candidates_novel_insertions.bed`), one BED file is written. For tandem and interspersed duplications, two files are written - one for the genomic origin (`candidate_tan_duplication_source.bed`, `candidate_int_duplication_source.bed`) and one for the genomic destination region (`candidate_tan_duplication_dest.bed`, `candidate_int_duplication_dest.bed`).

Each file has the same 7 columns:
- Chromosome
- Start coordinate
- End coordinate
- SV type, standard deviation of position across the cluster, standard deviation of span across the cluster
- Score
- [Interspersed duplications only] evidence for deleted region of origin found
- List of signatures in the cluster making up this candidate call (each consisting of chr, start, end, sv_type; signature_type, read)

These BED files contain all detected SVs, even low-quality calls and likely artifacts. Therefore, the calls should be filtered based on their score (fifth column). For whole-genome analysis of a 53x coverage PacBio dataset, we found that a score cutoff around 40 produces a realistically sized callset. For lower coverage datasets, a lower cutoff should be chosen to produce more calls although this also leads to lower precision.

### `final_results.vcf`
Final SV calls of all types in VCF format

### `signatures/*.bed`
Signature clusters (output of the CLUSTER component) in BED format to view in any text editor or IGV.

## Development status/Work in progress (as of December 10, 2018)

* Genotyping of SVs
* Joint SV calling and genotyping of trios