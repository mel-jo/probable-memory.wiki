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

