Annotation helps give biological meaning to raw DNA sequences. 

## Tools used in this step 

* [Prokka](https://github.com/tseemann/prokka) - Prokka is used to annotate (usually) prokaryotic genomes, providing both structural and basic functional annotations.
* [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2.1.5-to-v2.1.12) - It can perform deeper functional annotation by assigning orthologs from the eggNOG database.

## Input for this step

`.fasta` files of the final assemblies and `.gbff` files of the reference annotated genome [procured from NCBI](https://github.com/mel-jo/probable-memory/wiki/Annotation#approach-2-refined-prokka-for-improved-structural-and-functional-annotation), for each strain. 

<table>
  <thead>
    <tr>
      <th>Strain</th>
      <th>Assembly</th>
      <th>Reference Genome</th>
      <th>Common Reference Genome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>R7</td>
      <td>polished_SRR24413072_flye_assembly.fasta</td>
      <td>R7_reference_annotation_GCF_022760195.1.gbff</td>
      <td rowspan="3">ATCC_10970_reference_annotation_GCF_000331185.2.gbff</td>
    </tr>
    <tr>
      <td>HP126</td>
      <td>polished_SRR24413066_canu_assembly.fasta</td>
      <td>HP126_reference_annotation_GCF_024218735.1.gbff</td>
    </tr>
    <tr>
      <td>DV3</td>
      <td>polished_SRR24413081_canu_assembly.fasta</td>
      <td>DV3_reference_annotation_GCF_024223055.1.gbff</td>
    </tr>
  </tbody>
</table>


## The Process

In this step, three different approaches are used to annotate the best assembly chosen for each strain. 

### Approach 1: Naive Prokka for structural annotation

This approach is done as a baseline where each assembly is annotated using Prokka without giving any external reference to work with. In this mode, Prokka relies completely on its internal databases and gene prediction algorithms to identify the coding sequences (CDS) and assign gene product names. It uses an inbuilt tool called Prodigal which runs through the assembly and find all the potential CDS's. Then Prokka converts these CDS into amino acids and matches them to its internal databases. If there is a CDS it cannot find a match for, that CDS gets marked as a hypothetical protein.

In this approach, it is expected that a significant proportion of proteins/CDS's end up being labelled as hypothetical proteins. 

<details>
<summary>Code</summary>
<br>

```
module load bioinfo-tools
module load prokka

prokka --outdir annotation/prokka/naive/ \
       --prefix naive_NNN_strain \
       --cpus 2 \
       --force \       #use this flag if output directory already exists
       assembly.fasta
```

</details>

### Approach 2: Refined Prokka for improved structural and functional annotation

To enhance the quality of annotation and reduce the number of uncharacterized "hypothetical" proteins, Prokka is run in a refined mode using a closely related reference annotation as input via the `--proteins` flag. This approach allows Prokka to prioritize functional annotations based on a trusted external protein set, helping to improve consistency and accuracy of predicted gene products. 

In this approach, well-annotated reference genomes were sourced from the NCBI Datasets repository. Specifically, four reference genomes were used: 
* Three submitted by the authors of Beganovic et al., corresponding to the strains R7, HP126, and DV3, ensuring strain-specific refinement.
* One additional genome from the type strain _Streptomyces rimosus_ ATCC 10970.

The first three were used to assess how well Prokka performs when guided by strain-specific annotations in comparison to naive Prokka, while the ATCC 10970 genome simulates a real-world scenario where a novel assembly must be annotated using a related but non-identical public reference.

Note 1: Technically, the R7 strain used in this project is just the ATCC 10970 strain. 

Note 2: When parsing through the NCBI datasets repo to find a reference genome, the results must be filtered to have complete assemblies which are annotated by NCBI RefSeq. After a genome is chosen, download the file which will have both sequence and annotation (.gbff). 

<details>
<summary>Code</summary>
<br>

```
module load bioinfo-tools
module load prokka

prokka --outdir annotation/prokka/refined \
       --prefix refined_NNN_strain \
       --cpus 2 \
       --proteins reference_annotation.gbff \
       --force \       #use this flag if output directory already exists
       assembly.fasta
```
</details>

### Approach 3: eggNOG-mapper for deeper functional annotation

Whilst Naive and refined Prokka focus primarily on structural annotation whilst also attempting to do some basic functional annotation by assigning product names based on its internal databases or reference proteins, it is limited in scope and often results in a high number of "hypothetical proteins". In contrast, eggNOG-mapper performs dedicated functional annotation by using orthology relationships across a vast database of gene families. 

In the naive Prokka approach, the potential coding sequences in the genome are identified and translated into amino acids. These sequences are saved in the `.faa` file. eggNOG-mapper takes that file as input, and looks for the closest matching ortholog in its database for each sequence and then assigns several things like Functional names GO terms, KEGG pathways, COG functional categories etc.,

<details>
<summary>Code</summary>
<br>

```
module load bioinfo-tools
module load eggNOG-mapper

emapper.py -i naive_NNN_strain.faa \
           -o NNN_strain_emapper \
           --itype proteins \
           --cpu 2 \
           --output_dir annotation/eggnog
```
</details>


## Interpretation and Output

The main reason for running annotation with three different approaches was to see how genome interpretation is influenced when different strategies are used. One way to evaluate this is by seeing how much of the CDS were marked as hypothetical proteins in naive Prokka, and how much of these proteins were recovered from using refined Prokka and eggNOG-mapper. The numbers we need to work this out can be fetched by running some `grep` and `awk` commands on the `.faa` output files from both prokka approaches and the `.annotation` output files from eggNOG-mapper.

### Parsing through the `.faa` file from Prokka

There are two metrics needed to be fetched from the `.faa` file - the total number of CDS found by Prokka and the number of CDS's marked as hypothetical proteins. Opening a `.faa` file, it would look like this:

```
>LFKIGPHB_00001 hypothetical protein
MGAVLVTLADWTAQRVSGTGILPVGVITGVGGGAYLAWLLFLERRSGKV
>LFKIGPHB_00002 Tol-Pal system protein TolB
MPSLSADGRVVAFASQATTFAPDSVKYRPQVFWKDLRTGALARVTARDVGAPADAWTDEA
GISVRDLETGRTRRVQAPGTGRHGPPAPDAQARRIAFSSWATDLVPGDTNDTEDVFLLCR
>LFKIGPHB_00003 hypothetical protein
MTSMNRLHQWICSSDKWARGVERSLLPWALDGVEPGAATLEIGPGYGATTRVLERRVPGR
LSVLEVDADFAKDLQETYGERVEVVHGDGTSMPFPDGGFDTVVCFTMLHHVPSPEQQDRL
GRFRFRAVRGR
>LFKIGPHB_00004 HTH-type transcriptional regulator NimR
MLGTAEDVHHEVAARVGYASPSAFVAAFRRVVGVPPGVYFSP
>LFKIGPHB_00005 Haloalkane dehalogenase
MNDYVDTAALRIAYDVSGPPDGRPVVAVHGWPDDIHCWDGVLPYLHRAGCRVHRPYLRGF
VPTLVLH
```

Each translated protein is labelled with `>` followed by the name of the protein or as a hypothetical protein. This can be used to calculate what is needed. 
<details>
<summary>Code</summary>
<br>

```
# total proteins
grep -c "^>" "file.faa"

# hypothetical proteins
grep -ci "hypothetical protein" "file.faa"
```
</details>

To look at how much of the hypothetical proteins eggNOG-mapper has resolved, the gene-IDs of those hypothetical proteins needs to be retrieved from the `.faa` file of naive Prokka. 

<details>
<summary>Code</summary>
<br>

```
grep -i "^>.*hypothetical protein" file.faa | cut -d " " -f1 | sed 's/^>//' > hypo_ids.txt    #the gene-ids are saved in hypo_ids.txt file
```
</details>

### Parsing through the `.annotation` file from eggNOG-mapper

The `.annotation` file is a tab delimited file which is much more detailed with columns which contains functional information for each predicted protein. It includes gene descriptions, GO terms, KEGG pathways, COG categories, enzyme codes, and orthology assignments — making it the primary output used for downstream functional analysis.

```
# column headers

#query	seed_ortholog	evalue	score	eggNOG_OGs	max_annot_lvl	COG_category	Description	Preferred_name	GOs	EC	KEGG_ko	KEGG_Pathway	KEGG_Module	KEGG_Reaction	KEGG_rclass	BRITE	KEGG_TC	CAZy	BiGG_Reaction	PFAMs
```
A `grep + awk` command can be used to count how many hypothetical proteins marked by Prokka received meaningful functional annotations from eggNOG-mapper. Specifically, it filters for proteins that were assigned GO terms (column 10), KEGG orthologs (column 12), or KEGG pathways (column 13). The final count reflects the number of “rescued” hypothetical proteins with at least one known biological function.

<details>
<summary>Code</summary>
<br>

```
grep -F -f hypo_ids.txt sample.annotations | awk -F"\t" '$10 != "" || $12 != "" || $13 != "" {print $1}' | sort -u | wc -l
```

</details>

Putting everything in together:

| **Strain** | **Total CDS predicted by Prokka** | **Hypothetical proteins prediction - Naive Prokka (% Hypothetical)** | **Hypothetical proteins prediction - Refined Prokka w/ strain specific reference (% Hypothetical)** | **Hypothetical proteins prediction - Refined Prokka w/ general reference (% Hypothetical)** | **Hypothetical proteins not rescued by eggNOG-mapper (% not rescued)** |
|------------|-----------------------------------|-----------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------|--------------------------------------------|
| R7         | 8407                              | 4651 (55.32%)                           | 2160 (25.69%)                                               | 2162 (25.72%)                                                 | 334 (7.2%)                               |
| HP126      | 7682                              | 4189 (54.53%)                           | 1864 (24.26%)                                               | 1912 (24.89%)                                                 | 275 (6.6%)                               |
| DV3        | 7646                              | 4156 (54.36%)                           | 1849 (24.18%)                                               | 1898 (24.82%)                                                 | 270 (6.5%)                               |

* Naive Prokka is not able to functionally annotate around 55% of all the CDS's, whilst providing it with a reference helps to push that % down to 25%.
* In this case it probably wasn't of any use to do a comparison between providing a general reference and a strain specific reference, but it is just to demonstrate a real-life scenario. Still the general reference annotation was able to match the results of strain specific reference annotation, highlighting the importance of its use. 
* eggNOG-mapper drastically cuts down the number of unlabelled hypothetical proteins to 7%, making it an excellent tool to use for functional annotation. 

In conclusion, combining Prokka with a high quality reference annotated genome for gene structure and eggNOG-mapper for function provides a balanced genome annotation strategy.

## Output for this step

### From Prokka 

These are the files of interest generated from Prokka:

* `.gff` file which gives the headers alloted by Prokka for each CDSs, and the probable functional annotation for those CDSs along with their positions in the genome.
* `.ffn` file which has all the CDSs predicted
* `.faa` file which has all the CDSs predicted, translated into amino acid sequences
* `.gbk` file is a more formatted file, which has all the details about the CDSs predicted, the functional annotations, positions etc., resembling an entry from GenBank/RefSeq
* `.log` file

### From eggNOG-mapper

`.annotations` file has all the details of the predicted functional annotations from the CDSs found out with Prokka. 

