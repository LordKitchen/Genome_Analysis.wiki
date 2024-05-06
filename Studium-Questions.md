### 1

A FASTQ file is structured in this way:
- An identifier for the sequence underneath, this contains information on the instrument, flowcell, lane etc.
- The sequence itself.
- Corresponding phred quality score for the sequence, written in ASCII. 

It is one separate FASTQ file per read, so a single-end read contains one FASTQ file while a paired-end read contains two files, such as sample_r1.fast and sample_r2.fastq.

### 2

Read preprocessing is the step of filtering away poor reads, parts of reads containing primers and poor quality sections of a read. The purpose is to obtain higher quality reads and remove duplicates and other chaff.

### 3

Some important parameters are the per-base phred quality scores (we want to know which positions of a read can be kept and which should be trimmed, Illumina reads rapidly decrease in quality after approxmimately 250 bases.). 

The read lengths are important to know since we would preferably want most reads to be relatively long. If most reads are shorter than approximately 100 bp, there might be some problem with the sequencing.

The number of duplicates is important as we generally want as few duplicates as possible. A smaller fraction might be statistically inevitable from the sequencing, but when the fraction of duplicates starts exceeding 10-20% of all reads, then the sequencing has likely gone wrong and the DNA should be re-sequenced.

Other things to check for are GC content, since it should ideally reflect the expected content of the organism that is sequenced.

### 4

See Method "Initial quality control" for more details. In summary: both HP126 and DV3 showed similar qualities. The forward reads were of high quality, with it only dropping under score 20 at approximately 280 bp, while the reverse reads were of poorer quality, dropping under 20 att approximately 200 bp. The absolute majority of reads were between 280 and 300 bp long, and only 2% were duplicates.

### 5

Because bioinformatics, like many other fields, operates under the principle of "garbage in, garbage out" it is important to ensure that the upstream quality is high, since if for instance most of the reads contain lots of low quality bases, it would make the quality of the assembly worse, and therefore the entire process. If no preprocessing is done, we cannot know if something went wrong during the assembly itself, or due to the poor read quality.

### 6

These are generally warnings about the FASTQ file, such as the per base sequence quality dropping below 20 or the GC content being somewhat skewed. Such fails are a good way of quickly knowing if something in the FASTQ file is of bad quality, such as there being many duplicates, but they should still be evaluated by hand. Most of these warnings are likely to be removed after trimming, since we usually check for these during trimming. The issues raised by the "fail" can cause the same downstream problems that have been discussed in previous questions. 

### 7

For the HP126, 16486 reads out of 1183170 were dropped. For DV3, 16250 out of 1073650 were dropped. For both mutants, 95% of forward and reverse only reads were dropped.

### 8

Worst case scenario is that some of these dropped reads contain crucial information that could have contributed to the Pilon assembly, perhaps even misassembling one of the genes relevant to this experiment. Most likely is that the worst reads were dropped and the average quality of the assembly will be improved.

### 9

The quality scores for all reads is now above 20 for all bases, while the mean quality scores for all paired reads is above 25. The sequence length distribution for the reverse paired reads has dropped and clusters in the 200-250 bp region, which is not ideal but should be acceptable. The forward paired reads remain in the 250-300 bp range (Figure 2). 

### 10
I chose the quality threshold of 20 for leading and trailing to filter out anything below 20 in phred quality score. I would've chosen 25, but it would remove and shorten too many reads for a minor improvement in overall quality. Slidingwindow was set to 4:20 as it is the default setting in the trimmomatic documentation, and I had nothing to change there.

### 11

Assembling means that short and/or long reads are used to reconstruct the original genome either by using a reference to fit the reads to, or de-novo approaches to predict the best fit. We essentially want to know how the 500 000 different short reads fit together in relation to each other, or how the nanopore reads fit together. The output should be different contigs and scaffolds that form the genome, with it being output in a FASTA or FASTQ file (at least for flye and pilon).

### 12

