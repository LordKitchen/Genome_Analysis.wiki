
# Trimming of Illumina short reads

## Initial quality control

There are 4 initial FastQ files containing the Illumina reads for the two investigated mutants in the paper.
- HP126 forward reads
- HP126 reverse reads
- DV3 forward reads
- DV3 reverse reads

Each of these was quality controlled using FastQC 0.11.9 with the command script with the UPPMAX supercomputer.
fastqc /crex/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads/SRR24413065_1.fastq.gz -o ../main_output/HP126_DNA_fastqc_1_attempt/


![wld,f](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/98bbd66e-065a-42b2-a1a5-e4d76332d266)

![lfolfv](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/3415aa54-33af-4849-91ca-30626adb2f2b)

*Figure 1: Quality scores for the DV3 forward reads (above) and DV3 reverse reads (lower).*

These scores are the main way to determine how the trimmomatic trimming should proceed. My priorities for the trimming are to obtain as many reads as possible with a length close to the original 300 bp and also a quality above 20. The full fastqc files can be found in data/fastqc/main_output/pre-trim

## Trimmomatic Trimming

The 4 initial files were input into trimmomatic 0.39 and trimmed. Since the paper specifies that the TruSeq primers were used, the default Illuminaclip TruSeq2 package was utilized. Since both DV3 and HP126 variants performed nearly identically in FastQC, they were trimmed using the same parameters.

trimmomatic PE \
-threads 2 \
-trimlog ../secondary_output/HP126_trimlog.log \
-summary ../secondary_output/HP126_summary_trimmomatic.txt \
$PROJDIR/SRR24413065_1.fastq.gz $PROJDIR/SRR24413065_2.fastq.gz \
../main_output/HP126_DNA_trimmomatic_forward_paired.fastq.gz ../main_output/HP126_DNA_trimmomatic_forward_unpaired.fastq.gz ../main_output/HP126_DNA_trimmomatic_reverse_paired.fastq.gz ../main_output/HP126_DNA_trimmomatic_reverse_unpaired.fastq.gz \
ILLUMINACLIP:TruSeq2-PE.fa:2:30:10 \
LEADING:20 \
TRAILING:20 \
SLIDINGWINDOW:4:20 \
MINLEN:70

The main issue to obtaining the ideal trimmed reads mentioned above are the reverse reads, which are of poorer quality. Trimming with a quality treshold of 20 results in the majority of trimmed reverse reads having a length between 200-250 which is shorter than 300. While it was possible to lower the quality treshold to 15, or 10, I did not find it worth sacrificing read quality for slightly longer reverse reads. The minlen parameter was preferred at approximately 200 bp, but it somehow greatly reduced the amount of available paired reads of a length close to 300bp in exchange for more unpaired reads - which will not actually be used for anything. Therefore my optimum was decided on a minlen of 70 - mainly to remove any exceedingly short reads. All other settings such as slidingwindow were left as defeault indicated by the trimmomatic documentation.

Input Read Pairs: 1073650

Both Surviving Reads: 982975

Both Surviving Read Percent: 91.55

Forward Only Surviving Reads: 68672

Forward Only Surviving Read Percent: 6.40

Reverse Only Surviving Reads: 5753

Reverse Only Surviving Read Percent: 0.54

Dropped Reads: 16250

Dropped Read Percent: 1.51

## Trim quality control

A FastQC to MultiQC pipeline was employed to quickly obtain a MultiQC evaluation of the trimmed reads.

#Name of the output directory inside main_output

OUTPUT=trim_20_min_70

#Runs fastqc, takes all files from input data and outputs html and zip in designated out.

