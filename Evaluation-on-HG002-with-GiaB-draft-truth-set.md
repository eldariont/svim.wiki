The Genome in a Bottle (GiaB) Consortium generated a draft SV truth set for the HG002 individual that we can use to evaluate the calling performance of SVIM. At this point, the truth set contains only deletions and insertions. Although SVIM detects three different types of insertions (novel element insertions, tandem and interspersed duplications), we can output all of them as insertions and compare against the insertions in the truth set. Below, we adapted a similar [evaluation](https://github.com/PacificBiosciences/sv-benchmark) by PacBio.

We analyze the [publicly available HG002 PacBio CCS dataset](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/) which we align to the reference with PacBio's minimap2 frontend [pbmm2](https://github.com/PacificBiosciences/pbmm2).

### Step by step

1) Create directory structure:
```sh
mkdir fastqs ref alns alns_merged svim_wd giab
```

2) Download GiaB truth set:
```sh
FTPDIR=ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/analysis/
curl -s ${FTPDIR}/NIST_SVs_Integration_v0.6/HG002_SVs_Tier1_v0.6.bed > giab/HG002_SVs_Tier1_v0.6.bed
curl -s ${FTPDIR}/NIST_SVs_Integration_v0.6/HG002_SVs_Tier1_v0.6.vcf.gz > giab/HG002_SVs_Tier1_v0.6.vcf.gz
curl -s ${FTPDIR}/NIST_SVs_Integration_v0.6/HG002_SVs_Tier1_v0.6.vcf.gz.tbi > giab/HG002_SVs_Tier1_v0.6.vcf.gz.tbi
```

3) Obtain truvari tool for performance evaluation (results shown for version 2.0.2):
```sh
pip install truvari==2.0.2
```

4) Download hg19 reference with decoys:
```sh
curl -s ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz > ref/human_hs37d5.fasta.gz
gunzip ref/human_hs37d5.fasta.gz
```

5) Download all `.fastq` files:
```sh
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180901_011437.Q20.fastq > fastqs/m54238_180901_011437.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180902_013549.Q20.fastq > fastqs/m54238_180902_013549.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180903_015530.Q20.fastq > fastqs/m54238_180903_015530.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180904_021549.Q20.fastq > fastqs/m54238_180904_021549.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180907_170406.Q20.fastq > fastqs/m54238_180907_170406.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180908_172515.Q20.fastq > fastqs/m54238_180908_172515.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180909_174539.Q20.fastq > fastqs/m54238_180909_174539.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180910_180559.Q20.fastq > fastqs/m54238_180910_180559.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180913_181445.Q20.fastq > fastqs/m54238_180913_181445.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180914_183539.Q20.fastq > fastqs/m54238_180914_183539.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180915_185611.Q20.fastq > fastqs/m54238_180915_185611.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180916_191625.Q20.fastq > fastqs/m54238_180916_191625.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180919_165326.Q20.fastq > fastqs/m54238_180919_165326.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180920_171425.Q20.fastq > fastqs/m54238_180920_171425.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180921_173448.Q20.fastq > fastqs/m54238_180921_173448.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180922_175520.Q20.fastq > fastqs/m54238_180922_175520.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180925_225123.Q20.fastq > fastqs/m54238_180925_225123.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180926_231301.Q20.fastq > fastqs/m54238_180926_231301.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54238_180927_233325.Q20.fastq > fastqs/m54238_180927_233325.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180921_232856.Q20.fastq > fastqs/m54328_180921_232856.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180922_235017.Q20.fastq > fastqs/m54328_180922_235017.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180924_001027.Q20.fastq > fastqs/m54328_180924_001027.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180925_003051.Q20.fastq > fastqs/m54328_180925_003051.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180926_222309.Q20.fastq > fastqs/m54328_180926_222309.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180927_224427.Q20.fastq > fastqs/m54328_180927_224427.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180928_230446.Q20.fastq > fastqs/m54328_180928_230446.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54328_180929_232524.Q20.fastq > fastqs/m54328_180929_232524.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54329_180924_222717.Q20.fastq > fastqs/m54329_180924_222717.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54329_180925_224838.Q20.fastq > fastqs/m54329_180925_224838.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54329_180926_230856.Q20.fastq > fastqs/m54329_180926_230856.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54329_180927_232921.Q20.fastq > fastqs/m54329_180927_232921.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54334_180924_221206.Q20.fastq > fastqs/m54334_180924_221206.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54334_180925_223328.Q20.fastq > fastqs/m54334_180925_223328.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54334_180926_225337.Q20.fastq > fastqs/m54334_180926_225337.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54334_180927_231334.Q20.fastq > fastqs/m54334_180927_231334.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54335_180924_221150.Q20.fastq > fastqs/m54335_180924_221150.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54335_180925_223313.Q20.fastq > fastqs/m54335_180925_223313.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54335_180926_225328.Q20.fastq > fastqs/m54335_180926_225328.Q20.fastq
curl -s ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_CCS_15kb/m54335_180927_231344.Q20.fastq > fastqs/m54335_180927_231344.Q20.fastq
```

