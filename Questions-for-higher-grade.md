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

**For short reads - FastQC**

Per 


