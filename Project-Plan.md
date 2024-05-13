

# Project plan

## Overview

This project is based on the paper "Systems biology of industrial oxytetracycline production in *Streptomyces rimosus*: the secrets of a mutagenized hyperproducer" by Beganovic *et al*. 2023. which investigated the genome, transcriptome and metabolome of the HP126 mutant strain of *S. rimosus* to find why the mutant is more effective at synthesizing the antibiotic oxytetracycline antibiotic compared to the wildtype, and whether the strain can be adapted to produce other similar antibiotics. The latter experiment was done by synthesizing a custom DV3 variant of the HP126 mutant with the cluster for oxytetracycline production removed. 


### The goals of the project are to:
- Use the provided sequence data in Beganovic et al. to replicate the genome assembly and annotation done in the paper, with different software.
- Use the provided sequence data to analyze the differential expression of genes in the R7 wildtype, HT126 mutant and DV3 mutant.
- Compare the synteny between R7, HT126 and DV3.

### The data which will be used in the project:
- Oxford Nanopore sequence data for the HP126 chromosome, FASTq
- Oxford Nanopore sequence data for the DV3 chromosome, FASTq
- Illumina sequence data for the HP126 chromosome, FASTq
- Illumina sequence data for the DV3 chromosome, FASTq
- Illumina sequence data for the HP126 transcriptome, FASTq
- Illumina sequence data for the DV3 transcriptome, FASTq

## Analysis Plan

### Flowchart


```mermaid
  graph TD;
      A[Nanopore DNA]-- FastQ -->B(De novo Assembly / Fly);
      B -- Fasta --> C(Polishing / Pilon);
      C -- Fasta --> D(Annotation / PROKKA);
      C -- Fasta ----> E( Assembly Evaluation / QUAST and Mummerplot);
      C -- Fasta --> F(Mapping / BWA);
      F -- BAM -->G(Feature count / HTseq);
      G -- Table of counts -->H(Differential Expression Analysis / DESeq2-R);
      I[Illumina DNA] -- FastQ --> J(Quality control / FastQC);
      J -- Quality controlled FastQ--> K(Trimming / Trimmomatic);
      K -- Foward&Reverse, paired and unpaired FastQ--> L(Trim Quality control / FASTqc);
      K -- Foward&Reverse, paired and unpaired FastQ --> Y(Convert trimmed reads into BAM);
      Y -- BAM --> C
      M[Illumina RNA] -- FastQ --> F;
      C -- Fasta --> N(Synteny Comparison / BLASTn);
      D -- gff -->G;
      E --> U[Several files, including plots];
      D --> V[Several files, including .gff];

```

## Time Management Plan

Designated times in hours are mainly meant to estimate the amount of time personally dedicated to a step. This could include running times, waiting times , calibration of settings and github documentation. In the future, I might simply rewrite the estimated time to merely indicate the time I should feed into the .sh file for running a pipeline. The dates are the more specific indicator when work should be done on each step, longer steps such as running and queueing can often just be relegated during periods when I am personally busy or asleep. In the time table, * indicates a moderate bottleneck and ** indicates a major bottleneck. This means that I should be prepared to dedicate additional time to these tasks as they might be complicated and/or time-consuming. 

### Rough estimates for each step

| Day   | Step                        | Software         | Estimated Time | Status |
|-------|-----------------------------|------------------|----------------|--------|
| 28/03 | Project Plan                | GitHub           | 8h             |Complete       |
| 01/04 | Quality Control Illumina 1  | FastQC           | 2h             |   Complete     |
| 02/04 | Illumina Trimming           | Trimmomatic      | 3h             | Complete       |
| 02/04 | Quality Control Illumina 2  | FastQC           | 2h             | Complete        |
| 05/04 | Nanopore Assembly           | Flye             | 16h            | Complete       |
| 06/04 | Polishing **                | Pilon            | 5h             |  Complete      |
| 06/04 | Assembly Evaluation         | QUAST mummerplot | 2h             |  Complete     |
| 08/04 | DEADLINE Assembly           | Github           | 4h             |        |
| 09/04 | Annotation                  | PROKKA           | 4h             |     Complete   |
| 12/04 | RNA Mapping      **             | BWA              | 10h            |   Complete     |
| 12/04 | Read Counting **            | HTseq            | 4h             |     Complete   |
| 16/04 | DE analysis    *            | DESeq2-R         | 8h             |     Complete   |
| 19/04 | Comparative Genomics        | BLASTn           | 3h             |    Complete    |
| 02/05 | DEADLINE Mapping            | Github           | 5h             |  Complete      |
| 06/05 | DEADLINE Counting           | Github           | 5h             |  Complete      |
| 08/05 | DEADLINE DE                 | Github           | 5h             |     Complete   |

## Data Management Plan

### Data structure example

- data
   - trimming
     - metadata
     - temporary_files
     - scripts
       - HP126_DNA_trimmomatic_script_2024-04-02.sh
       - DV3_DNA_trimmomatic_script_2024-04-02.sh
       - error.log
     - main_output
       - HP126_DNA_trimmomatic_forward_paired_2024-04-02.fastq.gz
       - DV3_DNA_trimmomatic_reverse_paired_2024-04-02.fastq.gz
     - secondary_output
       - HP126_DNA_trimmomatic_secondary_output_2024-04-02.file
     - input_data
     - README.md
    - assembly

### Explanation

The main file for the data is a folder called "data". Underneath it are folders for each step of the project. Each of these folders contains a folder for metadata, temporary files (all files that are automatically deleted by the program upon finishing), the main output (defined as those output files which will be used further down the pipeline or analysis), the secondary output (defined as the remaining output files), the input data (mainly so that no accident befalls the output data from a previous step) and a folder for the scripts (which also contains space for error files). There should preferably be a readme file to explain parts that could be easy to forget, such as the naming of output files from several failed or experimemtal runs that I might still want to keep stored, as the information would otherwise make an overwhelmingly long output file name. If separate outputs cannot be specified, all output goes to main_output, with the less relevant output files manually sorted to their corresponding directories.

Unless part of a name, such as HP126 or DNA, no capital letters will be used in file or folder naming. The name of all files has to begin with a descriptor of which mutant is employed and whether it is DNA or RNA data. This means that unless required otherwise, all files will begin with "HP126_DNA" etc. The body of the name should preferably contain which software was used and exactly what the data depicts and contains. The date should be contained at the end of the name.

### Storage and Backup plan

Storage will be in four locations
- UPPMAX user storage
- Github
- Personal hard drive
- UPPMAX shared storage

With the UPPMAX user storage containing the master copy which is supposed to be the most up-to-date. All files except those approaching a size in the hundreds of MB are stored there, larger files are stored in the UPPMAX shared storage and accessed remotely.

After every .sh script is executed, the updated script will be pushed to Github, which contains the full file-system but is coded to ignore any moderately large file. Github is mainly for storing script versions. 

Upon a finished step of the analysis plan above, the entire master database is copied over to a personal harddrive. This has no version control and includes even the larger files not present in the UPPMAX user storage.

IF contents on the master copy are irrevocably lost, the latest versions from Github should be pulled, if available. Otherwise, the hard drive copy of the lost files should be uploaded to the UPPMAX storage.
