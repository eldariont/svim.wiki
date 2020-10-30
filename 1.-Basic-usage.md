SVIM consists of four major steps:
- COLLECT detects signatures for SVs in long read alignments
- CLUSTER merges signatures that come from the same SV
- COMBINE combines clusters from different genomic regions and classifies them into distinct SV types
- GENOTYPE uses alignments spanning SVs to determine their genotype

SVIM can process two types of input. Firstly, it can **detect SVs from existing read alignments** in SAM/BAM format. Alternatively, it can **detect SVs from raw reads** by aligning them to a given reference genome first.

### SAM/BAM input
SVIM accepts read alignments in indexed BAM format. The read alignments need to be sorted by coordinate, e.g. with `samtools sort`. For genotyping, a BAM index (*.bam.bai) is required which can be generated using `samtools index`.

To start with a BAM file:
```
svim alignment my_sample my_alignments.bam my_genome.fa
svim alignment -h #display all parameters
```

### Read input
SVIM also accepts uncompressed and gzipped FASTA or FASTQ files or a file list as input. The input file has to have one of the following supported file endings:
- FASTA: .fa, .fasta, .FA, .fa.gz, .fa.gzip, .fasta.gz, .fasta.gzip 
- FASTQ: .fq, .fastq, .FQ, .fq.gz, .fq.gzip, .fastq.gz, .fastq.gzip
- file list: .fa.fn, fq.fn

To start with reads in a FASTA file:
```
svim reads my_sample my_reads.fa my_genome.fa                        # align PacBio reads with ngmlr, then call SVs
svim reads --nanopore my_sample my_reads.fa my_genome.fa             # align Nanopore reads with ngmlr, then call SVs
svim reads --aligner minimap2 my_sample my_reads.fa my_genome.fa     # align PacBio reads with minimap2, then call SVs
svim reads --min_mapq 30 my_sample my_reads.fa my_genome.fa          # Use only high-quality alignments for SV calling (minimum mapping quality of 30)
svim reads -h #display all parameters
```

To align the reads to the reference genome, SVIM needs the following tools to be installed and in the PATH:
- gunzip (for gzipped files)
- ngmlr
- minimap2
- samtools (for sorting and indexing the BAM output)

SVIM checks whether these tools are accessible before starting the alignment. If you don't have the tools installed, you can still pass a BAM file as input to SVIM (see above).