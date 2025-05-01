In this step, the RNA short reads will be mapped onto the assembled wild type (R7) strain and a differential analysis to see the changes in expression of genes between the mutant strains is done. 

# Tools used in this step

* [BWA](https://bio-bwa.sourceforge.net/bwa.shtml) - BWA is a fast and memory-efficient tool for aligning short sequencing reads to a reference genome.
* [samtools](https://www.htslib.org/doc/samtools.html) - samtools is a suite of tools, used to work with SAM/BAM files which are prominently seen with read alignments.
* [featureCounts](https://subread.sourceforge.net/featureCounts.html) - A part of the subread package, it is a tool used to count reads which map to genomic features like genes, primarily for RNA-seq data.
* [DESeq2](https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf) - An R package for analyzing count-based RNA-seq data, it identifies differentially expressed genes using negative binomial GLMs.
* [edgeR](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf) - This is another R package with the same capabilities as DESeq2 but is used in this step for filtering out poorly expressed genes. 
* [apeglm](https://bioconductor.org/packages/release/bioc/html/apeglm.html) - It an R package, indirectly called on by DESeq2 to perform shrinkage of log2 fold changes, which improves the reliability differential expression results.

# Input for this step

`.fasta` file of the wild type strain's (R7) assembly - polished_SRR24413072_flye_assembly.fasta

RNA short reads are collected in triplicates from the three strains.

<table border="1">
  <tr>
    <th>Strain</th>
    <th>Sample</th>
    <th>Strand</th>
    <th>File</th>
  </tr>
  <tr>
    <td rowspan="6">R7</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516464_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516464_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516463_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516463_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516462_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516462_2.fastq.gz</td>
  </tr>

  <tr>
    <td rowspan="6">HP126</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516461_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516461_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516460_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516460_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516459_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516459_2.fastq.gz</td>
  </tr>

  <tr>
    <td rowspan="6">DV3</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516458_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516458_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516457_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516457_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516456_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516456_2.fastq.gz</td>
  </tr>
</table>

# The Process

The same [mapping step from Assembly Polishing](https://github.com/mel-jo/probable-memory/wiki/Assembly-Polishing#the-process) is done here, but this time all the RNA reads will be mapped onto the wildtype strain's assembly.  

```
#load the necessary modules
module load bioinfo-tools
module load bwa
module load samtools

#do indexing 
bwa index assembly.fasta

#does mapping and pipes it down to also have mapped reads sorted and saved as .bam file
bwa mem -t 2 assembly.fasta read_1.fastq.gz read_2.fastq.gz | samtools sort -@ 2 -o aligned_reads_sorted.bam
```

The resulting `.bam` files generated for each RNA-seq (paired) sample will be used by featureCounts to calculate the number of reads from each sample which map onto the genes present in the wild type strain. 

```
module load bioinfo-tools
module load subread

featureCounts -T 2 -p \
  -a R7_genome_annotation.gff \
  -o featurecounts_matrix.txt \
  -g ID -t CDS \
  *Aligned.sortedByCoord.out.bam
```

There will be two files as output from this. 
* An summary file gives a count of reads which got assigned to a gene and reads which did not get assigned to any gene due to various reasons like not getting mapped, poor mapping quality, ambiguity, read getting mapped to multiple places etc., 
* A text file containing a large matrix