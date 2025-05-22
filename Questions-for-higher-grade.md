## For Grade 4

### Reads quality control 

***What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?***

FASTQ files carries the nucleotide sequence as well as the quality score of the sequence. 

```
@SIM:1:FCX:1:15:6329:1045 1:N:0:2
TCGCACTCAACGCCCTGCATATGACAAGACAGAATC
+
<>;##=><9=AAAAAAAAAA9#:<#<;<<<????#=
```
Above is an example of a FASTQ entry (from an Illumina read).

* Sequence identifier is at the first line which starts with a `@` followed by an ID
* The raw sequence starts from the second line
* The quality score will be separated from the sequence by a `+`. 

The quality scores are encoded as ASCII characters where each character maps to a Phred score. If the Phred+33 format is used which is standard, then the score is calculated by taking the ASCII code for the character minus 33. Higher score indicates higher confidence in the base calling. 

For paired end identification, each read pair is usually stored in two separate files like `sample_1.fastq` (for forward strand) and `sample_2.fastq` (for reverse strand). It will also be mentioned in the sequence identifier (first line) of the FASTQ read. In the above example, it is mentioned in `1:N:0:2` where the first field before colon indicates the read number; 1 for forward read and 2 for reverse read. 

***What is read preprocessing?***

Read preprocessing is the cleanup step applied to raw reads (both long/short) before using them in assembly and other downstream analyses. It is used to remove low-quality, and potentially unnecessary parts of the read.

In preprocessing, these are done:
* Trimming adapters
* Quality trimming by removing low-quality bases from ends
* Filtering out short reads that are too short after trimming

***What parameters are of interest when looking into read quality?***

Based on the tools I have used for QC, these are the parameters I had an eye on:

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2"><strong>Long reads - Using NanoPlot</strong></td>
    </tr>
    <tr>
      <td>Mean read length and quality</td>
      <td>Average length and basecall quality score across all reads</td>
    </tr>
    <tr>
      <td>N50 Read Length</td>
      <td>Length at which 50% of the total bases are in reads of this length or longer</td>
    </tr>
    <tr>
      <td>Quality score distribution</td>
      <td>Proportion of reads above specific quality thresholds (e.g., Q10, Q15, etc.) which helps to assess the reliability of the dataset.</td>
    </tr>
    <tr>
      <td>Read length distribution</td>
      <td>Graphical depiction of read lengths which is used to spot anomalies or biases.</td>
    </tr>
    <tr>
      <td>Read quality distribution</td>
      <td>Histogram of per-read quality scores (mean Phred score per read).</td>
    </tr>
    <tr>
      <td>Cumulative yield plot</td>
      <td>Total number of bases generated over time — should plateau if the run went well.</td>
    </tr>
    <tr>
      <td>Read length vs average read quality bivariate plot</td>
      <td>Shows the relationship between read length and quality</td>
    </tr>
    <tr>
      <td colspan="2"><strong>Short reads - Using FastQC but assessment done after aggregating reports with MultiQC</strong></td>
    </tr>
    <tr>
      <td>Sequence Quality Histograms</td>
      <td>Histogram of the average quality of reads per position</td>
    </tr>
    <tr>
      <td>Per Sequence Quality Scores</td>
      <td>Plot showing number of reads with an average quality score</td>
    </tr>
    <tr>
      <td>Sequence Length Distribution</td>
      <td>Shows the distribution of the read lengths</td>
    </tr>
    <tr>
      <td>Adapter Content</td>
      <td>Shows the % of adapter contamination at each position</td>
    </tr>
  </tbody>
</table>

### Genome and Metagenome Assembly

***What does it mean to assemble genomic reads and what should the output be?***

Genomic reads are assembled to reconstruct the original genome from these reads by finding overlaps and connecting them into more continuous sequences. The output out of an assembler would be the `.fasta` files of the assembled contiguous sequences/contigs and a report file summarizing statistics about the assembly. (also a log file about the events which happened during assembly)

***What information can you get from the plots and reports given by the assembler (if you get any)?***

For this project, I used both Flye and Canu assemblers. 

