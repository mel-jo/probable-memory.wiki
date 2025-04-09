Assembly polishing is done to correct any errors left in the assembly by using DNA short reads as a reference. It is done in two stages. First, the trimmed DNA short reads are mapped onto the genome assemblies produced by Flye, and then the assemblies are polished from the results of mapping. 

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

```
bwa mem assembly.fasta read_1.fastq.gz read_2.fastq.gz > aligned_reads.sam
```

Then the resulting `.sam` file is converted to a `.bam` file, as it makes the file smaller and easier to process. The `.bam` file is also sorted and indexed into a `.bam.bai` file, as the `.bam.bai` index file make it easier for the downstream tools to access regions of `.bam` quickly, rather than parsing through the file every time. 

```
samtools view -S -b aligned_reads.sam > aligned_reads.bam
samtools sort aligned_reads.bam -o aligned_reads_sorted.bam
samtools index aligned_reads_sorted.bam
```

# Polishing

## Tools used in this step
* [Pilon](https://github.com/broadinstitute/pilon/wiki) - Pilon uses aligned short reads to fix base errors, correct indels, fill gaps, improve sequence accuracy etc., It works by checking how well the reads match the assembly, then makes corrections based on consensus.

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

`.bam` and `.bam.bai` files generated from mapping.

<table>
  <tr>
    <th>Strain</th>
    <th>Files</th>
  </tr>
  <tr>
    <td rowspan="2">R7</td>
    <td>aligned_reads_SRR24413072_sorted.bam</td>
  </tr>
  <tr>
    <td>aligned_reads_SRR24413072_sorted.bam.bai</td>
  </tr>
  <tr>
    <td rowspan="2">HP126</td>
    <td>aligned_reads_SRR24413066_sorted.bam</td>
  </tr>
  <tr>
    <td>aligned_reads_SRR24413066_sorted.bam.bai</td>
  </tr>
  <tr>
    <td rowspan="2">DV3</td>
    <td>aligned_reads_SRR24413081_sorted.bam</td>
  </tr>
  <tr>
    <td>aligned_reads_SRR24413081_sorted.bam.bai</td>
  </tr>
</table>

## The Process

Pilon goes through the assembly and then the aligned reads in `.bam` file to scan for mismatches, low-confidence regions etc. If a lot of reads disagree with a specific position in the assembly, Pilon corrects it. 

```
module load bioinfo-tools
module load pilon

java -Xmx16G -jar $PILON_HOME/pilon.jar \
  --genome assembly.fasta \
  --frags aligned_reads_sorted.bam \
  --output polished_assembly \
  --threads 8
```

## Output in this step 

`.fasta` file of the polished assemblies. 