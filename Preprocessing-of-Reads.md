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
The resulting output file `NanoPlot-report.html` has the information required to interpret the quality of these reads, along with a number of plots to study. One plot of importance to just analyze the quality of reads we are starting with is by seeing the Read lengths vs Average read quality plot.

![newplot (1)](https://github.com/user-attachments/assets/1b36a56e-6de0-44d2-8fde-829261e53c5f)

Majority of the reads fall in between an average read score range of 12-17, which is expected from long reads sequenced by Nanopore instruments, with 95.2% of the reads having a quality cutoff score of more than Q10. 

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



# DNA and RNA Short Reads