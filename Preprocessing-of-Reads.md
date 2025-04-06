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
#loading the necessary samples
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
#loading the necessary samples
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
#loading the necessary samples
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
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) : This tool is used to visualize and assess the quality of long reads sequenced from (mostly) Oxford Nanopore instruments. 
* [Trimmomatic](http://www.usadellab.org/cms/index.php?page=trimmomatic) : Canu is a genome assembler designed and optimized for high noise long read data from Nanopore and PacBio instruments. 
* [MultiQC](https://github.com/MultiQC/MultiQC) : Canu is a genome assembler designed and optimized for high noise long read data from Nanopore and PacBio instruments.