From Flye assembler:
* From the assembly_info.txt file, information about each contig is mentioned like coverage, circularity, multiplicity etc.,
* Assembly graph visualizations in form of `.gfa` file, which can be visualized using Bandage

From Canu assembler:
The report `assembly.report` file from Canu is a lot more complex and informative which includes metrics about number of reads, coverage estimates, read length distributions (before/after trimming), contig stats, read classifications (unique, repeat continuous, unique anchor etc.,), estimated error rates and the final contig refinement summary.

***What intermediate steps generate informative output about the assembly?***

| Step              | Tool      | Description                                                 |
|-------------------|-----------|-------------------------------------------------------------|
| Correction and Trimming       | Canu      | Improves read accuracy and quality              |
| Overlap detection | Canu/Flye | Shows read-to-read connectivity                             |
| Graph generation  | Flye      | Shows possible circularity, repeats, or unresolved branches |
| Polishing         | Pilon     | Refines consensus                                           |

***How many contigs do you expect? How many do you obtain?***

In total, 2 contigs was expected. One for _S. rimosus_' genome and one for its linear plasmid. But that was not the case with any of the strains. 

| Strain | Contigs from Flye | Contigs from Canu |
|--------|-------------------|-------------------|
| R7     | 2                 | 5                 |
| HP126  | 4                 | 3                 |
| DV3    | 4                 | 3                 |

***What are “contigs”, “unitigs” and “scaffolds”?***

* Contigs - Continuous sequences assembled from overlapped reads
* Unitigs - These are unambiguous stretches of sequence, but these are smaller than contigs.
* Scaffolds - Ordered contigs connected using read-pair info and may contain gaps. 

***Do you expect the same result between different assemblers, for the same data?***

No, it is simply because both the assemblers used here, use very different approaches for assembly. Even though both assemblers had to work with Canu corrected long reads, Flye uses repeat graphs to resolve structure which is faster. But Canu on the other hand uses an "overlap-layout-consensus" approach and also has a trimming step beforehand. This approach is slower and more conservative than Flye's.

All in all, there were differences seen in metrics like the number of contigs, total genome length assembled, misassemblies etc.,

***What does it mean that coverage of a genome is 98% at depth of 40X?***

It means that 98% of the reference genome is covered by the reads at least once, and since the depth is 40x, on average each base is covered by at least 40 reads. 

***Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?***

Other letters can mostly be expected to be seen in unpolished assemblies.

* `N` - Unknown base
* `R` - Purines; A/G
* `Y` - Pyrimidines; C/T

### Assembly evaluation

***What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.***

| Metric          | Description                                                                                                                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| # of contigs    | Number of contigs in the assembly. Lower number implies higher contiguity - better assembly                                                                                                         |
| NGA50           | Shows the length at which 50% of the aligned assembly is contained in contigs of that length, more stingent than NG50 as it considers portions of the contig which align correctly to the reference |
| # misassemblies | Number of times the contigs deviate from the reference; low count suggest higher structural accuracy of the assembly.                                                                               |

***How does your assembly compare with the reference assembly? What could have caused the differences?***

(Discussed in context of comparing R7 assembly with the assembly submitted by the authors of Beganovic et al., [in NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_022760195.1/))

| Metric     | Public R7 assembly | R7 assembly from Flye | R7 assembly from Canu |
|------------|--------------------|-----------------------|-----------------------|
| Size       | 9,660,595          | 9,653,734             | 9,410,713             |
| # contigs  | 2                  | 2                     | 5                     |
| N50        | 9.4 Mb             | 9.3 Mb                | 9.3 Mb                |
| L50        | 1                  | 1                     | 1                     |

In the paper, the authors had assembled the DNA long reads separately using Flye and Canu whilst also assembled the DNA short reads using Newbler. All these assemblies were then used to put together a more cohesive complete assembly using Consed. This pipeline ensured that a complete assembly was produced for the R7 strain whilst I had assembled the long reads only wwith Flye and Canu separately and chose the best one. 

***Do you think your assembly is better/worse than the public one?***

