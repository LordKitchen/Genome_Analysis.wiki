
# Trimming of Illumina short reads

## Initial quality control

There are 4 initial FastQ files containing the Illumina reads for the two investigated mutants in the paper.
- HP126 forward reads
- HP126 reverse reads
- DV3 leading reads
- DV3 reverse reads

Each of these was quality controlled using FastQC 0.11.9 with the command script with the UPPMAX supercomputer.
fastqc /crex/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads/SRR24413065_1.fastq.gz -o ../main_output/HP126_DNA_fastqc_1_attempt/

![](https://drive.google.com/file/d/1THuLU16TqjrAUcalYqmRbdGcWL--dHFF/view?usp=drive_link)
