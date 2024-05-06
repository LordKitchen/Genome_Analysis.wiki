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

### 7

For the HP126, 16486 reads out of 1183170 were dropped. For DV3, 16250 out of 1073650 were dropped. For both mutants, 95% of forward and reverse only reads were dropped.

### 8

Worst case scenario is that some of these dropped reads contain crucial information that could have contributed to the Pilon assembly, perhaps even misassembling one of the genes relevant to this experiment. Most likely is that the worst reads were dropped and the average quality of the assembly will be improved.

### 9

The quality scores for all reads is now above 20 for all bases, while the mean quality scores for all paired reads is above 25. The sequence length distribution for the reverse paired reads has dropped and clusters in the 200-250 bp region, which is not ideal but should be acceptable. The forward paired reads remain in the 250-300 bp range.

### 10
I chose the quality threshold of 20 for leading and trailing to filter out anything below 20 in phred quality score. I would've chosen 25, but it would remove and shorten too many reads for a minor improvement in overall quality. Slidingwindow was set to 4:20 as it is the default setting in the trimmomatic documentation, and I had nothing to change there.

