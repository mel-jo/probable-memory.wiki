# DNA Long Reads

## Tools used in this step
* [Nanoplot](https://github.com/wdecoster/NanoPlot) : This tool is used to visualize and assess the quality of long reads sequenced from (mostly) Oxford Nanopore instruments. 
* [Canu](https://canu.readthedocs.io/en/latest/) : Canu is a genome assembler designed and optimized for high noise long read data from Nanopore and PacBio instruments. 

## Input files for this step
Raw DNA long reads generated from GridION from the _S.rimosus_ strains - R7, HP126, DV3. The files are zipped in `fastq.gz` form. 
| Strain | File                 |
|--------|----------------------|
| R7     | SRR24413072.fastq.gz |
| HP126  | SRR24413066.fastq.gz |
| DV3    | SRR24413081.fastq.gz |

## The Process
### Quality Checking the reads before correction

Nanoplot is used to quality check the long reads before using Canu for correction. 
```
#loading the necessary modules
module load bioinfo-tools
module load NanoPlot

#for read SRR24413066
NanoPlot --fastq /home/melvi/project/data/raw_data/long_reads/SRR24413066.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413066/init_qc 

#for read SRR24413072
NanoPlot --fastq /home/melvi/project/data/raw_data/long_reads/SRR24413072.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413072/init_qc 

#for read SRR24413081
NanoPlot --fastq /home/melvi/project/data/raw_data/long_reads/SRR24413081.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413081/init_qc 
``` 
The resulting output file `NanoPlot-report.html` has the information required to interpret the quality of these reads, along with a number of plots to study. One plot of importance to just analyze the quality of reads we are starting with is by seeing the Read lengths vs Average read quality KDE plot.

<div align="center">

<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/2e5b85b5-d87a-4ad1-866c-d3bb77177560" width="300" /><br><strong>SRR24413066</strong></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/b4cad828-b97e-4627-8bf9-4a3eb53b2778" width="300" /><br><strong>SRR24413072</strong></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/8bb95a03-39f6-40a6-a045-03799ce2d5b0" width="300" /><br><strong>SRR24413081</strong></td>
  </tr>
</table>

</div>

Majority of the reads fall in between an average read score range of 12-17, which is expected from long reads sequenced by Nanopore instruments, with more than 90% of the reads having a quality cutoff score of more than Q10. 

### Correction of the reads

Whilst Canu is typically a genome assembler, in this step it is used for "correcting" the DNA long reads. Typically, longer reads encode more data but they are more error-prone in comparison to shorter reads. Canu utilizes a bottoms-up approach towards making a corrected less-error prone version of those reads:
* Overlapping reads are aligned to each other. 
* Consensus sequences are built based on the overlapping parts of the reads.
* A corrected version of those reads is built based on these consensus reads. 

```
#loading the necessary modules
module load bioinfo-tools
module load canu

#genome size is picked by roughly estimating it from a collection of S. rimosus genome assemblies at NCBI

#for read SRR24413066
INPUT=/home/melvi/project/data/raw_data/long_reads/SRR24413066.fastq.gz
OUTDIR=/proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413066
canu \
  -correct \
  -p SRR24413081 \
  -d "$OUTDIR" \
  genomeSize=9.6m \
  -nanopore-raw "$INPUT"

#for read SRR24413072
INPUT=/home/melvi/project/data/raw_data/long_reads/SRR24413072.fastq.gz
OUTDIR=/proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413072
canu \
  -correct \
  -p SRR24413081 \
  -d "$OUTDIR" \
  genomeSize=9.6m \
  -nanopore-raw "$INPUT"

#for read SRR24413081
INPUT=/home/melvi/project/data/raw_data/long_reads/SRR24413081.fastq.gz
OUTDIR=/proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413081
canu \
  -correct \
  -p SRR24413081 \
  -d "$OUTDIR" \
  genomeSize=9.6m \
  -nanopore-raw "$INPUT"
```

The output corrected long read files are in the form of `fasta.gz`, which can now be evaluated using NanoPlot. 

### Quality Checking the reads after correction

The corrected long reads can be evaluated using NanoPlot again. 

```
#loading the necessary modules
module load bioinfo-tools
module load NanoPlot

#for read SRR24413066
NanoPlot --fastq /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413066/SRR24413066.correctedReads.fasta.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413066/after_qc 

#for read SRR24413072
NanoPlot --fastq /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413072/SRR24413072.correctedReads.fasta.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413072/after_qc  

#for read SRR24413081
NanoPlot --fastq /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/SRR24413081/SRR24413081.correctedReads.fasta.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_longreads/SRR24413081/after_qc  
``` 
The output file `NanoPlot-report.html` from these reads will not be as informative as the reports from the raw long reads were, since all the quality scores are lost when the reads were corrected. Still we can compare the qualities between these reads before and after correction by comparing the raw statistics of the reads. 

| Metric             | SRR24413066 (Raw) | SRR24413066 (Corrected) | SRR24413072 (Raw) | SRR24413072 (Corrected) | SRR24413081 (Raw) | SRR24413081 (Corrected) |
|--------------------|-------------------|--------------------------|-------------------|--------------------------|-------------------|--------------------------|
| Mean read length   | 6909.4            | 18441.2                  | 6973.3            | 16469.3                  | 7708.7            | 19361.5                  |
| Median read length | 5250              | 18633                    | 5501              | 18214                    | 5860              | 18184.5                  |
| STDEV read length  | 5716.9            | 6362.6                   | 5521.9            | 7876.6                   | 6319.8            | 4602.6                   |
| Number of reads    | 235425            | 21239                    | 318490            | 24228                    | 133447            | 19858                    |
| Read length N50    | 10846             | 19611                    | 10626             | 19525                    | 12007             | 19214                    |
| Total bases        | 1.63E+09          | 3.92E+08                 | 2.22E+09          | 3.99E+08                 | 1.03E+09          | 3.84E+08                 |

After Canu correction, all three long reads showed clear improvement in read quality and consistency, with the mean, median and N50 read lengths increasing dramatically after correction, which shows that Canu generated longer and more contiguous reads. (Near doubling of N50 read length in all three cases is a huge support for this) The correction also reduces the number of reads and total bases, as shorter and low-quality reads are filtered out. This leads to having fewer and substantially cleaner reads for genome assembly and other downstream analyses. 

## Output files from this step

`fasta.gz` files of the corrected long reads.

# DNA and RNA Short Reads
## Tools used in this step
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) : Optimized for short reads generated from Illumina sequencing, it helps to assess the quality of reads by providing per-base sequence quality scores and detecting over-represented sequences, GC content bias, and adapter contamination in the reads. 
* [Trimmomatic](http://www.usadellab.org/cms/index.php?page=trimmomatic) : Trimmomatic is used to clean up raw reads by trimming adapters, low-quality bases or specific sequences from the short reads. 
* [MultiQC](https://github.com/MultiQC/MultiQC) : MultiQC can help aggregate reports from tools like FastQC, HISAT2 etc., generated from multiple reads into a single report. 

## Input files for this step
Raw DNA and RNA long reads generated by Illumina MiSeq and NextSeq respectively, from the _S.rimosus_ strains - R7, HP126, DV3. The files are zipped in `fastq.gz` form. 

### Raw DNA short reads
<table>
  <tr>
    <th>Strain</th>
    <th>Strand</th>
    <th>File</th>
  <tr>
    <td rowspan="2">R7</td>
    <td>Forward</td>
    <td>SRR24413071_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24413071_2.fastq.gz</td>
  </tr>
  </tr>
  <tr>
    <td rowspan="2">HP126</td>
    <td>Forward</td>
    <td>SRR24413065_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24413065_2.fastq.gz</td>
  </tr>
  <tr>
    <td rowspan="2">DV3</td>
    <td>Forward</td>
    <td>SRR24413080_1.fastq.gz</td>
  </tr>
  <tr>
    <td>Reverse</td>
    <td>SRR24413080_2.fastq.gz</td>
  </tr>
</table>

### Raw RNA short reads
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

## The Process
### Quality checking before trimming
FastQC is used to evaluate each of these reads. Then MultiQC is used to generate a comparative aggregated report from all results out of FastQC.

```
#loading the necessary modules
module load bioinfo-tools
module load FastQC
module load MultiQC

#qc for DNA short reads
fastqc /home/melvi/project/data/raw_data/DNA_short_reads/*.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_shortreads/init_qc --threads 4

#qc for RNA short reads
fastqc /home/melvi/project/data/raw_data/RNA_short_reads/*.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_shortreads/init_qc --threads 4

#aggregating with multiqc
multiqc /home/melvi/project/analyses_results/preprocess/dna_shortreads/init_qc \
-o /home/melvi/project/analyses_results/preprocess/dna_shortreads/init_qc/multiqc_report

multiqc /home/melvi/project/analyses_results/preprocess/rna_shortreads/init_qc -o \
/home/melvi/project/analyses_results/preprocess/rna_shortreads/init_qc/multiqc_report
```

A quick view into the generated MultiQC reports `multiqc_report.html` gives the following insights about the reads:
* In the RNA short reads, there is no residual adapter sequences in the reads. But on the contrary, there is some % of residual sequences in the reverse strands of DNA short reads. 

![image](https://github.com/user-attachments/assets/27747b24-a523-44cb-95e8-d3b754161d6f)

* In DNA shorts reads, the quality of the reads drops off towards the end. But it is quite evidently worse in the reverse strands, than in the forward strands of the reads. This is basically expected due to the way Illumina sequencing works, as the reverse strand is sequenced after forward strand by which point the fluorescent signal is weaker, background noise is higher, and reagents are more depleted. These problems cumulatively cause a drop off in quality in comparison to forward strands. 

![image](https://github.com/user-attachments/assets/520f3567-51d7-4555-a2da-a82a1ee2bba9)
![image](https://github.com/user-attachments/assets/083c44d0-0ac2-45b6-8770-2e9bc9a9e1a2)

* But in contrast, in RNA short reads the quality is consistent across the entire lengths of those reads. 

![image](https://github.com/user-attachments/assets/185fa080-378e-456f-b1bb-29cbdda21a85)
![image](https://github.com/user-attachments/assets/ae535e13-2214-4a0a-807d-ec8009c423cb)

Based on these results, pre-processing will be only done on the DNA short reads to rectify the issues.

### Pre-processing of DNA short reads

Moving ahead with preprocessing those DNA short reads, Trimmomatic is used. 

```
module load bioinfo-tools
module load trimmomatic

# Paths
IN_DIR="/proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads"
OUT_DIR="/proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads"
ADAPTERS="$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa"

# Loop through read pairs
for R1 in ${IN_DIR}/*_1.fastq.gz
do
    SAMPLE=$(basename ${R1} _1.fastq.gz)
    R2=${IN_DIR}/${SAMPLE}_2.fastq.gz

    echo "Processing $SAMPLE..."

    trimmomatic PE -threads 8 -phred33 \
      $R1 $R2 \
      ${OUT_DIR}/${SAMPLE}_1_paired.fastq.gz ${OUT_DIR}/${SAMPLE}_1_unpaired.fastq.gz \
      ${OUT_DIR}/${SAMPLE}_2_paired.fastq.gz ${OUT_DIR}/${SAMPLE}_2_unpaired.fastq.gz \
      ILLUMINACLIP:${ADAPTERS}:2:30:10 \
      SLIDINGWINDOW:4:20 MINLEN:50
done
```

| Flag used                          | Reason                                                        |
|------------------------------------|---------------------------------------------------------------|
| `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10` | Detects and removes adapter contamination                     |
| `SLIDINGWINDOW:4:20`                 | Trims when average quality in a 4-base window drops below Q20 |
| `MINLEN:50`                          | Discards reads shorter than 50 bp after trimming              |
| `-phred33`                           | Assumes standard Illumina quality encoding                    |


### QC of DNA short reads after trimming

The same approach of FastQC + MultiQC is used to evaluate these processed reads. 

```
#loading the necessary modules
module load bioinfo-tools
module load FastQC
module load MultiQC

#qc for processed DNA short reads
fastqc /proj/uppmax2025-3-3/nobackup/work/melvi/data/processed_reads/DNA_short_reads/*.fastq.gz \
-o /home/melvi/project/analyses_results/preprocess/dna_shortreads/after_qc --threads 8

#aggregating with multiqc
multiqc /home/melvi/project/analyses_results/preprocess/dna_shortreads/after_qc \
-o /home/melvi/project/analyses_results/preprocess/dna_shortreads/after_qc/multiqc_report
```
Looking at the output MultiQC report `multiqc_report.html`, it looks like the problems noticed in these short reads have been resolved.
* The quality of the reads, mainly the reverse strands have been improved drastically.

![image](https://github.com/user-attachments/assets/d669e592-8421-4240-bf63-cef436c93063)
![image](https://github.com/user-attachments/assets/5af0c40e-a3a8-4505-b4fb-111652d0432d)

* There was no residual adapter sequences found in the short reads. 

## Output files from this step
`fastq.gz` of the processed DNA short reads and raw RNA short reads. 


