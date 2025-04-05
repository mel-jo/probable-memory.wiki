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
The long reads are subjected to a quality check before and after processing them with Canu's correction step. Whilst Canu is a typically an assembler, here it is only used for correcting the reads.  

# DNA and RNA Short Reads
