# De novo Genome Assembly with DNA long reads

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
Each assembly will produce a `assembly_graph.gfa` file, which is a graphical representation of the assembly. It can be viewed after converting the file to something viewable, like a `.png` file using Bandage. 

```
Bandage image assembly_graph.gfa assembly_graph.png
```

| Strain | Assembly from Raw DNA long reads | Assembly from Canu corrected DNA long reads |
|--------|----------------------------------|---------------------------------------------|
| R7     | <img src="https://github.com/user-attachments/assets/c37934ef-b47a-4405-bb63-f8b4e3c10417" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_3</code> – 9,355,310 bp (cov: 227, mult: 1)<br>• <code>contig_1</code> – 292,402 bp (cov: 377, mult: 2)</sub> | <img src="https://github.com/user-attachments/assets/1f68f041-5bfd-4186-961b-bc879f782915" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_3</code> – 9,356,146 bp (cov: 40, mult: 1)<br>• <code>contig_2</code> – 292,392 bp (cov: 73, mult: 2)</sub> |
| HP126  | <img src="https://github.com/user-attachments/assets/77059181-5af5-4b2b-a2b5-64d6ba8d452c" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_1</code> – 6,991,789 bp (cov: 168, mult: 1)<br>• <code>contig_4</code> – 1,053,786 bp (cov: 167, mult: 1)<br>• <code>contig_3</code> – 550,785 bp (cov: 340, mult: 2, repeat)<br>• <code>contig_2</code> – 170,369 bp (cov: 244, mult: 1)</sub> | <img src="https://github.com/user-attachments/assets/dfcd5af5-c4ea-48eb-8abc-205fcac4a8bd" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_1</code> – 6,969,382 bp (cov: 39, mult: 1)<br>• <code>contig_4</code> – 1,032,043 bp (cov: 40, mult: 1)<br>• <code>contig_3</code> – 550,818 bp (cov: 88, mult: 2)<br>• <code>contig_2</code> – 170,280 bp (cov: 62, mult: 1)</sub> |
| DV3    | <img src="https://github.com/user-attachments/assets/af4162d9-9354-4f4d-856b-1edabf4987a1" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_2</code> – 7,004,546 bp (cov: 93, mult: 1)<br>• <code>contig_3</code> – 1,032,000 bp (cov: 197, mult: 2, repeat)<br>• <code>contig_4</code> – 550,827 bp (cov: 291, mult: 2, repeat)<br>• <code>contig_1</code> – 192,132 bp (cov: 118, mult: 1)</sub> | <img src="https://github.com/user-attachments/assets/34758d74-f12b-4256-96c2-117a9289804c" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_1</code> – 6,973,577 bp (cov: 35, mult: 1)<br>• <code>contig_4</code> – 1,058,229 bp (cov: 73, mult: 2)<br>• <code>contig_3</code> – 550,795 bp (cov: 109, mult: 3, repeat)<br>• <code>contig_2</code> – 170,282 bp (cov: 45, mult: 1)</sub> |

## Output files from this step

After assembly is done, there are a lot of files generated. The main files of interest are :

| File               | Description                                                                                |
|--------------------|--------------------------------------------------------------------------------------------|
| assembly.fasta     | Final raw assembled contigs                                                                |
| assembly_info.txt  | Contains the data about all the assembled contigs like length, coverage, circularity etc., |
| assembly_graph.gfa | Graph-based representation of the assembly                                                 |

# De novo Genome Assembly with DNA short reads

The Illumina DNA short reads can also be used to build assemblies, using SPades. 

## Tools used in this step

* [SPades](https://ablab.github.io/spades/) : SPades is a de Bruijn graph-based assembler, mainly for short reads data (like Illumina).
* [Bandage](https://github.com/rrwick/Bandage/wiki) : It’s a GUI-based tool which can be used to visualize assembly graphs. 

## Input for this step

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

SPades is used to assemble the genome with the trimmed DNA short reads. But before that, SPades has to be loaded via Conda. 

```
# creating the conda environment with spades in it
conda create -n spades_env -c bioconda -c conda-forge spades=3.15.5

# Load modules
module load conda
ENV=spades_env

conda run -n $ENV spades.py \
-1 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413065_1_paired.fastq.gz \
-2 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413065_2_paired.fastq.gz \
-o /proj/uppmax2025-3-3/nobackup/work/melvi/assembly/shortDNA_assemblies/SRR24413066

conda run -n $ENV spades.py \
-1 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413071_1_paired.fastq.gz \
-2 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413071_2_paired.fastq.gz \
-o /proj/uppmax2025-3-3/nobackup/work/melvi/assembly/shortDNA_assemblies/SRR24413072

conda run -n $ENV spades.py \
-1 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413080_1_paired.fastq.gz \
-2 /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/SRR24413080_2_paired.fastq.gz \
-o /proj/uppmax2025-3-3/nobackup/work/melvi/assembly/shortDNA_assemblies/SRR24413081
```

Bandage is used again to visualize the assemblies produced from SPades, but the assemblies are extremely jagged and confusing with no clear cut contigs unlike how it was from the assemblies produced from the long reads. 

| Strain | Assembly from corrected DNA short reads                                                           |
|--------|---------------------------------------------------------------------------------------------------|
| R7     | <img src="https://github.com/user-attachments/assets/fb90b801-6c0d-46fc-af10-766f2b3ceade" width="600"> |
| HP126  | <img src="https://github.com/user-attachments/assets/7c14554b-6fe3-4366-a3dc-099f1df4301d" width="600"> |
| DV3    | <img src="https://github.com/user-attachments/assets/5db8e03c-5bb0-4969-8793-1d1a12030d7b" width="600"> |

## Output files from this step

| File                  | Description                              |
|-----------------------|------------------------------------------|
| contigs.fasta         | Final assembly                           |
| assembly_graph.fastg	 | Assembly graph viewable after converting |
