Annotation helps give biological meaning to raw DNA sequences. 

## Tools used in this step 

* [Prokka](https://github.com/tseemann/prokka) - Prokka is used to annotate (usually) prokaryotic genomes, providing both structural and basic functional annotations.
* [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2.1.5-to-v2.1.12) - It can perform deeper functional annotation by assigning orthologs from the eggNOG database.

## Input for this step

`.fasta` files of the final assemblies and `.gbff` files of the reference annotated genome [procured from NCBI](tobeadded.com), for each strain. 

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

### Approach 1: Naive Prokka

This approach is done as a baseline where each assembly is annotated using Prokka without giving any external reference to work with. In this mode, Prokka relies completely on its internal databaseds and gene prediction algorithms to identify the coding sequences (CDS) and assign gene product names. In this approach, it is expected that a significant proportion of proteins end up being labelled as hypothetical proteins due to lack of strong homology. 

```
prokka --outdir annotation/prokka/naive/ \
       --prefix naive_NNN_strain \
       --cpus 2 \
       --force \       #use this flag if output directory already exists
       assembly.fasta
```

### Approach 2: Refined Prokka

To enhance the quality of annotation and reduce the number of uncharacterized "hypothetical" proteins, Prokka is run in a refined mode using a closely related reference annotation as input via the `--proteins` option. This approach allows Prokka to prioritize functional annotations based on a trusted external protein set, helping to improve consistency and accuracy of predicted gene products. 

In this approach, well-annotated reference genomes were sourced from the NCBI Datasets repository. Specifically, four reference genomes were used: 
* Three submitted by the authors of Beganovic et al., corresponding to the strains R7, HP126, and DV3, ensuring strain-specific refinement.
* One additional genome from the type strain _Streptomyces rimosus_ ATCC 10970.

The first three were used to assess how well Prokka performs when guided by strain-specific annotations in comparison to naive Prokka, while the ATCC 10970 genome simulates a real-world scenario where a novel assembly must be annotated using a related but non-identical public reference.

Note 1: Technically, the R7 strain used in this project is just the ATCC 10970 strain. 

Note 2: When parsing through the NCBI datasets repo to find a reference genome, the results must be filtered to have complete assemblies which are annotated by NCBI RefSeq. After a genome is chosen, download the file which will have both sequence and annotation (.gbff). 

```
prokka --outdir annotation/prokka/refined \
       --prefix refined_NNN_strain \
       --cpus 2 \
       --proteins reference_annotation.gbff \
       --force \       #use this flag if output directory already exists
       assembly.fasta
```





