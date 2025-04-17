In this step, a comprehensive analysis is done to identify SNPs in the mutant strains by comparing the mutant strains (HP126 and DV3) short reads to the wild strain's genome. 

## Tools used in this step

* [BWA](https://bio-bwa.sourceforge.net/bwa.shtml) - BWA is a fast and memory-efficient tool for aligning short sequencing reads to a reference genome.
* [samtools](https://www.htslib.org/doc/samtools.html) - samtools is a suite of tools, used to work with SAM/BAM files which are prominently seen with read alignments. 
* [bcftools](https://samtools.github.io/bcftools/bcftools.html) - Coming from the lines of samtools, bcftools helps with processing and analyzing variant calls data in VCF and BCF formats, used for downstream variant analyses.

## Input for this step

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
      <td>Reference wild type (R7) genome assembly</td>
    </tr>
    <tr>
      <td>SRR24413065_1_paired.fastq.gz</td>
      <td rowspan="2">Short reads of HP126 mutant strain</td>
    </tr>
    <tr>
      <td>SRR24413065_2_paired.fastq.gz</td>
    </tr>
    <tr>
      <td>SRR24413080_1_paired.fastq.gz</td>
      <td rowspan="2">Short reads of DV3 mutant strain</td>
    </tr>
    <tr>
      <td>SRR24413080_2_paired.fastq.gz</td>
    </tr>
  </tbody>
</table>

## The Process

First up, the short reads have to be mapped onto the reference genome by following the steps from [assembly polishing](https://github.com/mel-jo/probable-memory/wiki/Assembly-Polishing#the-process).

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
