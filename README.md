# Project 3: Read Trimming and Quality Control

## Objective
To improve sequencing read quality using Trimmomatic and evaluate quality before and after trimming using FastQC.

## Tools Used
- FastQC
- Trimmomatic
- Ubuntu (WSL)

## Trimmomatic Parameters
- ILLUMINACLIP
- LEADING:3
- TRAILING:3
- SLIDINGWINDOW:4:15
- MINLEN:36

## Workflow
1. Run FastQC on raw reads.
2. Trim reads with Trimmomatic.
3. Run FastQC on trimmed reads.
4. Compare FastQC reports.

## Files
### Raw Reads
- reads/D1A6.fastq.gz

### Trimmed Reads
- reads/D1A6_trimmed.fastq.gz

### FastQC Before Trimming
- raw_fastqc/D1A6_fastqc.html
- raw_fastqc/D1A6_fastqc.zip

### FastQC After Trimming
- trimmed_fastqc/D1A6_trimmed_fastqc.html
- trimmed_fastqc/D1A6_trimmed_fastqc.zip

## Conclusion
Trimming removed low-quality bases and adapter contamination, resulting in improved sequence quality in the FastQC report.

## Author 
Popoola Abdulgafar 
