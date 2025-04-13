Annotation helps give biological meaning to raw DNA sequences. In this step, three different approaches are used to annotate the best assembly chosen for each strain.

## Tools used in this step 

* [Prokka](https://github.com/tseemann/prokka) - Prokka is used to annotate (usually) prokaryotic genomes, providing both structural and basic functional annotations.
* [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2.1.5-to-v2.1.12) - It can perform deeper functional annotation by assigning orthologs from the eggNOG database.

## Input for this step

`.fasta` files of the final assemblies and `.gbff` files of the reference annotated genome procured from NCBI, for each strain. 

| **Strain** | **Assembly**                              | **Reference Genome**                            |
|------------|-------------------------------------------|-------------------------------------------------|
| R7         | polished_SRR24413072_flye_assembly.fasta  | R7_reference_annotation_GCF_022760195.1.gbff    |
| HP126      | polished_SRR24413066_canu_assembly.fasta  | HP126_reference_annotation_GCF_024218735.1.gbff |
| DV3        |  polished_SRR24413081_canu_assembly.fasta | DV3_reference_annotation_GCF_024223055.1.gbff   |