The flye de-novo assembler for assembling the nanopore reads outputs a log file which reports on the assembly. This report shows which step of the assembly is being done, what settings are used (such as gap penalties and kmer sizes), how many edges and contigs are produced, number of overlaps, disjoints etc. This is good if we want a more step-by-step evaluation of the assembly process if the later quality evaluation shows a poor assembly. It could be that a bad parameter was used etc.

### 13

As mentioned in the previous question, intermediate steps can yield useful information such as what kind of settings and parameters the algorithm used in case the results proved poor, along with other statistics such as what exactly the aligner did when an error occured or what the quality scores (Q25, Q50) were for the intermediate steps.

### 14

Since it is only a bacterial chromosome, the ideal and expected result would be one single contig. But a handful, such as 1-6 contigs is also a good result, especially if the L50 score is still 1, meaning that one contig still comprises the majority of the assembly. In this case, there were 4 contigs for HP126 and DV3 both.

### 15

A contig occurs when at least two reads overlap and form a contigious sequence. Ideally we want few, large, contigs as it means that the assembly has succeeded in creating a very long contigious sequence with the reads.

Unitigs occur in the assembly graph, a unitig is when there are overlapping fragments in an assembly without there being any competing branches in the graph.

A scaffold a region of the assembly where we know the length between two contigs (often due to a handful of their individual reads overlapping) but are not certain of the composition of the intermediate region. A scaffold is therefore two contigs and a gap of known length between them.

### 16

A k-mer is a genome sequence that is k bases long. They are used for assembling the de Bruijin graphs. From the obtained reads, all possible k-mers are generated and then aligned by attempting to find another kmer with an overlap k-1 long. 

Shorter kmers are less computationally expensive, due to less space being needed to store them and less resources needed to align. Shorter kmers also increases the chance of them overlapping, but are more vulnerable to ambigious results and cannot cover regions such as microsatellites.

Larger kmers are more computationally expensive, but make it easier to avoid noise, cover microsatellites and reduces the ambiguity in the assembly. Since they are longer, the likelihood of several kmers fitting equally well is decreased, and the amount of branches in the de Bruijin graph is decreased.

### 17

From what I understand of the Canu documentation, it employs a read-correction step to prevent false overlaps due to the generally poorer quality of long reads. It filters out those kmers which create false overlaps, allowing its greedy algorthm to then create overlaps without worrying about mismatches.

### 18

Since different assemblers use different algorithms and parameters for their de novo assembly, such as using different kmers and tresholds, the results will likely not be similar between two assemblers. Some assemblers simply interpret a region differently, making it good to investigate at least one alternate assembly before committing an assembly downstream.

### 19

98% coverage means that 98% of the genome is covered by the reads in the assembly. The depth of 40x means that each base has, on average, been sequenced 40 times.

98% coverage should be a good coverage since there are always some small regions that could be hard to assemble or sequence properly. 40x depth gives at least some indication that the sequencing data and assembly is accurate for the covered 98%, due to there being more than a handful of reads that can corroborate. Higher depth is always ideal, though it could be expensive in practise.

### 20

There could be some ambiguous bases in the assembly, which are documented in fasta files. This could for instance be "M" for a base that is either A or C. Gaps shouldn't be present in the assembly due to them being incompatible with contigs being contigous, though I might be wrong.

### 21

- N50 can be used to ascertain the median length of the contigs in the assembly. In this case, the N50 documents the length of the shortest of the longest contigs that cover 50% of the assembly. So in my case, N50 represents the length of contig 1, due to contig 1 covering over 50% of the assembly.

- L50 is the smallest number of contigs required to cover 50% of the assembly. In my case it is 1.

Good assemblies should have large N50 values and small L50 values. They are a good metric for evaluating the quality of the contigs, as we could have 100 contigs in the assembly, but only a single contig covers 90% of the assembly. 

A third measure is the number of mismatches between the assembled sequences and the reads. If there are many mismatches present, the assembly quality is likely poor.

### 22