The assembly I have is slightly worse than the public assembly. Whilst the metrics nearly match upto each other, in assembly from Flye the biggest contig which corresponds to the genome of `S. rimosus` [has a gap](https://github.com/mel-jo/probable-memory/wiki/Assembly-Evaluation#r7-strain), which causes the assembly I got to have a lesser size than the public R7 assembly. In the assembly from Canu, it was even worse with a couple of misassemblies and more contigs. 

When the assemblies for other strains are considered, they are more fragmented and have more gaps/discrepancies in comparison to the public assemblies. 

### Annotation

***What is the difference between structural and functional annotation?***

Structural annotation focuses on identifying the genomic elements in the assembly like CDSs. motifs, tRNAs etc., whilst functional annotations assigns some biological meaning to those identified elements like a GO term or labelling a function. 

***What types of features are detected by the software? Would you trust the prediction of some features over others and why?***

PROKKA can detect CDS, tRNAs, rRNAs, ncRNAs, and signal peptides. Prediction on highly conserved features like rRNAs, tRNAs, core metabolism genes can be very reliable as the sequences would be conserved. But other CDS predictions and those labelled as hypothetical proteins are less reliable due to false positive/incomplete homology in the internal database.

***Why is it more difficult to do the functional annotation in eukaryotic genomes?***

* Eukaryotic genomes are larger and more complex with the added trouble of more introns and more repetitive regions. 
* Many proteins are part of multi-gene families with divergent functions which makes it harder to assign the proper functional term. 
* Non-model organisms lack well-annotated reference genomes making it harder to predict function. 

***How can you evaluate the quality of the obtained functional annotation?***

* By looking at the % of functionally annotated genes (and how many are assigned to be hypothetical proteins)
* Cross checking with a tool like eggNOG-mapper to compare annotations
* Manually checking the terms assigned (not really feasible)
* Checking the consistency of annotation across strains

### Homology Search

***What available variants of Blast+ are out there and what type of query/database do they use?***

BLAST+ comprises of 5 tools which can be used to do local alignment of different types of biological sequences (DNA/AA)

| Type of BLAST | Query/Database                                                                              | Purpose                                          |
|---------------|---------------------------------------------------------------------------------------------|--------------------------------------------------|
| blastn        | NT query against NT database                                                                | similar DNA sequences                            |
| blastp        | AA query against AA database                                                                | similar proteins                                 |
| blastx        | NT query is translated to AA query and then compared against AA database                    | possible protein coding regions in a NT sequence |
| tblastn       | compares a AA query against a NT database translated in all frames                          | DNA regions which could encode a given protein   |
| tblastx       | both NT query and NT database is translated in all frames, and compares the AA translations | distant nucleotide homologies at protein level   |

***How relevant is the output format that you choose?***

The output format depends on the purpose:

* it affects how readable the output needs to be like `.txt` for just looking or `.csv` to see the results in a tabular form etc.,
* if the output needs to be used for some downstream analysis, it has to be produced in a certain specific format. 
For eg: ACT takes in the blast output in form of `.blast`.

### Mapping

***What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?***

Sequence alignment map (SAM) files stores the results of aligning sequencing reads (DNA/RNA/long/short) to a reference genome. This is a sample entry from a `.sam` file generated from mapping a DNA short read onto a genome. 

```
SRR24413071.96  83      contig_3        160334  60      270M    =       160188  -416    CGGCCGCTACCGCATCACCGAACACGGCGACCCGGCCGACCGGATCTCGTACGCGGACTTCGCGGTCGCCCTGCTCGACGAGGCCGAGTCGCCTCGGCATCACCGTGCCGCCGTTTGTGTGCGTGAGGGGTGACGACGACGGATGGCTTCGGCAGGGCCGTCTAAGCCCCCGCTCCCCGCTCCTCCACCCGCCGCGCCGCCAGCGCGAGTTCCGCGGCCACGGGGGCGAGGGCCTCTTCGGTGAGGAAACCCTCTGCCACGGGTATCCCG >;EDB@>9?;B@6?:3B:5FF<7D:BEDDDDCGGGC3GDDCGGGD5GGC=GGEEGCGGGGDGGDGGGGDFFCE>ECGGGGEEEEFGGGGEE>GCEFGFGGFFGEC*GGGEC>E
```
This entry shows the read name, a bitwise flag which shows the nature of the read, the contig of reference genome on which the read got mapped, mapping position of the read, mapping quality, how much of the bases were mapped, sequence of the read and its phred quality. 

Binary alignment map (BAM) files is the binary compression version of SAM files and it is most preferred as they are considerably smaller in size and they can be processed must faster by downstream tools. 

***What percentage of your reads map back to your contigs? Why do you think that is?*** 

Around 20% of the RNA short reads got mapped back to the contigs on the R7 reference genome. A major chunk of the reads do get mapped but they are mapped to the regions of genome which don't have any features attributed to them. 

***What do you interpret from your read coverage differences across the genome?***

There was a visible dip in the mutant strains read coveraged compared to the wild type. This is possible due to the loss in genetic material (and genes) in both the mutants compared to the wild-type strain. 

***Do you see big differences between replicates?*** 

The difference in the reads which got mapped (on regions with features) were not much different between replicates except in one strain. In DV3 strain, a lot more reads got mapped in one replicate compared to the other two replicates. 

### Read Counting

***What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?***

<p align="center">
<img src="https://github.com/user-attachments/assets/9c9a7ea6-63c8-436d-8624-f5e954908163" width="900"/>
</p>

The histogram shows that most of the genes were expressed at low levels whilst a small set of genes were expressed in high rates. This pattern shows that gene expression is not uniform. Some genes are highly active, while many are only weakly expressed or silent. A minimum threshold can be set to determine if a gene is expressed or not. I had used a CPM filter to weed out genes which were not expressed at all. 

### Expression analyses   

***If your expression results differ from those in the published article, why could be?***  

| HP126 vs R7 | In paper | Project |
|-------------------------------------|----------|---------|
| % of genes differentially expressed | 29.3%    | 32.1%   |
| % upregulated                       | 11.1%    | 12.7%   |
| % downregulated                     | 18.3%    | 19.4%   |

The differences are minor. It could be because of the difference in the genes which were predicted. In the paper, 8365 ORFs were found in total. Whereas in the project I found 8523 ORFs in total. This slight discrepancy could have caused the increased % of DEGs. 

***How do the different samples and replicates cluster together?***  

The PCA plot revealed that the RNA-seq replicates from the same strain clustered well together, showing minimal variation between the replicates. On the other hand, the replicates from each strain were clustered away from each other, showing that they have clearly different expression profiles. 

***How did you sort your differential expression results? Why?*** 

I sorted the DE results by adjusted p-values and then selected the genes with the most significant changes (low p_adj values) and an absolute log(fold change) of atleast 1. p_adj values control for multiple testing, so genes with the lowest values are most significant whilst the log2FC cutoff ensures  genes with only biologically meaningful changes are considered. 

***Do you need a normalization step? What would you normalize against? Does DESeq do it?*** 

Normalization is needed because the counts have to be balanced to the differences in sequencing depths and RNA compositions across samples/replicates so that they are comparable. DESeq2 does this on its own by using median of ratios method by estimating size factors for each sample and to normalize raw counts to account for total sequencing depth and composition biases. 

[Source](https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html) 

## For Grade 5

### Reads quality control 

***How is the quality of your data?***

The quality of the data was good already to begin with. 

Paired RNA short reads did not have any problems at all, but on the other hand the paired DNA short reads, especially the reverse strands had some minor % of adapter contamination as well as a drop-off quality at the end. 

***How important is read preprocessing for downstream analyses and why?***

Reads preprocessing is essential to ensure high-quality, accurate and interpretable downstream analyses. The impact of preprocessing depends on the type of read.

In the DNA short reads, preprocessing involved adapter trimming, quality trimming and filtering out shorter reads. These steps are necessary because:

* Low quality bases can cause misalignments during mapping or errors in genome assembly.
* Having reads with adapter contamination at the ends can confuse assemblers, causing contigs to be formed wrongly. 
* Leaving in short reads after trimming can add noise. 

In DNA long reads, Canu correction was done. This step is a bit crucial as these reads already possess more errors with the quality of reads hovering around 12-17. Canu detects and corrects sequencing errors using read self-overlaps. These corrected reads whilst having lower error rates will also have longer usable regions, increasing contiguity and correctness of the assemblies (although polishing was also done after assembly).

***What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?***

After quality control on DNA short reads, I did not have any fails.

![image](https://github.com/user-attachments/assets/aaecdeac-0ef8-4569-b6e1-9f1b09f5682d)

There were a couple of warnings marked on per base sequence content and sequence length distribution. But I do not expect these warnings to create any problems. 

But in contrast, the RNA short reads generated a few fails. But I was not concerned about them and did not perform any quality control there. 

![image](https://github.com/user-attachments/assets/38bced72-903a-40da-8d65-17abedeb321d)

* Overrepresented sequences and Sequence duplication levels: There is a handful of 30-mers which are present in <1% of the reads. But they had no hits from any known source (like adapter), hence it is possible that it is either rRNA, highly expressed mRNA or PCR artifacts. I did not think this was not an issue as in transcriptomic data it's probably expected. 
* Per base sequence content: The nucleotide content fluctuated more in the first 6-7 bases and the last 5 bases. But with the quality of the reads at these positions still holding well, I did not think that I had to worry much about this. 
* Per base GC content: The GC content curve was more narrower and had shifted a little compared to the "expected" normal GC curve. This is expected as well, since transcriptomic data has its own GC bias with the generalized GC curve shown by FastQC not fitting the purpose here. 

### Reads preprocessing

***How many reads have been discarded after trimming?***

| Strain | Initial read count | Reads count after trimming | Reads discarded   |
|--------|--------------------|----------------------------|-------------------|
| R7     | 1433028            | 1097800                    | 335228            |
| HP126  | 1183170            | 934838                     | 248332            |
| DV3    | 1073650            | 825306                     | 248344            |

***How can this affect your future analyses and results?***

Advantages:
* Improved overall data quality by removing unreliable, low-quality and/or adapter contaminated parts of the reads.
* More accurate assemblies can be made.
* Given that around 20-25% of the reads are discarded, it helps to reduce computation time overall during mapping.

Disadvantage:
* If too many reads are discarded, genome coverage depth maybe not be good especially for low-complexity and/or GC-rich regions. 

***How is the quality of your data after trimming?***

* Per-base sequence quality improved, especially at the 3′ ends where low-quality tails were trimmed.
* Ends with adapter contamination was trimmed off, even though the contamination was < 1%. 
* Slight shortening of reads was seen, but majority retained high-quality bases.
* Reads below minimum length threshold were discarded, preserving the integrity of the dataset.

***What quality threshold did you choose for the leading/trailing/sliding window parameters, and why?***

For DNA short reads,
```
ILLUMINACLIP:${ADAPTERS}:2:30:10 \
SLIDINGWINDOW:4:20 MINLEN:150
```

* `ILLUMINACLIP:${ADAPTERS}:2:30:10` trims adapter contamination in the reads with the help of adapter sequences Trimmomatic has inbuilt. 
* `SLIDINGWINDOW:4:20` scans the reads with a 4 base window and trims when the average quality within that window drops below Q20. Q20 was chosen as a threshold because it basically means 99% base call accuracy, which is a good cutoff. 
* `MINLEN:150` removes any reads which are lesser than 150 bp at the end. 

### Genome and Metagenome Assembly 

***What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?***

k-mer is a sequence of k bases from a read. It is typically used in a de Bruikm graph assembler like SPAdes to find the overlaps between reads. 

Small k-mer 
Pro: Better overlap detection and good for low coverage reads
Con: High chance of false overlaps

Large k-mer
Pro: Resolves repeats better and gives higher specificity.
Con: Requires higher coverage.

***Some assemblers can include a read-correction step before doing the assembly. What is this step doing?*** 

In DNA long reads, Canu correction was done. This step is a bit crucial as these reads already possess more errors with the quality of reads hovering around 12-17. Canu detects and corrects sequencing errors using read self-overlaps. These corrected reads whilst having lower error rates will also have longer usable regions, increasing contiguity and correctness of the assemblies (although polishing was also done after assembly). 

### Annotation 

***How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?*** 

| ORFs/CDSs found | In paper | Project |
|------------|----------|---------|
| Chromosome | 8069     | 8226    |
| Plasmid    | 296      | 297     |
| Total      | 8365     | 8523    |

***How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?***  

Around 50% of the CDS's were marked as hypothetical proteins when naive Prokka was run and it dropped to ~25% when Prokka was run with a reference annotated genome. The reason why this happens is because those predicted CDS's do not have significant similarity to any entries from the internal databases Prokka uses for functional annotation, hence labelling them as "hypothetical protein". One way I had implemented to solve this issue was by providing an annotated reference genome which had cut the number of CDS's labelled as hypothetical proteins by half. On top of this, I did an second functional annotation using eggNOG-mapper which cut down the CDS's which were left unlabelled to ~7%.  

### Homology search

***What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?***

e-value is the number of expected hits of similar quality which could be found just by chance in a database. **Lower the e-value**, the better and more significant the match is. It could be dependent on the size of the database as the size increases, the chance to find the query sequence also increases. 

bitscore is a normalized score that considers the alignment score, the scoring system used and corrects them for statistical effects. It gives an idea of how good the alignment is. **Higher bitscore** means its a good alignment. This does not depend on the size of the database as it's just shows the quality of the alignment itself. 
 
### Mapping  

***What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?***

Reasons why mRNA reads cannot map properly:

* Sequencing errors in the reads
* Genetic variations like SNP's, indels etc.,
* Incomplete or incorrect genome annotation
* Reads which span exon-exon junction arent present in the genomic data, which makes mapping hard 
* Contamination of reads from rRNA, plasmids, other organisms, adapters from sequencing etc.,
* Low complexity regions in the genome

Yes it will differ between eukaryotes and prokaryotes. In eukaryotes, mRNA splicing leads to reads spanning exon-exon junctions, hence the aligners must handle such split alignments accordingly (like a splice-aware aligner, STAR). But in prokaryotes there is no splicing so its easier to just map the reads onto the genes. 

***Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?***

* Some reads map to genomic regions not annotated as genes.
* Reads may be from non coding RNAs or other regulatory regions
* Contaminants
* Random sequences or low-complexity reads may fail to map

For total RNA-seq, there is more non-coding and rRNA reads. For mRNA-seq, the proportion of non-coding reads is lower but still present due to incomplete annotation or genomic DNA contamination.

### Expression analyses   

***What effect and implications does the p-value selection have on the expression results?***

The p-value threshold decides which genes are considered significantly expressed. A lower p-value threshold would reduce false positives but increase false negatives missing truly significant genes whilst a higher p-value threshold increases the chances for more false negatives, letting in genes which aren't actually differently expressed. 

***What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?***

p-value is the probability of an observation to occur by chance under null hypothesis. Whilst q-value or adjusted p-value is the minimum false discovery rate at which a test is called significant. In other words, it is the p-value adjusted for multiple testing to control the expected number of false positives. 

The q-value should be used to determine statistical significance when dealing with large data like RNA-seq because thousands of genes are tested here. Using a single p-value would bloat the number of false positives and hence has to be corrected.
  
***What would you do to increase the statistical power of your expression analysis?*** 

In my differential expression analysis, I used some techniques to improve the statistical power: 

* 3 biological replicates per strain was used, which helps to account for biological variability and increases confidence in detected differences.
* Before running DESeq2, I applied a CPM filter keeping genes which had atleast 1 CPM in 3 or more replicates. This removes genes with very low expression, reducing noise and improving the power to detect actually differentially expressed genes.
* DESeq2 is used for normalization and statistical analysis, which models count data accurately and uses shrinkage estimators for fold changes (lfcShrink + apeglm) further stabilizing the results.
* Then I had filtered results based on adjusted p-values, controlling for multiple testing and reducing the risk of false positives.