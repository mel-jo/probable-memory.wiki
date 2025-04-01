# A multi-omics approach to study Streptomyces rimosus mutants and the mechanisms involved in oxytetracycline overproduction 

In this project, the aim is to investigate the genetic and regulatory mechanisms responsible for the overproduction of oxytetracycline in _Streptomyces rimosus_ mutant strains using a multi-omics approach.  The genome and transcriptome data collected by Beganovic et al., is used here and they are from wild type _S. rimosus_ (R7) and two mutant strains
* HP126 – An industrial grade oxytetracycline overproducer, obtained after several rounds of random mutagenesis and selection
* DV3 – Mutant strain obtained after deletion of oxytetracycline gene cluster in HP126. 

## Main objectives of this project
* Making a polished genome assembly of all three strains
* Creating a refined annotation of the genes in the three genomes 
* To map the annotated genes detected in these genomes onto KEGG metabolic pathways 
* Single Nucleotide Polymorphic analysis between mutants and wild-types
* Differential expression analysis between R7 vs HP126 and R7 vs DV3
* Studying the synteny and gene arrangement in the three genomes
* Comparative study of the genes in the plasmids across strains and with other species

## Samples and Data used
Samples are collected from the three strains of _S. rimosus_ - R7, HP126, DV3

| Data              | Sample                                         | Tool               |
| ----------------- | ---------------------------------------------- | ------------------ |
| DNA Long reads    | Strains – R7, HP126, DV3                       | Nanopore - GridION |
| DNA Short reads   | Strains – R7, HP126, DV3                       | Illumina - MiSeq   |
| Reference genomes | Strains – R7, HP126, DV3                       | \-                 |
| RNA Short reads   | Triplicate samples of strains - R7, HP126, DV3 | Illumina - NextSeq |

## Project Pipeline
![GA_proj_pipeline](https://github.com/user-attachments/assets/c0dd2855-3ce1-4cb5-9541-c885ea2c2053)

## Timeframe

| Deadline (at 11.59 pm)     | Process                                     | Status     | Data Type                                                                  | Software                              | Estimated Time |
| --------------------------- | ------------------------------------------- | ---------- | -------------------------------------------------------------------------- | ------------------------------------- | -------------- |
| 3<sup>rd</sup> April, 2025  | Project Planning                            | Incomplete | \-                                                                         | GitHub                                | \-             |
| 5<sup>th</sup> April, 2025  | Preprocessing of Long Reads                 | Incomplete | Nanopore                                                                   | Porechop + FastQC                     | 5 hrs          |
| 5<sup>th</sup> April, 2025  | Preprocessing of Short Reads                | Incomplete | Illumina                                                                   | Trimmomatic + FastQC                  | 2 hrs          |
| 8<sup>th</sup> April, 2025  | Long reads error correction                 | Incomplete | Nanopore                                                                   | Canu                                  | 4 hrs          |
| 8<sup>th</sup> April, 2025  | Genome Assembly                             | Incomplete | Corrected DNA long reads                                                   | Flye                                  | 6 hrs          |
| 10<sup>th</sup> April, 2025 | Assembly polishing                          | Incomplete | Rough DNA assemblies + Pre-processed DNA short reads                       | Pilon                                 | 1 hrs          |
| 10<sup>th</sup> April, 2025 | Assembly evaluation                         | Incomplete | Polished DNA assemblies + Reference genome                                 | QUAST                                 | 15 mins        |
| 15<sup>th</sup> April, 2025 | Genome annotation                           | Incomplete | Polished DNA assemblies + reference annotation from NCBI assembly database | PROKKA + eggnog-mapper                | 2 days         |
| 22<sup>nd</sup> April, 2025 | DNA reads mapping for SNP analysis          | Incomplete | Polished DNA assemblies + Pre-processed DNA short reads                    | BWA                                   | 1 hr           |
| 22<sup>nd</sup> April, 2025 | RNA reads mapping for DE analysis           | Incomplete | Polished DNA assemblies + Pre-processed RNA short reads                    | BWA                                   | 4 hrs          |
| 25<sup>th</sup> April, 2025 | SNP analysis                                | Incomplete | Results from mapping DNA short reads to the assemblies                     | BCFtools                              | 12 hrs         |
| 1<sup>st</sup> May, 2025    | Reads counting                              | Incomplete | Results from mapping RNA short reads to the assemblies                     | featureCounts                         | 2 hrs          |
| 1<sup>st</sup> May, 2025    | Saturation analysis                         | Incomplete | Read count matrix                                                          | RStudio                               | 2 hrs          |
| 1<sup>st</sup> May, 2025    | Differential expression analysis            | Incomplete | Read count matrix                                                          | DESeq2                                | 2 hrs          |
| 5<sup>th</sup> May, 2025    | Synteny Analysis                            | Incomplete | Polished DNA assemblies                                                    | MUMmerplot + ACT                      | 12 hrs         |
| 9<sup>th</sup> May, 2025    | Gene Enrichment Analysis                    | Incomplete | List of DE genes from DESeq2 results                                       | clusterProfiler + refining with rrvgo | 2 hrs          |
| 13<sup>th</sup> May, 2025   | Metabolic mapping                           | Incomplete | Annotated gene assemblies                                                  | w/ KEGG mapper                        | 12 hrs         |
| 15<sup>th</sup> May, 2025   | Plasmid annotation                          | Incomplete | .FASTA files of plasmid                                                    | PROKKA + eggnog-mapper                | 2 days         |
| 19<sup>th</sup> May, 2025   | Search of similar plasmids in other species | Incomplete | .FASTA files of plasmid                                                    | BLASTn                                | 12 hrs         |
| 23<sup>rd</sup> May, 2025   | Wiki submission                             | Incomplete | \-                                                                         | GitHub                                | \-             |
| 28<sup>th</sup> May, 2025   | Presentation                                | Incomplete | \-                                                                         | \-                                    | \-             |