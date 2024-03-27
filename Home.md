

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

Designated times in hours are mainly meant to estimate the amount of time personally dedicated to a step. This could include running times, waiting times , calibration of settings and github documentation. The dates are the more specific indicator when work should be done on each step, longer steps such as running and queueing can often just be relegated during periods when I am personally busy or asleep.

### Rough estimates for each step


