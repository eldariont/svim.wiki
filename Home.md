Welcome to the SVIM documentation!

_I'll try to keep this as up to date as possible. Please open an issue if you are missing any information on SVIM here._

## Basic usage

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

SVIM checks whether these tools are accessible before starting the alignment. If you don't have the tools installed, you can still pass a BAM file as input to SVIM (see below).

## Output

SVIM writes all its results into the given working directory (`my_sample` in our examples). Unlike many other SV callers, SVIM does not filter its output but writes out all SV calls and their respective scores. It is therefore **highly recommended to filter the variant calls** that SVIM produces based on these scores.

### Why does SVIM output all calls and even low-quality ones?

We are convinced that it is more user-friendly to output all variant calls and leave the filtering as a post-processing step. If the filtering would be done during runtime (e.g. controlled by a score cutoff parameter to SVIM), a modified filtering cutoff would require SVIM to be run again which takes considerably more time and effort than filtering the output file with all calls.

### What are the output files that SVIM creates in the working directory? 

There are four types of output files that SVIM produces:
- The log file: `SVIM_{date}_{time}.log`
- The SV calls in VCF format: `final_results.vcf`
- The SV calls in BED format: `candidates/candidates_*.bed`
- Intermediate signature clusters in BED format: `signatures/*.bed`

#### `SVIM_{date}_{time}.log`
Log file with runtime information (the same as the command line output)

#### `final_results.vcf`
Final SV calls of all types in VCF format. The calls are encoded as symbolic alleles (e.g. `<DEL>`) instead of actual nucleotides in the REF and ALT columns. The type of the variant is encoded in the ALT column and in the INFO field `SVTYPE`. SVIM outputs five different SVTYPEs: `DEL`, `INV`, `DUP:TANDEM`, `DUP:INT`, and `INS:NOVEL`. The QUAL column contains the [score](https://github.com/eldariont/svim/wiki#what-is-the-meaning-of-the-score-for-each-variant-call) of each call on a range between 0 and 100 (higher meaning better). Note that the scores are not phred-scaled (in contrast to what is defined in the VCF specification).

#### `candidates/candidates_*.bed`
Final SV calls in BED format to view in any text editor or IGV. For deletions (`candidates_deletions.bed`), inversions (`candidates_inversions.bed`) and novel element insertions (`candidates_novel_insertions.bed`), one BED file is written. For tandem and interspersed duplications, two files are written - one for the genomic origin (`candidate_tan_duplication_source.bed`, `candidate_int_duplication_source.bed`) and one for the genomic destination region (`candidate_tan_duplication_dest.bed`, `candidate_int_duplication_dest.bed`).

Each file has the same 7 columns:
- Chromosome
- Start coordinate
- End coordinate
- SV type, standard deviation of position across the cluster, standard deviation of span across the cluster
- Score
- [Interspersed duplications only] evidence for deleted region of origin found
- List of signatures in the cluster making up this candidate call (each consisting of chr, start, end, sv_type; signature_type, read)

These BED files contain all detected SVs, even low-quality calls and likely artifacts. See [below](https://github.com/eldariont/svim/wiki#what-is-the-meaning-of-the-score-for-each-variant-call) for information on how to filter the calls based on their score (fifth column).

#### `signatures/*.bed`
Signature clusters (output of the CLUSTER component) in BED format to view in any text editor or IGV.

### What is the meaning of the score for each variant call?

SVIM outputs a score between 0 and 100 for each variant call (a higher score meaning that the call is more trustworthy). You can find the scores in the QUAL column of the VCF output or in the 5th column of the BED files. The score is mainly based on the number of supporting reads. Additionally, the agreement between the supporting reads concerning the span and position of the SV is taken into account.
Since the publication of our manuscript, we changed the score formula to the formula described here. The current formula puts more emphasis on the number of supporting reads than on the other features.

### How do I filter the SV calls after running SVIM?

The filtering of variant calls is always a trade-off between precision and recall. Filtering more strictly usually increases precision and removes false positives but also decreases recall/sensitivity. Applying more lenient filtering has the opposite effect.

Generally, filtering the variant calls produced by SVIM is as easy as removing all calls with a score below a certain threshold, e.g. with `awk '{ if($1 ~ /^#/) { print $0 } else { if($6>=10) { print $0 } } } final_results.vcf'`.

Because the score depends on the number of supporting reads, its distribution varies with the sequencing coverage in the input. Therefore, we cannot make a general statement about suitable score cutoffs. For high-coverage datasets (>40x), we would recommend a threshold of 10-15. For low-coverage datasets, the threshold should be lower. 

A good approach could also be to select a cutoff that returns the expected or desired number of calls. A recent study by the Human Genome Structural Variation Consortium (HGSVC), for instance, estimated the average number of deletions and insertions per individual to be 12,680 and 18,919, respectively  (Chaisson et al., 2018, https://www.biorxiv.org/content/early/2018/06/13/193144).

## Development status/Work in progress (as of April 29, 2019)

* Supporting multi-threading
* Adding more unit tests
* Supporting joint SV calling and genotyping of trios