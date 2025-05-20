In this step, the genomes of the wild-type strain and mutant hyperproducer strain is compared to see the mutations and genomic rearrangements which has happened during the several rounds of mutagenesis.

# Tools used in this step

* [BWA](https://bio-bwa.sourceforge.net/bwa.shtml) - BWA is a fast and memory-efficient tool for aligning short sequencing reads to a reference genome.
* [samtools](https://www.htslib.org/doc/samtools.html) - samtools is a suite of tools, used to work with SAM/BAM files which are prominently seen with read alignments. 
* [bcftools](https://samtools.github.io/bcftools/bcftools.html) - Coming from the lines of samtools, bcftools helps with processing and analyzing variant calls data in VCF and BCF formats, used for downstream variant analyses.
* [MUMmerplot](https://mummer4.github.io/manual/manual.html) - MUMmerplot is a tool used to visualize whole-genome alignments, allowing for easy identification of large-scale genomic differences such as rearrangements, duplications, or inversions between genomes. 
* [Mauve](https://darlinglab.org/mauve/user-guide/introduction.html) - It is a genome alignment tool that detects locally collinear blocks (LCBs) and rearrangements across multiple genomes. 

# Input for this step

<table>
  <thead>
    <tr>
      <th>File</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>polished_SRR24413072_processed_assembly.fasta</td>
      <td>Wild type (R7) genome</td>
    </tr>
    <tr>
      <td>polished_SRR24413066_canu_assembly.fasta</td>
      <td>Mutant hyperproducer (HP126) genome</td>
    </tr>
    <tr>
      <td>SRR24413065_1_paired.fastq.gz</td>
      <td rowspan="2">Short reads of HP126 mutant strain</td>
    </tr>
    <tr>
      <td>SRR24413065_2_paired.fastq.gz</td>
    </tr>
  </tbody>
</table>


# The Process

## SNP Analysis

First up, the short reads have to be mapped onto the reference genome by following the steps from [assembly polishing](https://github.com/mel-jo/probable-memory/wiki/Assembly-Polishing#the-process).

<details>
<summary>Code</summary>
<br>

```
#load the necessary modules

module load bioinfo-tools
module load bwa
module load samtools

#do indexing 
bwa index assembly.fasta

#does the mapping of short reads onto the genome
bwa mem assembly.fasta read_1.fastq.gz read_2.fastq.gz > aligned_reads.sam

#convert + sorting of alignments
samtools view -S -b aligned_reads.sam > aligned_reads.bam
samtools sort aligned_reads.bam -o aligned_reads_sorted.bam
samtools index aligned_reads_sorted.bam
```
</details>

Using the `.bam` and `.bam.bai` output files from mapping the mutant short reads onto the wild-type genome, bcftools can do variant calling. That can be done by using a two-part code connected by pipes, like this:

<details>
<summary>Code</summary>
<br>

```
module load bioinfo-tools
module load bcftools

bcftools mpileup -Ou -f assembly.fasta aligned_reads_sorted.bam | bcftools call -mv --ploidy 1 -Ob -o mutant.bcf   

#-Ou flag tells to pass uncompressed BCF to pipe
#-Ob flag saves the bcf output with given name
#--ploidy 1 is added since S. rimosus is haploid
```
</details>

First a raw base by base summary is built, where the variants which occur at each position is recorded using `mpileup`. It produces the depth at each base, what base was observed in each read and quality scores. Then using the data collected `mpileup`, `call` tries to determine if there is real evidence of mutation in the mutant strain. It simply applies statistical models to calculate genotype likelihood and decide if the difference is real. 

If the difference is real (statistically significant), a BCF/VCF record is made which is also labeled with depth (DP) and quality (QUAL). To save memory, the variant records are saved as `.bcf`, but to analyze them that file can be converted to a `.vcf` file which is more readable.

<details>
<summary>Code</summary>
<br>

```
bcftools view mutant.bcf > mutant.vcf
```
</details>

The variants recorded can also be filtered out with certain thresholds. For instance, variants which have a depth < 10 or quality < 20 were flagged as `LOWQUAL` here. 

<details>
<summary>Code</summary>
<br>

```
bcftools filter -s LOWQUAL -e 'QUAL<20 || INFO/DP<10' mutant.vcf > mutant_filtered.vcf
```
</details>

Inspecting an variant entry from `.vcf`, it would look like this:
```
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT
contig_3_pilon  15176   .       G       A       225.422 PASS    DP=204;VDB=0.16934;SGB=-0.693147;MQSBZ=0;MQ0F=0;AC=1;AN=1;DP4=0,0,73,80;MQ=60   GT:PL   1:255,0

```

At base 15176 on contig_3_pilon (the genome), the reference base G has been confidently replaced with A. 204 reads (depth - DP) support the call, all of them match the ALT allele. The call is high-quality (QUAL=225) and passes the filter applied. The genotype 1 also confirms this mutation.

## Genome alignment

MUMmerplot is used to do a global pairwise alignment to compare the mutant genome with the wild-type genome. This produces a dotplot which can be be used to roughly see the duplications and inversions which could have happened during mutagenesis.

<details>
<summary>Code</summary>
<br>

```
# Load modules
module load bioinfo-tools
module load MUMmer
module load Amber/20
module load ghostscript    

# Set input files and output directory
REF="hp126.fasta"   
QRY="r7.fasta"     
OUTDIR="mummer/"
PREFIX="R7_vs_HP126"
mkdir -p "$OUTDIR"

# Run MUMmer and generate plot
cd "$OUTDIR"
nucmer --prefix=$PREFIX $REF $QRY
delta-filter -1 ${PREFIX}.delta > ${PREFIX}.filter
mummerplot --fat --filter --postscript -p ${PREFIX}_plot ${PREFIX}.filter
ps2pdf ${PREFIX}_plot.ps ${PREFIX}_plot.pdf
```
</details>

![synteny_3](https://github.com/user-attachments/assets/ab67a35b-5ae8-4363-9b2f-5093336fa9ff)
