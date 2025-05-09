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
vsd <- vst(dds_filt)
pca_data <- plotPCA(vsd, intgroup = "condition", returnData = TRUE)
percentVar <- round(100 * attr(pca_data, "percentVar"))

ggplot(pca_data, aes(PC1, PC2, color = condition)) +
  geom_point(size = 3) +
  labs(title = "PCA Plot: R7 vs HP126",
       x = paste0("PC1: ", percentVar[1], "% variance"),
       y = paste0("PC2: ", percentVar[2], "% variance")) +
  theme_minimal()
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
  scale_color_manual(values = c("Upregulated" = "firebrick", 
                                "Downregulated" = "royalblue", 
                                "Not Significant" = "grey")) +
  labs(title = "Volcano Plot: HP126 vs R7",
       x = "Log2 Fold Change",
       y = "-Log10 Adjusted p-value") +
  theme_minimal() +
  theme(legend.position = "right")
```
</details>

### Analysis between wild-type and HP126 mutant strain

| Details          | Unfiltered | Filtered with CPM of 1 in atleast 3 samples |
|------------------|------------|---------------------------------------------|
| Genes considered | 8407       | 7883                                        |
| DEG's found      | 2747       | 2695                                        |

* PCA

![image](https://github.com/user-attachments/assets/38ba69b6-5b33-4251-a012-34dffe2044b4)

* 
