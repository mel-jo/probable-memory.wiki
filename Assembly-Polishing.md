Assembly polishing is done in two stages. First, the trimmed DNA short reads are mapped onto the genome assemblies produced by Flye, and then the assemblies are polished from the results of mapping. 

# Mapping

## Tools used in this step

* [BWA](https://bio-bwa.sourceforge.net/bwa.shtml) - BWA is a fast and memory-efficient tool for aligning short sequencing reads to a reference genome.
* [samtools](https://www.htslib.org/doc/samtools.html) - samtools is a suite of tools, used to work with SAM/BAM files which are prominently seen with read alignments. 

## Input for this step 

`.fasta` files of the assemblies generated from Flye

<table>
  <tr>
    <th>Strain</th>
    <th>File</th>
    <th>Description</th>
  <tr>
    <td rowspan="2">R7</td>
    <td>SRR24413072_raw_assembly.fasta</td>
    <td>Assembly made from raw DNA long reads</td>
  </tr>
  <tr>
    <td>SRR24413072_processed_assembly.fasta</td>
    <td>Assembly made from Canu corrected DNA long reads</td>
  </tr>
  </tr>
  <tr>
    <td rowspan="2">HP126</td>
    <td>SRR24413066_raw_assembly.fasta</td>
    <td>Assembly made from raw DNA long reads</td>
  </tr>
  <tr>
    <td>SRR24413066_processed_assembly.fasta</td>
    <td>Assembly made from Canu corrected DNA long reads</td>
  </tr>
  <tr>
    <td rowspan="2">DV3</td>
    <td>SRR24413081_raw_assembly.fasta</td>
    <td>Assembly made from raw DNA long reads</td>
  </tr>
  <tr>
    <td>SRR24413081_processed_assembly.fasta</td>
    <td>Assembly made from Canu corrected DNA long reads</td>
  </tr>
</table>

`.fastq.gz` files of the processed DNA short reads.

<table>
  <tr>
    <th>Strain</th>
    <th>File</th>
  </tr>
  <tr>
    <td rowspan="2">HP126</td>
    <td>SRR24413065_1_paired.fastq.gz</td>
  </tr>
  <tr>
    <td>SRR24413065_2_paired.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">R7</td>
    <td>SRR24413071_1_paired.fastq.gz</td>
  </tr>
  <tr>
    <td>SRR24413071_2_paired.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">DV3</td>
    <td>SRR24413080_1_paired.fastq.gz</td>
  </tr>
  <tr>
    <td>SRR24413080_2_paired.fastq.gz</td>
  </tr>
</table>

## The Process

First up, the assemblies have to be prepared by indexing the assembly into a compressed, searchable version of the assembly. This makes it easier for BWA to find where each short read might align in the assembly, down the line. 

```
#load the necessary modules

module load bioinfo-tools
module load bwa
module load samtools

#do indexing 

bwa index assembly.fasta
```

This step produces 5 different files - `.amb`, `ann`, `.bwt`, `.pac`, `.sa`. All of these files will be used by BWA during alignment. Now, the reads can be aligned to the assembly. Here BWA takes each read pair and tries to find the best match on the assembly, as it compares the reads to the index and calculates where the read likely originated. The results are saved in a `.sam` file. 