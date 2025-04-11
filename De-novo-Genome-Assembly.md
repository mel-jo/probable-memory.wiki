# De novo Genome Assembly with DNA long reads

In this step, the genome (and the plasmid) of all the three S. rimosus strains are assembled, using the Canu corrected DNA long reads. 

## Tools used in this step

* [Flye](https://github.com/mikolmogorov/Flye/tree/flye) : Flye is an efficient de novo genome assembler, optimized to work with noisier DNA long reads.
* [Bandage](https://github.com/rrwick/Bandage/wiki) : It’s a GUI-based tool which can be used to visualize assembly graphs. 

## Input for this step

`.fasta.gz` files of the corrected DNA long reads. 

| **Strain** | **File**                             |
|------------|--------------------------------------|
| R7         | SRR24413072.correctedReads.fasta.gz  |
| HP126      | SRR24413066.correctedReads.fasta.gz	 |
| DV3        | SRR24413081.correctedReads.fasta.gz	 |

## The Process

Using Flye, the DNA long reads are de nove assembled. Depending on the type of DNA long reads used, the flag `--nano-corr` or `--nano-raw` will be used. 

```
# load the necessary modules

module load bioinfo-tools
module load Flye

#genome size is picked by roughly estimating it from a collection of S. rimosus genome assemblies at NCBI

flye --nano-corr sample_correctedReads.fasta.gz \
      --out-dir sample_assembly/ \
      --genome-size 9.6m \
      --threads 2

```
Each assembly will produce a `assembly_graph.gfa` file, which is a graphical representation of the assembly. It can be viewed after converting the file to something viewable, like a `.png` file using Bandage. 

```
Bandage image assembly_graph.gfa assembly_graph.png
```

| Strain | Assembly from Canu corrected DNA long reads |
|--------|---------------------------------------------|
| R7     | <img src="https://github.com/user-attachments/assets/1f68f041-5bfd-4186-961b-bc879f782915" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_3</code> – 9,356,146 bp (cov: 40, mult: 1)<br>• <code>contig_2</code> – 292,392 bp (cov: 73, mult: 2)</sub> |
| HP126  | <img src="https://github.com/user-attachments/assets/dfcd5af5-c4ea-48eb-8abc-205fcac4a8bd" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_1</code> – 6,969,382 bp (cov: 39, mult: 1)<br>• <code>contig_4</code> – 1,032,043 bp (cov: 40, mult: 1)<br>• <code>contig_3</code> – 550,818 bp (cov: 88, mult: 2)<br>• <code>contig_2</code> – 170,280 bp (cov: 62, mult: 1)</sub> |
| DV3    | <img src="https://github.com/user-attachments/assets/34758d74-f12b-4256-96c2-117a9289804c" width="600"><br><sub><b>Contigs:</b><br>• <code>contig_1</code> – 6,973,577 bp (cov: 35, mult: 1)<br>• <code>contig_4</code> – 1,058,229 bp (cov: 73, mult: 2)<br>• <code>contig_3</code> – 550,795 bp (cov: 109, mult: 3, repeat)<br>• <code>contig_2</code> – 170,282 bp (cov: 45, mult: 1)</sub> |

## Output files from this step

After assembly is done, there are a lot of files generated. The main files of interest are :

| File               | Description                                                                                |
|--------------------|--------------------------------------------------------------------------------------------|
| assembly.fasta     | Final raw assembled contigs                                                                |
| assembly_info.txt  | Contains the data about all the assembled contigs like length, coverage, circularity etc., |
| assembly_graph.gfa | Graph-based representation of the assembly                                                 |