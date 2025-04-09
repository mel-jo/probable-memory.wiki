## Overview

In this step, the genome (and the plasmid) of all the three S. rimosus strains are assembled, using both the raw long DNA reads and the Canu corrected DNA long reads. 

## Tools used in this step

* [Flye](https://github.com/mikolmogorov/Flye/tree/flye) : Flye is an efficient de novo genome assembler, optimized to work with noisier DNA long reads.
* [Bandage](https://github.com/rrwick/Bandage/wiki) : It’s a GUI-based tool which can be used to visualize assembly graphs.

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

Using Flye, the DNA long reads are de nove assembled. Depending on the type of DNA long reads used, the flag `--nano-corr` or `--nano-raw` will be used. 

```
# load the necessary modules

module load bioinfo-tools
module load Flye

# iterate through the list and assemble
#genome size is picked by roughly estimating it from a collection of S. rimosus genome assemblies at NCBI

for sample in SRR24413066 SRR24413072 SRR24413081
do

# for corrected reads

  flye --nano-corr /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_long_reads/${sample}/${sample}.correctedReads.fasta.gz \
       --out-dir /proj/uppmax2025-3-3/nobackup/work/melvi/assembly/processed/${sample} \
       --genome-size 9.6m \
       --threads 8

# for raw reads

  flye --nano-raw /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/${sample}.fastq.gz \
       --out-dir /proj/uppmax2025-3-3/nobackup/work/melvi/assembly/raw/${sample} \
       --genome-size 9.6m \
       --threads 8
done 
```

## Output files from this step

After assembly is done, there are a lot of files generated. The main files of interest are :

| File               | Description                                                                                |
|--------------------|--------------------------------------------------------------------------------------------|
| assembly.fasta     | Final raw assembled contigs                                                                |
| assembly_info.txt  | Contains the data about all the assembled contigs like length, coverage, circularity etc., |
| assembly_graph.gfa | Graph-based representation of the assembly                                                 |