fastqc ../input_data/* -o ../main_output/$OUTPUT

#Multiqc takes the output zip files and makes its own output to the same directory. -f overrides old names.

multiqc ../main_output/$OUTPUT -o ../main_output/$OUTPUT -f

![fastqc_per_base_sequence_quality_plot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/10ce7be1-9f5b-4198-90c2-78d7e4fe5411)


![fastqc_sequence_length_distribution_plot (1)](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/1fda9852-d3f5-4066-a6d3-7295c1ea6edf)

*Figure 2: Upper: Shows the MEAN phred quality score for each position for the different files. The four curves with the lowest quality are for the unpaired reads and therefore not relevant to this work. Lower: Shows the length distribution after trimming for all the 8 files. The main reads visible in the graph are the paired reads, the unpaired reads are too rare to be clearly distinguishable from 0.*

The mean quality scores for all paired reads is above 25, which is good. The sequence lengths for the paired forward reads are mostly between 280-300 bp which is good. While the lengths for the reverse paired reads is not ideal, between 200-260 bp, they are still long enough and should be of high phred score quality.

The individual fastqc files and the multiqc file can be found in: data/fastqc/main_output/trim_20_min_70
# Genome Assembly

## De novo assembly of nanopore reads

The Oxford nanopore reads for HP126 and DV3 were assembled using Flye 2.9.1 with the default settings for assembling a non HQ nanopore sequence (<20% error) https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md. The command used was:

flye --nano-raw $PROJDIR/SRR24413080.fastq.gz --out-dir ../main_output/ --threads 2

This output an assembly fasta file for each variant.

## Polishing of assembly using Pilon

### Alignment of Illumina reads to assembly

The forward and reverse paired Illumina reads from the trimming step were aligned to the nanopore assembly using BWA 0.7.17.

bwa index ../input_data/HP126_flye_assembly.fasta

bwa mem ../input_data/HP126_flye_assembly.fasta ../input_data/HP126_DNA_trimmomatic_forward_paired.fastq.gz ../input_data/HP126_DNA_trimmomatic_reverse_paired.fastq.gz > ../temp_files/HP126_bwa_alignment.sam

The aligned sam file was then converted to a sorted bam file using samtools 1.19 which can be used for Pilon polishing.

samtools view -b ../temp_files/HP126_bwa_alignment.sam > ../temp_files/HP126_bwa_alignment.bam

samtools sort ../temp_files/HP126_bwa_alignment.bam -o ../temp_files/HP126_bwa_alignment_sorted.bam

samtools index ../temp_files/HP126_bwa_alignment_sorted.bam

### Pilon

Pilon 1.24 was used to polish the initial nanopore assembly with the help of the sorted bam file containing the alignment between the Illumina reads and the nanopore assembly. The bam file was specified as --frags since the alignment consists of fragment paired-end alignments made using BWA. Since the input files are from prokaryotes and fairly standard in format along with having good quality, no additional settings were used for Pilon. https://github.com/broadinstitute/pilon/wiki/Requirements-&-Usage

java -jar $PILON_HOME/pilon.jar --genome ../input_data/HP126_flye_assembly.fasta --frags ../temp_files/HP126_bwa_alignment_sorted.bam --output ../main_output/HP126 --threads 2

A quick preliminary quality control was made for both the HP126 and DV3 polished assemblies. They were compared with the initially provided reference genomes using BLASTn. Both comparisons yielded a 99% identity and an E-value of 0. Indicating that the assembly may be of high quality.

## Assembly Quality control

### MUMmerplot

MUMmer 4.0.0 was used. The nucmer comparer was used to compare the assembly to a known and finished assembly reference from the article.

nucmer --delta ../temp_files/HP126_mummer.delta --threads 2 ../input_data/HP126_genome.fasta ../input_data/HP126.fasta

The output delta file was then forwared to mummerplot, using the settings --filter and -l to only display the best alignments and format the plot toward a clear diagonal.

mummerplot --filter -R ../input_data/HP126_genome.fasta -Q ../input_data/HP126.fasta -l -p HP126_mummerplot ../temp_files/HP126_mummer.delta

![HP126_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/2d208a3e-27ea-4bba-acd0-32a148ac2c88)

![DV3_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/be8edf7c-6144-4c7e-aad4-0ebab253e49b)
*Figure 3: Shows the mummerplots for the HP126 strain (above) and the DV3 strain (below).

### QUAST

QUAST 5.0.2 was used to obtain a quality report for the assemblies compared to their known and finished respective references from the article. 

python /sw/bioinfo/quast/5.0.2/rackham/bin/quast.py \
-o ../main_output/quast/HP126 \
-R ../input_data/HP126_genome.fasta \
-t 2 \
../input_data/HP126.fasta

Some choice statistics for the QUAST output were:

HP126:
N50 = 6.9 Mbp, total length = 8.7 Mbp
L50 = 1
#Contigs = 4
#Misassemblies = 0
#Mismatches per 100 kbp = 0.23

DV3:
N50 = 7 Mbp, total length = 8.7 Mbp
L50 = 1
#Contigs = 4
#Misassemblies = 0
#Mismatches per 100 kbp = 0.18

More statistics, including Nx plots and GC plots can be found under data/assembly_quality/main_output

### Evaluation
Both MUMmerplots show good and contigous alignments with their respective references, there are some interesting differences between HP126 and DV3, such as there not any match in the second longest contig. This is, however, not visible on the QUAST report where all contigs are aligned correctly for both HP126 and DV3.

The reports show very good N50 and L50 values for both assemblies, along with no misassemblies and a very low density of mismatches. A difference between HP126 and DV3 here is that the genome fraction for HP126 is 90.5%, while it is 80.8 % for DV3.

Combined with the earlier preliminary BLASTn alignment done, these results indicate that the assembly was done correctly, especially in regards to generating a comparable assembly to that of the article. 

# Annotation

PROKKA 1.45-5b58020 was used to annotate the Pilon assemblies. Default settings were used as the organisms are bacteria and not model organisms. Furthermore, the data is of high quality for both strains, so no extra settings were required.

prokka \
--outdir ../main_output/ \
--force \
--prefix HP126_ \
../input_data/HP126_assembly.fasta

# RNA Mapping

Each strain has three transcriptomic analysis results, in two files for each, one forward and one reverse. These are Illumina short reads for RNA. Each of the Illumina files was aligned separately to the Pilon assembly using BWA 0.7.17. To create a reference, the HP126 and DV3 assemblies were also aligned to the R7 wildtype RNA reads. This reference permitts comparison between the expression levels for both mutants in a similar vein to figures 4 and 5 of the paper.

The RNA reads were also quickly evaluated using the same FASTQC to MultiQC pipeline as described above. The MultiQC result confirmed that all RNA reads had mean quality scores above 30 and that the majority were also of good length (slightly above 70bp)

bwa index ../input_data/HP126_assembly.fasta 

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516459_1.fastq.gz $PROJDIR/SRR24516459_2.fastq.gz > $STORAGE/HP126_RNA_align_c.sam &

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516460_1.fastq.gz $PROJDIR/SRR24516460_2.fastq.gz > $STORAGE/HP126_RNA_align_b.sam &

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516461_1.fastq.gz $PROJDIR/SRR24516461_2.fastq.gz > $STORAGE/HP126_RNA_align_a.sam &

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516462_1.fastq.gz $PROJDIR/SRR24516462_2.fastq.gz > $STORAGE/HP126_RNA_align_R7_c.sam &

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516463_1.fastq.gz $PROJDIR/SRR24516463_2.fastq.gz > $STORAGE/HP126_RNA_align_R7_b.sam &

bwa mem ../input_data/HP126_assembly.fasta $PROJDIR/SRR24516464_1.fastq.gz $PROJDIR/SRR24516464_2.fastq.gz > $STORAGE/HP126_RNA_align_R7_a.sam &

wait

Samtools was then used as described in the Pilon section to convert the sam output to an indexed bam file.

# Feature Counting
## Htseq

Htseq 2.0.2 was used to count the features for the 12 different RNA alignments previously obtained from the BWA step. Htseq-count was used with the feature type -t CDS, as we're observing coding sequences. The id attribute selected was -i ID and since the BWA data is paired-end, the order -r was set as "pos" since that is the sorting employed by samtools sort in the previous step. Beganovic *et al* used the FeatureCounts setting -s = 1, meaning that only the forward RNA strand was investigated, so -s 1 was also used in Htseq.

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_a.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_a.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_b.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_b.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_c.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_c.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_R7_a.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_R7_a.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_R7_b.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_R7_b.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/HP126_RNA_align_sorted_R7_c.bam $ANNOTATION/HP126_prokka.gff > ../main_output/HP126_htseq_R7_c.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/DV3_RNA_align_sorted_a.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_a.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/DV3_RNA_align_sorted_b.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_b.txt &

htseq-count -t CDS -f bam -s yes -t ID -r pos $RNA/DV3_RNA_align_sorted_c.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_c.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/DV3_RNA_align_sorted_R7_a.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_R7_a.txt &

htseq-count -t CDS -f bam -s yes -i ID -r pos $RNA/DV3_RNA_align_sorted_R7_b.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_R7_b.txt &

htseq-count -t CDS -f bam -s yes -t ID -r pos $RNA/DV3_RNA_align_sorted_R7_c.bam $ANNOTATION/DV3_prokka.gff > ../main_output/DV3_htseq_R7_c.txt &

wait

12 files in total were obtained.

-HP126 condition a counts
-HP126 condition b counts
-HP126 condition c counts

-R7 to HP126 condition a counts
-R7 to HP126 condition b counts
-R7 to HP126 condition c counts

-DV3 condition a counts
-DV3 condition b counts
-DV3 condition c counts

-R7 to DV3 condition a counts
-R7 to DV3 condition b counts
-R7 to DV3 condition c counts

where the R7 counts are from the R7 RNA aligned to either the HP126 or DV3 assemblies and annotations


## DESeq2

The main analysis was done using the R package DESeq2 obtained from BiocManager 3.18 in Rstudio. These results can be found under the "results" section of this wiki.

Two DESeq2 datasets were made from the data, one dataset for the comparison between HP126 and R7 expression and another for comparing DV3 to R7 expression. A direct comparison between the two mutants was not made, since the respective annotations employ fundamentally different tags and labels.

HP126Table <- data.frame(sampleName = HP126Files,
                          fileName = HP126Files,
                          condition = HP126Condition)
HP126Table$condition <- c("HP126", "HP126", "HP126", "R7", "R7", "R7")

A results table for each dataset was produced using the DESeq2 command "results()". Using the result table, the datasets were filtered to exclude all features with a p-value above 0.05. 

### Heatmap

A heatmap showing the highest log2fold difference between a mutant and the wildtype R7 was made using pheatmap with normtransformed DESeq2 data. Two maps were made for each mutant, one for the top 20, and another for the top 21 to 40 features in terms of log2fold change.

log2FC_values <- resH_filtered$log2FoldChange
select <- order(abs(log2FC_values), decreasing=TRUE)[1:20]

#Heatmap

df <- as.data.frame(colData(ddsHP126_filtered))
pheatmap(assay(ntdH)[select,], cluster_rows=FALSE, show_rownames=TRUE,
         cluster_cols=FALSE, annotation_col=df)


### Volcano plots

A simple volcano plot was made for each mutant using ggplot2. The script can be found in the DESeq2 rscript in this github.

### MA plots

An MA plot was made for each mutant, the datasets were log fold change shrunk "lfcshrink" using the *apeglm* method for shrinkage (Zhu *et al* 2018). 

# Synteny

To determine synteny, the assemblies were blasted against the R7 reference and themselves with 99% identity threshold, as employed in Beganovic *et al* 2023. The three result tables were forwarded to Artemis Comparison Tool, where a standard synteny comparison graph was made. 

#Compare HP126 with reference genome using 99% identity threshold

blastn -query ../input_data/HP126.fasta -db R7_db -out ../main_output/HP126_vs_reference.txt \
       -perc_identity 99 -outfmt 6

#Compare DV3 with reference genome using 99% identity threshold

blastn -query ../input_data/DV3.fasta -db R7_db -out ../main_output/DV3_vs_reference.txt \
       -perc_identity 99 -outfmt 6

#Compare genome1 with genome2 using 99% identity threshold

blastn -query ../input_data/HP126.fasta -db DV3_db -out ../main_output/HP126_vs_DV3.txt \
       -perc_identity 99 -outfmt 6
















