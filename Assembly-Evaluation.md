## Tools used in this step

* [QUAST](https://github.com/ablab/quast) - It is used to evaluate the quality of genome assemblies as it gives a comprehensive set of metrics that help assess the accuracy, completeness, and contiguity of an assembled genome.

## Input for this step

`.fasta` files of the assemblies from DNA long read (polished with DNA short reads) and the assemblies made only from DNA short reads.

<table>
  <tr>
    <th>Strain</th>
    <th>Files</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan="3">R7</td>
    <td>polished_SRR24413072_raw_assembly.fasta</td>
    <td>From raw long reads</td>
  </tr>
  <tr>
    <td>polished_SRR24413072_processed_assembly.fasta</td>
    <td>From Canu corrected long reads</td>
  </tr>
  <tr>
    <td>shortreads_assembly_SRR24413072.fasta</td>
    <td>From DNA short reads only</td>
  </tr>

  <tr>
    <td rowspan="3">HP126</td>
    <td>polished_SRR24413066_raw_assembly.fasta</td>
    <td>From raw long reads</td>
  </tr>
  <tr>
    <td>polished_SRR24413066_processed_assembly.fasta</td>
    <td>From Canu corrected long reads</td>
  </tr>
  <tr>
    <td>shortreads_assembly_SRR24413066.fasta</td>
    <td>From DNA short reads only</td>
  </tr>

  <tr>
    <td rowspan="3">DV3</td>
    <td>polished_SRR24413081_raw_assembly.fasta</td>
    <td>From raw long reads</td>
  </tr>
  <tr>
    <td>polished_SRR24413081_processed_assembly.fasta</td>
    <td>From Canu corrected long reads</td>
  </tr>
  <tr>
    <td>shortreads_assembly_SRR24413081.fasta</td>
    <td>From DNA short reads only</td>
  </tr>
</table>

# The Process

QUAST is run on all 9 assemblies generated so far in this project, using the respective strain reference genomes. 

```
module load bioinfo-tools
module load quast

quast.py \
  assembly.fasta \
  -R reference_genome.fasta \
  -o output_dir \
  --threads 8
```

This would produce a set of files for each run. But there are two files of interest to determine the quality of these assemblies: `report.html`, which has all the metrics necessary to evaluate this assembly and `icarus.html`, which gives a side-by-side comparison between the assembly and the reference genome making it easy to see how much of the genome, the assembly has covered. 