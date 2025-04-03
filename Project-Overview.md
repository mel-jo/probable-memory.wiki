# A multi-omics approach to study Streptomyces rimosus mutants and the mechanisms involved in oxytetracycline overproduction 

In this project, the aim is to investigate the genetic and regulatory mechanisms responsible for the overproduction of oxytetracycline in _Streptomyces rimosus_ mutant strains using a multi-omics approach.  

## Key Goals of this project
* To generate high quality annotated genome assemblies of the three strains using Nanopore and lllumina sequencing data: Assembly and Annotation
* To investigate transcriptional changes associated with overproduction and heterologous expression: Transcriptomic analyses including differential expression analyses between R7 and the mutants
* To compare genomic structure and sequence variations between the strains: Synteny and SNP's analysis
* To identify enriched biological processes and pathways: Metabolic reconstruction
* To characterize plasmid gene content and their potential roles

## Samples and Data used
The genome and transcriptome data collected by [Beganovic et al.,](https://doi.org/10.1186/s12934-023-02215-x) is used here and they are from wild type _S. rimosus_ (R7) and two mutant strains
* HP126 – An industrial grade oxytetracycline overproducer, obtained after several rounds of random mutagenesis and selection
* DV3 – Mutant strain obtained after deletion of oxytetracycline gene cluster in HP126. 

<table>
  <tr>
    <th>Data</th>
    <th>Sample</th>
    <th>Tool used</th>
    <th>Additional details</th>
  </tr>
  <tr>
    <td rowspan="2">Whole genome sequencing</td>
    <td>DNA long reads; Strains – R7, HP126, DV3</td>
    <td>Nanopore - GridION</td>
    <td>-</td>
  </tr>
  <tr>
    <td>DNA short reads; Strains – R7, HP126, DV3</td>
    <td>Illumina - MiSeq</td>
    <td>2 * 300bp reads</td>
  </tr>
  <tr>
    <td>Reference genomes</td>
    <td>Strains – R7, HP126, DV3</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>RNA sequencing</td>
    <td>RNA short reads; Triplicate samples of strains - R7, HP126, DV3</td>
    <td>Illumina - NextSeq</td>
    <td>2 * 75bp reads</td>
  </tr>
</table>

## Project Pipeline
![GA_proj_pipeline](https://github.com/user-attachments/assets/cb920b83-bd11-4e48-a75e-5f72bb569f80)

## Timeframe

<table>
  <tr>
    <th>Deadline</th>
    <th>Process</th>
    <th>Status</th>
    <th>Data Type</th>
    <th>Software</th>
    <th>Estimated Time</th>
  </tr>
  <tr>
    <td rowspan="1">3rd April, 2025</td>
    <td>Project Planning</td>
    <td>Incomplete</td>
    <td>-</td>
    <td>GitHub</td>
    <td>-</td>
  </tr>
  <tr>
    <td rowspan="2">5th April, 2025</td>
    <td>Pre-processing of Long Reads</td>
    <td>Incomplete</td>
    <td>Nanopore</td>
    <td>Nanoplot + NanoFilt + PoreChop</td>
    <td>5 hrs</td>
  </tr>
  <tr>
    <td>Pre-processing of Short Reads</td>
    <td>Incomplete</td>
    <td>Illumina</td>
    <td>Trimmomatic + FastQC</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td rowspan="3">8th April, 2025</td>
    <td>Long reads error correction</td>
    <td>Incomplete</td>
    <td>Nanopore</td>
    <td>Canu</td>
    <td>12 hrs</td>
  </tr>
  <tr>
    <td>Genome Assembly with corrected Long reads</td>
    <td>Incomplete</td>
    <td>Corrected DNA long reads</td>
    <td>Flye</td>
    <td>6 hrs</td>
  </tr>
  <tr>
    <td>Genome Assembly with only pre-processed Long reads</td>
    <td>Incomplete</td>
    <td>Pre-processed DNA long reads</td>
    <td>Flye</td>
    <td>6 hrs</td>
  </tr>
  <tr>
    <td rowspan="4">10th April, 2025</td>
    <td>DNA reads mapping to the assemblies for polishing</td>
    <td>Incomplete</td>
    <td>Pre-processed DNA short reads + Rough genome assemblies</td>
    <td>BWA</td>
    <td>3 hrs</td>
  </tr>
  <tr>
    <td>Assembly polishing</td>
    <td>Incomplete</td>
    <td>Mapped DNA short reads onto genome assemblies</td>
    <td>Pilon</td>
    <td>1 hr</td>
  </tr>
  <tr>
    <td>Short reads assembly</td>
    <td>Incomplete</td>
    <td>Pre-processed DNA short reads</td>
    <td>SPADES</td>
    <td>6 hrs</td>
  </tr>
  <tr>
    <td>Assembly evaluation</td>
    <td>Incomplete</td>
    <td>Polished genome assemblies + Reference genome</td>
    <td>QUAST</td>
    <td>15 mins</td>
  </tr>
  <tr>
    <td rowspan="1">15th April, 2025</td>
    <td>Genome annotation</td>
    <td>Incomplete</td>
    <td>Best genome assembly + reference annotation from NCBI assembly database</td>
    <td>PROKKA + eggnog-mapper</td>
    <td>2 days</td>
  </tr>
  <tr>
    <td rowspan="2">22nd April, 2025</td>
    <td>Mutant DNA short reads mapping to the wild-type assembly for SNP analysis</td>
    <td>Incomplete</td>
    <td>Best wild-type genome assembly + Pre-processed mutant DNA short reads</td>
    <td>BWA</td>
    <td>1 hr</td>
  </tr>
  <tr>
    <td>RNA reads mapping for DE analysis</td>
    <td>Incomplete</td>
    <td>Annotated genome assemblies + Pre-processed RNA short reads</td>
    <td>BWA</td>
    <td>4 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">25th April, 2025</td>
    <td>SNP analysis</td>
    <td>Incomplete</td>
    <td>Results from mapping DNA short reads to the assemblies</td>
    <td>BCFtools</td>
    <td>12 hrs</td>
  </tr>
  <tr>
    <td rowspan="3">1st May, 2025</td>
    <td>Reads counting</td>
    <td>Incomplete</td>
    <td>Results from mapping RNA short reads to the assemblies</td>
    <td>featureCounts</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td>Saturation analysis</td>
    <td>Incomplete</td>
    <td>Read count matrix</td>
    <td>RStudio</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td>Differential expression analysis</td>
    <td>Incomplete</td>
    <td>Read count matrix</td>
    <td>DESeq2</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">5th May, 2025</td>
    <td>Synteny Analysis</td>
    <td>Incomplete</td>
    <td>Polished genome assemblies</td>
    <td>MUMmerplot + ACT</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">9th May, 2025</td>
    <td>Gene Enrichment Analysis</td>
    <td>Incomplete</td>
    <td>List of DE genes from DESeq2 results</td>
    <td>clusterProfiler + refining with rrvgo</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">13th May, 2025</td>
    <td>Metabolic mapping</td>
    <td>Incomplete</td>
    <td>Annotated gene assemblies</td>
    <td>w/ KEGG mapper</td>
    <td>2 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">15th May, 2025</td>
    <td>Plasmid annotation</td>
    <td>Incomplete</td>
    <td>Plasmid contig from the polished genome assemblies + reference annotation from NCBI</td>
    <td>PROKKA + eggnog-mapper</td>
    <td>2 days</td>
  </tr>
  <tr>
    <td rowspan="1">19th May, 2025</td>
    <td>Search of similar plasmids in other species</td>
    <td>Incomplete</td>
    <td>Plasmid contig from the polished genome assemblies</td>
    <td>BLASTn</td>
    <td>12 hrs</td>
  </tr>
  <tr>
    <td rowspan="1">23rd May, 2025</td>
    <td>Wiki submission</td>
    <td>Incomplete</td>
    <td>-</td>
    <td>GitHub</td>
    <td>-</td>
  </tr>
  <tr>
    <td rowspan="1">28th May, 2025</td>
    <td>Presentation</td>
    <td>Incomplete</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>

## Data management plan
This is the way all the data and results would be managed in UPPMAX. Each folder will also contain a readme file to describe the contents, and the naming convention used in the files of that folder. 

```
project/
├── data/
│   ├── raw_data/           (has symbolic links to the raw data files in project folder)
│   ├── preprocessed_data/  (preprocessed reads)
├── analyses_results/       (all log files, outputs and intermediate files)
│   ├── assemblies/         (final genome assemblies)
│       ├── mapping/
│   ├── annotations/        (GFF/GBK from Prokka, eggNOG-mapper)
│   ├── snp/                (VCF files from SNP analysis using BCFtools)
│   ├── rna_counts/         (read count matrices from featureCounts)
│   ├── de_results/         (DESeq2 output tables)
│       ├── mapping/
│   ├── gene_enrichment/    (clusterProfiler and rrvgo results)
│   ├── metabolic_maps/     (any reconstructions)
│   ├── synteny/            (MUMmerplot + ACT outputs)
│   ├── plasmid_eval/       (results for plasmid evaluation) 
│       ├── annotation/       
│       ├── blast/       
│   ├── plots/              (any miscellaneous plots for later, for eg. Saturation analysis)
├── scripts/                (bash, R, python scripts used for the analyses)
│   ├── preprocessing/
│   ├── assembly/
│   ├── mapping/
│   ├── annotations/
│   ├── de_analysis/
│   ├── synteny/
│   ├── metabolic_map/
│   ├── snp/
│   ├── plasmid_eval/
```
