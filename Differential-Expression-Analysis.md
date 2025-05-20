In this step, the RNA short reads will be mapped onto the assembled wild type (R7) strain and a differential analysis to see the changes in expression of genes between the mutant strains is done. 

# Tools used in this step

* [BWA](https://bio-bwa.sourceforge.net/bwa.shtml) - BWA is a fast and memory-efficient tool for aligning short sequencing reads to a reference genome.
* [samtools](https://www.htslib.org/doc/samtools.html) - samtools is a suite of tools, used to work with SAM/BAM files which are prominently seen with read alignments.
* [featureCounts](https://subread.sourceforge.net/featureCounts.html) - A part of the subread package, it is a tool used to count reads which map to genomic features like genes, primarily for RNA-seq data.
* [DESeq2](https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf) - An R package for analyzing count-based RNA-seq data, it identifies differentially expressed genes using negative binomial GLMs.
* [edgeR](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf) - This is another R package with the same capabilities as DESeq2 but is used in this step for filtering out poorly expressed genes. 
* [apeglm](https://bioconductor.org/packages/release/bioc/html/apeglm.html) - It an R package, indirectly called on by DESeq2 to perform shrinkage of log2 fold changes, which improves the reliability differential expression results.

# Input for this step

`.fasta` file of the wild type strain's (R7) assembly - polished_SRR24413072_flye_assembly.fasta

RNA short reads are collected in triplicates from the three strains.

<table border="1">
  <tr>
    <th>Strain</th>
    <th>Sample</th>
    <th>Strand</th>
    <th>File</th>
  </tr>
  <tr>
    <td rowspan="6">R7</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516464_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516464_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516463_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516463_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516462_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516462_2.fastq.gz</td>
  </tr>

  <tr>
    <td rowspan="6">HP126</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516461_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516461_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516460_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516460_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516459_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516459_2.fastq.gz</td>
  </tr>

  <tr>
    <td rowspan="6">DV3</td>
    <td rowspan="2">A</td>
    <td>Forward</td>
    <td>SRR24516458_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516458_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">B</td>
    <td>Forward</td>
    <td>SRR24516457_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516457_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">C</td>
    <td>Forward</td>
    <td>SRR24516456_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24516456_2.fastq.gz</td>
  </tr>
</table>

# The Process

## Mapping

The same [mapping step from Assembly Polishing](https://github.com/mel-jo/probable-memory/wiki/Assembly-Polishing#the-process) is done here, but this time all the RNA reads will be mapped onto the wildtype strain's assembly.  

<details>
<summary>Code</summary>
<br>

```
#load the necessary modules
module load bioinfo-tools
module load bwa
module load samtools

#do indexing 
bwa index assembly.fasta

#does mapping and pipes it down to also have mapped reads sorted and saved as .bam file
bwa mem -t 2 assembly.fasta read_1.fastq.gz read_2.fastq.gz | samtools sort -@ 2 -o aligned_reads_sorted.bam
```
</details>


## featureCounts

The resulting `.bam` files generated for each RNA-seq (paired) sample will be used by featureCounts to calculate the number of reads from each sample which map onto the genes present in the wild type strain. 

<details>
<summary>Code</summary>
<br>

```
module load bioinfo-tools
module load subread

featureCounts -T 2 -p \
  -a R7_genome_annotation.gff \
  -o featurecounts_matrix.txt \
  -g ID -t CDS \
  *.bam
```
</details>


There will be two files as output from this. 
* An summary file gives a count of reads which got assigned to a gene and reads which did not get assigned to any gene due to various reasons like not getting mapped, poor mapping quality, ambiguity, read getting mapped to multiple places etc., 
* A text file containing a matrix of raw read counts. The rows represents the genes present in the wild type strain whilst the columns represent individual (paired) RNA seq samples. 

## Saturation analysis (in R)

Before differential expression analysis is done between the wild type strain and the mutant strains, saturation analysis is done on the RNA-seq samples. It is done to determine if the sequencing depth (number of reads per sample) is sufficient to capture most of the expressed genes in a sample. This helps to give an idea about how good the sequencing data at hand is, and if additional sequencing is necessary. This is done on the generated read counts matrix by plotting the number of genes unearthed at different fraction of reads in each RNA seq sample. 

<details>
<summary>Code</summary>
<br>

```
library(tidyverse)

# Load and clean raw count matrix
counts <- read.delim("C:/Users/josem/OneDrive/Documents/Genome Analysis/de_analysis/bwa_featurecounts_matrix.txt",
                     comment.char = "#", row.names = 1, check.names = FALSE)
counts <- counts[, -c(1:5)]  # remove annotation metadata columns

# Create your SRR → strain mapping
strain_map <- c(
  SRR24516456 = "DV3",
  SRR24516457 = "DV3",
  SRR24516458 = "DV3",
  SRR24516459 = "HP126",
  SRR24516460 = "HP126",
  SRR24516461 = "HP126",
  SRR24516462 = "R7",
  SRR24516463 = "R7",
  SRR24516464 = "R7"
)

# Define a function to subsample and count detected genes
saturation_curve <- function(sample_counts, sample_name, steps = 10, reps = 3, threshold = 1) {
  total_reads <- sum(sample_counts)
  fractions <- seq(0.1, 1.0, length.out = steps)
  
  df <- expand.grid(Fraction = fractions, Rep = 1:reps)
  df$DetectedGenes <- NA
  
  for (i in seq_len(nrow(df))) {
    frac <- df$Fraction[i]
    subsampled <- rmultinom(1, size = round(total_reads * frac), prob = sample_counts)
    df$DetectedGenes[i] <- sum(subsampled >= threshold)
  }
  
  df$Sample <- sample_name
  return(df)
}

# Apply it to all samples
saturation_data <- map_dfr(colnames(counts), function(sample) {
  saturation_curve(counts[[sample]], sample_name = sample)
})

# Clean sample names
saturation_data$Sample <- saturation_data$Sample %>%
  basename() %>%                                # just get file name from path
  str_remove("_bwa.sorted.bam") %>%             # remove extension
  as.character()

# Map strain info
saturation_data$Sample <- paste0(saturation_data$Sample, " - ", strain_map[saturation_data$Sample])

# Replot
ggplot(saturation_data, aes(x = Fraction, y = DetectedGenes, color = Sample)) +
  geom_line(stat = "summary", fun = mean) +
  geom_ribbon(stat = "summary", fun.data = mean_se, aes(fill = Sample), alpha = 0.3) +
  labs(title = "Saturation Analysis", x = "Fraction of Reads", y = "Detected Genes") +
  theme_minimal()

```

</details>

<p align="center">
<img src="https://github.com/user-attachments/assets/4641c247-072b-47bb-9705-232de938713f" width="900"/>
</p>

This produces a graph of the number of genes "discovered" as the fraction of reads is increased in each RNA seq sample. As seen here, all the samples have the number of genes discovered plateau by 0.5-0.75 fraction, showing that the reads have good enough sequencing depth. 

## Differential Analysis between wild type strain and mutant strain (in R)

The matrix from featureCounts is used to find the differentially expressed genes (DEG's) in the mutant strain compared to the wild-type strain, which are statistically significant and passes certain thresholds. 

<details>
<summary>Code</summary>
<br>

```
# Install and load packages
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
packages <- c("DESeq2", "edgeR", "apeglm", "tidyverse", "pheatmap")
BiocManager::install(packages, ask = FALSE)
lapply(packages, library, character.only = TRUE)

# Read count data
counts <- read.delim("featurecounts_matrix.txt",
                     comment.char = "#", row.names = 1, check.names = FALSE)[, -c(1:5)]
colnames(counts) <- colnames(counts) %>% basename() %>% str_remove("_bwa.sorted.bam")

# Define samples
sample_ids <- c("SRR24516459", "SRR24516460", "SRR24516461", "SRR24516462", "SRR24516463", "SRR24516464")
counts_sub <- counts[, sample_ids]
sample_info <- data.frame(row.names = sample_ids,
                          condition = rep(c("HP126", "R7"), each = 3))

# Unfiltered Analysis
# DESeq2 analysis on unfiltered counts
dds_unfiltered <- DESeqDataSetFromMatrix(counts_sub, sample_info, design = ~condition)
dds_unfiltered <- DESeq(dds_unfiltered)

# Results extraction
res_unfiltered <- results(dds_unfiltered, contrast = c("condition", "HP126", "R7"))
res_unfiltered <- lfcShrink(dds_unfiltered, coef = "condition_WT_vs_mutant", type = "apeglm")

# Apply thresholds: padj < 0.05 and |log2FC| >= 1
unfiltered_degs_filtered <- subset(res_unfiltered, padj < 0.05 & abs(log2FoldChange) >= 1)

cat("[Unfiltered] Genes tested:", nrow(res_unfiltered), "\n")
cat("[Unfiltered] Significant DEGs:", nrow(unfiltered_degs_filtered), "\n")

write.csv(as.data.frame(unfiltered_degs_filtered), "file.csv")
```

</details>

This code will give the DEG's present between the two strains with the thresholds of adjusted p-value less than 0.05 and the |log2FC| value of atleast 1. log2FC measures the levels of change in gene expression between both the strains on base 2 log scale, and keeping the |log2FC| threshold to be atleast 1 ensures that the DEG's whose expression levels either doubles or halves gets captured. These thresholds help capture genes with significant impact and filter out smaller (possibly not relevant) DEG's even if they are statistically significant. 

In additon to this, a counts per million (CPM) filter is also implemented to improve the DEG's curated. CPM is a normalization step done on the raw reads as it helps adjust for differing sequencing depths in the samples. Adding in the filter to ignore genes which do not have a CPM of 1 in atleast 3 samples, helps to keep genes which are meaningfully expressed in atleast half of the samples (3 replicates each for wild-type and mutant) 

<details>
<summary>Code</summary>
<br>

```
# Filtered Analysis
# CPM to filter lowly expressed genes
dge <- DGEList(counts = counts_sub)
keep <- rowSums(cpm(dge) > 1) >= 3
counts_filt <- counts_sub[keep, ]

# DESeq2 analysis on filtered counts
dds_filt <- DESeqDataSetFromMatrix(counts_filt, sample_info, design = ~condition)
dds_filt <- DESeq(dds_filt)

# Results extraction
res_filt <- results(dds_filt, contrast = c("condition", "HP126", "R7"))
res_filt <- lfcShrink(dds_filt, coef = "condition_R7_vs_HP126", type = "apeglm")

# Apply thresholds: padj < 0.05 and |log2FC| >= 1
filtered_degs_filtered <- subset(res_filt, padj < 0.05 & abs(log2FoldChange) >= 1)
write.csv(as.data.frame(filtered_degs_filtered), "C:/Users/josem/OneDrive/Documents/Genome Analysis/de_analysis/DE_R7_vs_HP126_filtered_filtered_log2FC1.csv")

cat("[Filtered] Genes tested:", nrow(res_filt), "\n")
cat("[Filtered] Significant DEGs:", nrow(filtered_degs_filtered), "\n")
```

</details>

The results of this analysis can be visualized with three distinct graphs. 
* **Principal Component Analysis (PCA)**

This is done on the samples used for the analysis, to see how much they differ among each other. Ideally, replicate samples produced from the same strain would have to cluster together and the samples from different strains should widely separate from each other. It helps to confirm the consistency of gene expression amongst the replicates.

<details>
<summary>Code</summary>
<br>

```
vsd <- vst(dds_filt, blind=FALSE)
mat   <- assay(vsd)
meta  <- as.data.frame(colData(vsd))

pcaData <- plotPCA(vsd, intgroup="condition", returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))

ggplot(pcaData, aes(PC1, PC2, color=condition, label=name)) +
  geom_point(size=4) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) +
  theme_minimal() +
  ggtitle("PCA (R7, HP126, DV3 RNA-seq)")
```

</details>

* **Heatmap of 30 most DEG's**

This helps to visualize the expression patters of the most significant DEG's across the two strains. It plots the genes in rows and the columns show the samples. The heatmap is colored based on the expression levels of DEG's. The genes (and samples) are clustered into groups by similarity via hierarchical clustering. This highlights strain-specific patterns and confirms if the DEG's separation between the strains are biologically meaningful. 

<details>
<summary>Code</summary>
<br>

```
# Heatmap of top 30 DEGs
top_genes <- head(order(filtered_degs_filtered$padj, na.last = NA), 30)
mat <- assay(vsd)[rownames(filtered_degs_filtered)[top_genes], ] %>%
  t() %>% scale() %>% t()

pheatmap(mat,
         annotation_col = as.data.frame(colData(vsd)[, "condition", drop = FALSE]),
         cluster_rows = TRUE, cluster_cols = TRUE,
         main = "Top 30 Differentially Expressed Genes")
```

</details>

* **Volcano map**

Volcano map gives a global view of all the DEG's and non-DEG's present, whilst showing how much of the DEG's are over-expressed in the wild-type and in the mutant strain. The genes are scatter plotted between log(adjusted p-value) and log(fold change), with the genes under-expressed in mutant strain falling in the left and the genes over-expressed falling in the right. The map can also label the top DEG's which can be candidates for further analysis. 

<details>
<summary>Code</summary>
<br>

```
# Prepare volcano data
volcano_data <- as.data.frame(res_filt) %>%
  mutate(Significance = case_when(
    padj < 0.05 & log2FoldChange > 1 ~ "Upregulated",
    padj < 0.05 & log2FoldChange < -1 ~ "Downregulated",
    TRUE ~ "Not Significant"
  )) %>%
  rownames_to_column("gene")  # Add gene names for labeling

# OPTIONAL: pick top genes to label (e.g., top 10 by lowest padj)
top_genes <- volcano_data %>%
  filter(Significance != "Not Significant") %>%
  arrange(padj) %>%
  head(20)

# Volcano plot with labels
ggplot(volcano_data, aes(x = log2FoldChange, y = -log10(padj), color = Significance)) +
  geom_point(alpha = 0.7, size = 1.5) +
  geom_text_repel(data = top_genes,
                  aes(label = gene),
                  size = 3,
                  box.padding = 0.3,
                  max.overlaps = Inf,
                  segment.color = "black") +
  scale_color_manual(values = c("Upregulated" = "red", 
                                "Downregulated" = "blue", 
                                "Not Significant" = "grey")) +
  labs(title = "Volcano Plot: HP126 vs R7",
       x = "Log2 Fold Change",
       y = "-Log10 Adjusted p-value") +
  theme_minimal() +
  theme(legend.position = "right")
```
</details>

### Results

| -            | R7 vs HP126                                                                     | R7 vs DV3                                                                       |
|--------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Genes considered - Unfiltered/Filtered | 8407/7883                                                                       | 8407/7883                                                                       |
| DEGs - Unfiltered/Filtered             | 2747/2695                                                                       | 2705/2695                                                                       |
| PCA          | ![image](https://github.com/user-attachments/assets/816ff156-3d6a-4087-91da-9addffb704b5) | ![image](https://github.com/user-attachments/assets/b8bc01bd-435b-45c3-842c-0f730d7e9f52) |
| Heatmap      | ![image](https://github.com/user-attachments/assets/9615b4e3-8bd1-42e5-b0c6-6c75a7b3967c) | ![image](https://github.com/user-attachments/assets/62407553-b2f4-47da-8cf4-fd03d0ecf5e9) |
| Volcano plot | ![image](https://github.com/user-attachments/assets/65454f06-2402-44e0-a548-e84b8bafedb8) | ![image](https://github.com/user-attachments/assets/a7de4362-e03d-46d9-8fcd-762b53922c9b) |

Applying a CPM filter to the read counts reduced the total number of genes analyzed by approximately 500, thereby increasing the statistical power for identifying differentially expressed genes (DEGs). Going by these results, it's clear that the RNA-seq replicates are clearly distinct from each other (via the PCA plots). The heatmap of the top ranked DEG's also shows that the replicates show the same kind of expression pattern which gets clustered together based on the strain. Additionally, the volcano plot provides a global overview of the differential expression results, revealing a clear separation between significantly upregulated and downregulated genes.  

## Metabolic reconstruction

Using the differentially expressed genes found here, the changes in major metabolic pathways across the strains can be tracked. For this, the main target pathways would be:

* **Glycolysis** - Glycolysis is the major pathway involved in generating Acetyl-CoA. It would be expected that the (some/all) enzymes involved in this process would be upregulated in the hyperproducer compared to the wild strain. 
* **Fatty Acid Biosynthesis** - The main precursor needed for the synthesis of oxytetracycline is Malonyl-CoA/Malonyl-[acp] which is formed during the fatty acid biosynthesis pathway, which uses Acetyl-CoA formed during glycolysis. But there is also competition from the formation of downstream long chain fatty acids. Hence the expectation in the hyperproducer is that the enzymes involved in formation of Malonyl-[acp] would be upregulated whilst the ones involved in downstream fatty acid synthesis would be downregulated.
* **Type II PKS/Tetracycline synthesis** - Here is the main pathway where oxytetracycline is synthesized. The enzymes here would have to be upregulated in the hyperproducer. 

To trace these pathways, KEGG pathways was used and put together as a complete pathway. 

![metabolic](https://github.com/user-attachments/assets/78ce1782-b90e-4a96-9bad-2b75d58a6064)

Here is the list of CDSs which were identified during annotation on the wildtype genome which are the enzymes involved in the metabolic process of oxytetracycline production. Alongside with that, the fold-change of these enzymes in the mutants w.r.t the wild-type are noted down as well. 
<table>
  <tr>
    <th>EC Number</th>
    <th>KEGG Entry</th>
    <th>PROKKA Annotation</th>
    <th>Name</th>
    <th>Fold Change - HP126 vs R7</th>
    <th>Fold Change - DV3 vs R7</th>
  </tr>
  <tr>
    <td colspan="6" align="center"><b>Glycolysis</b></td>
  </tr>
  <tr>
    <td>2.7.1.63</td>
    <td>K00886</td>
    <td>POGLOKJJ_03118</td>
    <td>polyphosphate glucokinase</td>
    <td rowspan="7">not significant</td>
    <td rowspan="7">not significant</td>
  </tr>
  <tr>
    <td>2.7.1.2</td>
    <td>K25026</td>
    <td>POGLOKJJ_06360</td>
    <td>glucokinase</td>
  </tr>
  <tr>
    <td>2.7.1.40</td>
    <td>K00873</td>
    <td>POGLOKJJ_02746</td>
    <td>pyruvate kinase</td>
  </tr>
  <tr>
    <td>1.2.4.1</td>
    <td>K00163</td>
    <td>POGLOKJJ_05939</td>
    <td>pyruvate dehydrogenase E1 component</td>
  </tr>
  <tr>
    <td>2.3.1.12</td>
    <td>K00627</td>
    <td>POGLOKJJ_06301</td>
    <td>pyruvate dehydrogenase E2 component</td>
  </tr>
  <tr>
    <td>1.8.1.4</td>
    <td>K00382</td>
    <td>POGLOKJJ_06302</td>
    <td>dihydrolipoyl dehydrogenase</td>
  </tr>
  <tr>
    <td>1.2.7.11</td>
    <td>K00174</td>
    <td>POGLOKJJ_04696</td>
    <td>2-oxoglutarate</td>
  </tr>
  <tr>
    <td colspan="6" align="center"><b>Fatty Acid Biosynthesis</b></td>
  </tr>
  <tr>
    <td>6.4.1.2</td>
    <td>K11262</td>
    <td>POGLOKJJ_03239</td>
    <td>acetyl-CoA carboxylase</td>
    <td rowspan="7">not significant</td>
    <td rowspan="7">not significant</td>
  </tr>
  <tr>
    <td>2.3.1.39</td>
    <td>K00645</td>
    <td>POGLOKJJ_03889</td>
    <td>S-malonyltransferase</td>
  </tr>
  <tr>
    <td>2.3.1.179</td>
    <td>K09458</td>
    <td>POGLOKJJ_03878</td>
    <td>3-oxoacyl-[acyl-carrier-protein] synthase II</td>
  </tr>
  <tr>
    <td>2.3.1.180</td>
    <td>K00648</td>
    <td>POGLOKJJ_02239</td>
    <td>3-oxoacyl-[acyl-carrier-protein] synthase III</td>
  </tr>
  <tr>
    <td>1.1.1.100</td>
    <td>K00059</td>
    <td>POGLOKJJ_01636</td>
    <td>3-oxoacyl-[acyl-carrier protein] reductase</td>
  </tr>
  <tr>
    <td>1.3.1.104</td>
    <td>K10780</td>
    <td>POGLOKJJ_00778</td>
    <td>enoyl-[acyl-carrier protein] reductase III</td>
  </tr>
  <tr>
    <td>6.2.1.3</td>
    <td>K01897</td>
    <td>POGLOKJJ_06872</td>
    <td>long-chain-fatty-acid-CoA ligase</td>
  </tr>
  <tr>
    <td colspan="6" align="center"><b>Type II PKS/Tetracycline synthesis</b></td>
  </tr>
  <tr>
    <td>OxyD</td>
    <td>K14244</td>
    <td>POGLOKJJ_00770</td>
    <td>amidotransferase</td>
    <td>1.86</td>
    <td>-12.61</td>
  </tr>
  <tr>
    <td>OxyA</td>
    <td>K05551</td>
    <td>POGLOKJJ_00767</td>
    <td>minimal PKS ketosynthase</td>
    <td>2.39</td>
    <td>-1.205</td>
  </tr>
  <tr>
    <td>OxyB</td>
    <td>K05552</td>
    <td>POGLOKJJ_00768</td>
    <td>minimal PKS chain-length factor</td>
    <td>1.977</td>
    <td>-12.161</td>
  </tr>
  <tr>
    <td>OxyC</td>
    <td>K05553</td>
    <td>POGLOKJJ_00769</td>
    <td>minimal PKS acyl carrier protein</td>
    <td>1.528</td>
    <td>-11</td>
  </tr>
  <tr>
    <td>OxyJ</td>
    <td>K12420</td>
    <td>POGLOKJJ_00775</td>
    <td>ketoreductase</td>
    <td>2.86</td>
    <td>-13.31</td>
  </tr>
  <tr>
    <td>OxyK</td>
    <td>K14249</td>
    <td>POGLOKJJ_00776</td>
    <td>bifunctional cyclase/aromatase</td>
    <td>2.466</td>
    <td>-12.98</td>
  </tr>
  <tr>
    <td>OxyN</td>
    <td>K14250</td>
    <td>POGLOKJJ_00779</td>
    <td>cyclase</td>
    <td>2.651</td>
    <td>-12.166</td>
  </tr>
  <tr>
    <td>OxyF</td>
    <td>K14251</td>
    <td>POGLOKJJ_00772</td>
    <td>C-methyltransferase</td>
    <td>2.622</td>
    <td>-13.717</td>
  </tr>
  <tr>
    <td>OxyL</td>
    <td>K14252</td>
    <td>POGLOKJJ_00777</td>
    <td>6-methyltetramide 4-monooxygenase</td>
    <td>2.361</td>
    <td>-12.53</td>
  </tr>
  <tr>
    <td>OxyQ</td>
    <td>K14254</td>
    <td>POGLOKJJ_00782</td>
    <td>aminotransferase</td>
    <td>2.704</td>
    <td>-12.421</td>
  </tr>
  <tr>
    <td>2.1.1.335</td>
    <td>K14255</td>
    <td>POGLOKJJ_00785</td>
    <td>4-amino-anhydrotetracylcine N4-methyltransferase</td>
    <td>2.291</td>
    <td>-8.978</td>
  </tr>
  <tr>
    <td>1.14.13.38</td>
    <td>K14256</td>
    <td>POGLOKJJ_00784</td>
    <td>anhydrotetracycline 6-monooxygenase</td>
    <td>1.976</td>
    <td>-12.501</td>
  </tr>
  <tr>
    <td>1.3.98.4</td>
    <td>K21301</td>
    <td>POGLOKJJ_00783</td>
    <td>5a,11a-didehydrotetracycline reductase</td>
    <td>3.05</td>
    <td>-12.671</td>
  </tr>
  <tr>
    <td>1.12.19.49</td>
    <td>K21297</td>
    <td>POGLOKJJ_02230</td>
    <td>flavin reductase</td>
    <td rowspan="2">not significant</td>
    <td rowspan="2">not significant</td>
  </tr>
</table>

The results show that most of the genes involved in glycolysis and fatty acid biosynthesis were not affected between the strains as the difference in fold change were not significant (p_adj > 0.05). This shows that the mutagenesis which happened in the mutant strains did not increase the expression of those genes/enzymes for more precursors to boost oxytetracycline production but rather they could have boosted the utilization of other pathways to produce acetyl-CoA/malonyl-CoA.

On the other hand, the enzymes involved in oxytetracycline synthesis were clearly affected in the mutant strains. The fold changes of those enzymes was nearly doubled in the hyperproducer showing that mutagenesis has improved the expression of those enzymes, which also adds evidence to the hypothesis that some other carbon source would have been prioritized to match this. In contrast, the enzymes were heavily downregulated in the chassis strain as expected, matching the expectation that the genes responsible for oxytetracycline synthesis has been removed in the chassis strain. 

To explore the potential usage of other pathways instead of just glycolysis, the pathway of Leu/Ile synthesis and degradation was considered as the end of that pathway also generates Acetyl-CoA. So replacing the main glycolysis pathway with that, the entire metabolic pathway looks like this:

![aa_metabolic](https://github.com/user-attachments/assets/732141b7-fe37-45b0-b293-ca6b1c2f1c67)

These are the fold changes noted in the enzymes involved in Leu/Ile synthesis and degradation in both the mutant strains.

<table>
  <tr>
    <th>EC Number</th>
    <th>KEGG Entry</th>
    <th>PROKKA Annotation</th>
    <th>Name</th>
    <th>Fold Change – HP126 vs R7</th>
    <th>Fold Change – DV3 vs R7</th>
  </tr>
  <tr>
    <td colspan="6" align="center"><b>Leucine and Isoleucine synthesis</b></td>
  </tr>
  <tr>
    <td>2.2.1.6</td>
    <td>K01652</td>
    <td>POGLOKJJ_01206</td>
    <td>acetolactate synthase I/II/III large subunit</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>1.1.1.86</td>
    <td>K00053</td>
    <td>POGLOKJJ_02617</td>
    <td>ketol-acid reductoisomerase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>4.2.1.9</td>
    <td>K01687</td>
    <td>POGLOKJJ_03690</td>
    <td>dihydroxy-acid dehydratase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>2.3.3.13</td>
    <td>K01649</td>
    <td>POGLOKJJ_05800</td>
    <td>2-isopropylmalate synthase</td>
    <td>1.355</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>4.2.1.33</td>
    <td>K01703</td>
    <td>POGLOKJJ_02214</td>
    <td>3-isopropylmalate dehydratase</td>
    <td>not significant</td>
    <td>−2.0417</td>
  </tr>
  <tr>
    <td>1.1.1.85</td>
    <td>K00052</td>
    <td>POGLOKJJ_02607</td>
    <td>3-isopropylmalate dehydrogenase</td>
    <td>-1.234</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>2.6.1.42</td>
    <td>K00826</td>
    <td>POGLOKJJ_07100</td>
    <td>branched-chain amino acid aminotransferase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td colspan="6" align="center"><b>Leucine and Isoleucine degradation</b></td>
  </tr>
  <tr>
    <td>1.2.4.4</td>
    <td>K00166</td>
    <td>POGLOKJJ_04291</td>
    <td>2-oxoisovalerate dehydrogenase E1 component subunit α</td>
    <td>4.947</td>
    <td>1.92</td>
  </tr>
  <tr>
    <td>1.8.1.4</td>
    <td>K00382</td>
    <td>POGLOKJJ_06302</td>
    <td>dihydrolipoyl dehydrogenase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>2.3.1.168</td>
    <td>K09699</td>
    <td>POGLOKJJ_04293</td>
    <td>2-oxoisovalerate dehydrogenase E2 component</td>
    <td>4.745</td>
    <td>2.11</td>
  </tr>
  <tr>
    <td>1.3.8.7</td>
    <td>K00249</td>
    <td>POGLOKJJ_06875</td>
    <td>acyl-CoA dehydrogenase</td>
    <td>−1.298</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>6.4.1.4</td>
    <td>K01968</td>
    <td>POGLOKJJ_05540</td>
    <td>3-methylcrotonyl-CoA carboxylase α subunit</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>4.1.3.4</td>
    <td>K01640</td>
    <td>POGLOKJJ_05539</td>
    <td>hydroxymethylglutaryl-CoA lyase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>1.1.1.35</td>
    <td>K01782</td>
    <td>POGLOKJJ_01493</td>
    <td>3-hydroxyacyl-CoA dehydrogenase</td>
    <td>not significant</td>
    <td>1.8939</td>
  </tr>
  <tr>
    <td>4.2.1.17</td>
    <td>K01692</td>
    <td>POGLOKJJ_02082</td>
    <td>enoyl-CoA hydratase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>1.3.8.5</td>
    <td>K11410</td>
    <td>POGLOKJJ_05538</td>
    <td>short-chain 2-methylacyl-CoA dehydrogenase</td>
    <td>not significant</td>
    <td>not significant</td>
  </tr>
  <tr>
    <td>2.3.1.16</td>
    <td>K00632</td>
    <td>POGLOKJJ_06012</td>
    <td>acetyl-CoA acetyltransferase</td>
    <td>2.448</td>
    <td>not significant</td>
  </tr>
</table>

As expected, some of the enzymes were indeed upregulated in this pathway showing that the hyperproducer does in-fact has increased the production of Acetyl-CoA by other pathways, one such being Leu/Ile. 