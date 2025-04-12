## Tools used in this step

* [QUAST](https://github.com/ablab/quast) - It is used to evaluate the quality of genome assemblies as it gives a comprehensive set of metrics that help assess the accuracy, completeness, and contiguity of an assembled genome.

## Input for this step

`.fasta` files of the Canu assemblies, Flye assemblies and the reference genomes.

| **Strain** | **Polished Flye assembly**               | **Polished Canu assembly**               | **Reference genome** |
|------------|------------------------------------------|------------------------------------------|-----------------------|
| R7         | polished_SRR24413072_flye_assembly.fasta | polished_SRR24413072_canu_assembly.fasta | R7_genome.fasta       |
| HP126      | polished_SRR24413066_flye_assembly.fasta | polished_SRR24413066_canu_assembly.fasta | HP126_genome.fasta    |
| DV3        | polished_SRR24413081_flye_assembly.fasta | polished_SRR24413082_canu_assembly.fasta | DV3_genome.fasta      |

# The Process

QUAST is run on all 6 assemblies generated so far in this project, using the respective strain reference genomes. 

```
module load bioinfo-tools
module load quast

quast.py \
  assembly.fasta \
  -R reference_genome.fasta \
  -o output_dir/ \
  --threads 2
```

This would produce a set of files for each run. But there are two files of interest to determine the quality of these assemblies: `report.html`, which has all the metrics necessary to evaluate this assembly and `icarus.html`, which gives a side-by-side comparison between the assembly and the reference genome making it easy to see how much of the genome, the assembly has covered. 