6) Index reference prior to alignment:
```sh
pbmm2 index ref/human_hs37d5.fasta ref/human_hs37d5.mmi --preset CCS
```

7) Align each fastq file to the reference which can be done in parallel:
```sh
for i in fastqs/*.fastq; do
    FILENAME="${i#*fastqs/}"
    FILEPREFIX="${FILENAME%.*}"
    pbmm2 align $i ref/human_hs37d5.mmi "alns/hs37d5.${FILEPREFIX}.bam" --preset CCS \
                --sort --rg '@RG\tID:${FILEPREFIX}' --sample HG2
done
```

8) Merge alignment results into one big BAM file:
```sh
ls alns/*.bam > alns_merged/bam_list.fn
samtools merge -b alns_merged/bam_list.fn alns_merged/hs37d5.all.bam
samtools index alns_merged/hs37d5.all.bam
```

9) Run SVIM on BAM file (output duplications as insertions):
```sh
svim alignment --interspersed_duplications_as_insertions \
         --tandem_duplications_as_insertions \
         --max_sv_size 1000000 \
         svim_wd alns_merged/hs37d5.all.bam ref/human_hs37d5.fasta
```

10) Filter SVIM calls and remove low-scoring calls:
```sh
bcftools view -i "FILTER=='PASS' && QUAL > 6 && (ALT=='<DEL>' || ALT=='<INS>')" svim_wd/variants.vcf > svim_wd/variants.filtered.vcf
bgzip svim_wd/variants.filtered.vcf
tabix svim_wd/variants.filtered.vcf.gz
```

11) Compare to truth set:
```sh
truvari bench -f ref/human_hs37d5.fasta -b giab/HG002_SVs_Tier1_v0.6.vcf.gz\
                   --includebed giab/HG002_SVs_Tier1_v0.6.bed -o svim_eval --passonly\
                   -r 1000 -p 0.00 -c svim_wd/variants.filtered.vcf.gz
```

12) Parse results:
```sh
function sumsv() { cat $1 | grep ':' | tr -d ',' |sed "s/^[ \t]*//"| tr -d '"' |\
                   tr -d ' ' | tr ':' '\t' | awk '{ for (i=1; i<=NF; i++)  {
                     a[NR,i] = $i } } NF>p { p = NF } END { for(j=1; j<=p; j++)
                     { str=a[1,j]; for(i=2; i<=NR; i++){ str=str" "a[i,j]; } print str } }' |\
                   tail -n 1 | awk '{ printf "%1.4f\t%1.4f\t%1.4f\t%10.0f\n", $7,$5,$6,$3+$4 }';}
cat <(echo -e "Run\tF1\tPrecision\tRecall\tFP+FN")\
    <(for i in svim_eval; do printf $i"\t";sumsv $i/summary.txt;done) |\
    sed 's/svim_eval\///g;' | sort -k 2 -n | column -t
```

### Results

Measured with SVIM version 1.4.1 we obtain the following results:
```
Run        F1      Precision  Recall  FP+FN
svim_eval  0.9352  0.9291     0.9413  1258
```
