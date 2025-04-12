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

This would produce a set of files for each run. But there are two files of interest to determine the quality of these assemblies: `report.html`, which has all the metrics necessary to evaluate this assembly and `icarus.html`, has Icarus visualizer which gives a side-by-side comparison between the assembly and the reference genome making it easy to see how much of the genome, the assembly has covered. 

### R7 strain

| Metric                                | **Canu Assembly**                | **Flye Assembly**                |
|--------------------------------------|----------------------------------|----------------------------------|
| **Genome fraction (%)**              | 99.973                           | 99.93                            |
| **Duplication ratio**                | 1.009                            | 1.000                            |
| **Largest alignment**                | 4,910,723                        | 9,361,194                        |
| **Total aligned length**             | 9,410,713                        | 9,653,734                        |
| **# Misassemblies**                  | 1                                | 0                                |
| **Misassembled contig length**       | 39,376                           | 0                                |
| **# mismatches per 100 kbp**         | 0.34                             | 0.21                             |
| **# indels per 100 kbp**             | 0.98                             | 0.66                             |
| **# contigs**                        | 5                                | 2                                |
| **Largest contig**                   | 4,910,897                        | 9,361,194                        |
| **Total length**                     | 9,741,684                        | 9,653,734                        |

![image](https://github.com/user-attachments/assets/65f34a86-c9cf-4384-8b57-542780ae7f91)_Flye assembly - Most of the genome is covered but there is a small gap in middle between the contig (contig_pilon_3) spanning 4 kbp._

![image](https://github.com/user-attachments/assets/03f5b4f5-9935-4cb4-8517-b9406416a720)
_Canu assembly - Unlike with Flye assembly, there are no gaps. But there is a misassembly with by a contig._

All things considered, the Flye assembly is the better choice to proceed with for downstream analyses here because it is more contiguous compared to the Canu assembly. There is also no misassemblies seen in the Flye assembly, but the Canu assembly has one. Fewer mismatches and indels per 100 kbp in Flye, also implies better base-level accuracy in that assembly. Flye assembly’s duplication ratio is exactly 1.000, indicating there is no redundancy in the assembled regions. But on the other hand, Canu assembly has a slight overrepresentation (duplication ratio 1.009) which suggests minor over-assembly or unresolved repeats as seen above by `tig00000002_pilon`. 

### HP126 strain



