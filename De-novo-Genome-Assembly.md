## Overview

In this step, the genome (and the plasmid) of all the three S. rimosus strains are assembled, using both the raw long DNA reads and the Canu corrected DNA long reads. 

## Tools used in this step

* [Flye](https://github.com/mikolmogorov/Flye/tree/flye) : Flye is an efficient de novo genome assembler, optimized to work with noisier DNA long reads.

## Input for this step

`.fastq.gz` files of the raw DNA long reads and `.fasta.gz` files of the corrected DNA long reads. 

<table>
  <tr>
    <th>Strain</th>
    <th>File</th>
    <th>Type of read</th>
  <tr>
    <td rowspan="2">R7</td>
    <td>SRR24413072.fastq.gz</td>
    <td>Raw</td>
  </tr>
  <tr>
    <td>SRR24413072.correctedReads.fasta.gz</td>
    <td>Canu corrected</td>
  </tr>
  </tr>
  <tr>
    <td rowspan="2">HP126</td>
    <td>SRR24413066.fastq.gz</td>
    <td>Raw</td>
  </tr>
  <tr>
    <td>SRR24413066.correctedReads.fasta.gz</td>
    <td>Canu corrected</td>
  </tr>
  <tr>
    <td rowspan="2">DV3</td>
    <td>SRR24413081.fastq.gz</td>
    <td>Raw</td>
  </tr>
  <tr>
    <td>SRR24413081.correctedReads.fasta.gz</td>
    <td>Canu corrected</td>
  </tr>
</table>

## The Process

