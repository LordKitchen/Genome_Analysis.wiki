# Feature expression analysis

## Analysis of HP126 features

![heatmap_HP126](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/a3990e0b-2e0f-485b-8408-0ea0daba968d)

![heatmap_HP126_2](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/45f1cadd-6f41-4aed-845d-afccafbd7040)

*Figure 4: Heatmaps of log2fold expression for the HP126 mutant compared to the R7 wildtype. The upper map shows the top 20 features with the highest log2fold absolute value, while the lower map shows the top 21 to 40 features.*

The biggest distinguishing feature between the HP126 mutant and the wildtype appears to be the expression of anhydrotetracycline hydroxylase (OxyS) which has a log2 fold difference of 10 (Figure 4 A). The OxyS gene appears to therefore not be expressed in HP126. The anhydrotetracycline from OxyS is important for the final conversion of pretetramide to oxytetracycline, making this a confusing result since it would indicate that a wildtype strain is outperforming the mutant strain specifically used for industrial oxytetracyline production. 

Another notable gene is the DrrA gene (4 B), encoding for Daunorobucin resistance, which is much more highly expressed in the wildtype strain. This could indicate that the wildtype has either developed a more active resistance against the antibiotic, or that the mutagenenesis process for HP126 has rendered the resistance gene more dormant, though this is only a guess.


## Analysis of DV3 features

![heatmap_DV3](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/ab7f2d06-ac04-4555-a7e9-2ddc22585dcb)
![heatmap_DV3_2](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/f1990356-06bf-42dc-84d5-0d265d1f063b)

*Figure 5: Heatmaps of log2fold expression for the DV3 mutant compared to the R7 wildtype. The upper map shows the top 20 features with the highest log2fold absolute value, while the lower map shows the top 21 to 40 features.*

Much like the HP126 comparison, the OxyS gene shows a large log2 difference in expression. Unlike the HP126 mutant, this result seems more plausible since the key difference between DV3 and HP126 is the removal of the oxytetracyline cluster, making it plausible for genes such as OxyS which are essential in its production becoming downregulated.

The chaplin A and D genes are highly downregulated (Figure 5A) which does correspond to an observed difference made in the paper between the wildtype and the two mutants. HP126 and its derived DV3 mutant are unable to form into dense pellets which would otherwise make oxytetracyline production harder. The paper speculates that the downregulation of Chaplins could have contributed to this morphological difference, as they are proteins involved in the formation of hyphae. The "extracellular small neutral protease" in figure 4 for the HP126 mutant could also be one such protein. 

![hp126_volcano](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/5959efc3-1629-408f-b3a8-7f5b5626d691)

![dv3_volcano](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/4309a780-0b7e-4c11-86c6-47dda7515757)

*Figure 6: Volcano plots for HP126 (upper) and DV3 (lower) annotated to show the position of the nonhypothetical genes identified in Figure 4.*

![MA_hp126_fil](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/726a6795-d971-4e18-9c6a-3a34a7666e77)

![MA_DV3_fil](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/188af0fa-003f-41f2-9ea5-0b3fa853f812)

*Figure 7: MA plots for HP126 (upper) and DV3 (lower) obtained through LFC shrinking of the data, using the apelgm method*

## Analysis of CoA thioester producing gene expression


| Annotation                                 | HP126 (log2fold) | DV3 (log2fold) | Statistically significant |
|--------------------------------------------|------------------|----------------|---------------------------|
| alpha-keto acid dehydrogenase complex      |     -4.5         |     -2.5       | No                        |
| 1,2-Phenylacetyl-CoA epoxidase, subunit E  |     -2.9         |     -1.0       | No                        |
| 1,2-Phenylacetyl-CoA epoxidase, subunit D  |     -5.3         |     -2.0       | No                        |
| 1,2-Phenylacetyl-CoA epoxidase, subunit C  |     -0.9         |     -0.9       | No                        |
| Phenylacetate-CoA ligase                   |     1.5          |     2          | No                        |
| Coenzyme A biosynthesis protein CoaBC      |     -0.9         |     -1.3       | No                        |
| Propionyl-CoA carboxylase beta chain       |     1.8          |     1.0        | No                        |
| Branched-chain-amino-acid aminotransferase |     0.3          |     0.6        | No                        |
| Crotonyl-CoA hydratase                     |     0.7          |     0.8        | No                        |
| Valine dehydrogenase                       |     1.7          |     2.4        | No                        |
| 3-hydroxybutyryl-CoA dehydrogenase         |     -0.2         |     0.2        | No                        |
| Methylmalonyl-CoA mutase                   |     0.7          |     1.8        | No                        |
| 3-hydroxybutyryl-CoA dehydrogenase         |     -1.1         |     0.7        | No                        |

*Table 1: This is a table based on Table 2 of Beganovic et al 2023 which compares the log2 fold expression of genes associated with CoA thioester metabolism to the wildtype R7. It also indicates whether a feature is significant (p-value < 0.05).*

Table 2 of Beganovic *et al* 2023 was replicated (Table 1) with the purpose of investigating whether a similar difference in the expression of CoA thioester components between HP126 and DV3 could be found in my own analysis. The lack of oxytetracyline production in DV3 results in an increase of CoA esters that are not used during oxytetracycline production and therefore a major difference in the expression of genes encoding its production compared to HP126. Table 1 did not show any comparable results and none of the genes were significant (p-value < 0.05) which means that the data quality is too poor for any analysis to be made.

## Summary of features

The volcano plots in figure 6 shows that the top features in the heatmaps for HP126 and DV3 are well outside the middle of the volcano and can therefore be considered significant and relevant. Furthermore, the shape of the volcano plots in figure 6 and the MA plots in figure 7 show that the genes have been normalized correctly and do not have a strange distribution to them. The genes in the MA plots cluster near y=0 while in the volcano plots they cluster near y = 0 and x = 0.

While most of the features with the highest log2 fold values are either hypothetical proteins or seemingly unrelated to oxytetracyline production (such as guanine permease), there were some, such as OxyS and Chaplin A and D which could be associated with oxytetracycline production and the results found in Beganovic *et al* 2023. It is possible that the expression of more unrelated genes such as guanine permease does differ between the mutants and R7, due to the mutagenesis process behind industrial overproducers such as HP126 largely being a black box of information. 

A comparison between HP126 and DV3 was not possible due to the annotation using fundamentally different systems. The annotated locus tags were different in naming, numbering and position, making it impossible to do a direct comparison between the mutants without re-doing much of the analysis pipeline. While barely any features in figures 4 and 5 were shared by the two mutants (with OxyS being a notable exception), the most likely explanation for that difference is that most of the features were pruned for not being statistically significant enough. This is probably why chaplins A and D did not appear in the heatmap for HP126 as they were not significant enough.

Concering the anhydrotetracycline gene expression, there are several possible explanations for its lack of expression in the HP126 mutant. One possible explanation is that the Prokka annotation was insufficient and incorrectly labeled the feature for both mutants, issues with annotation are further discussed in the Overall discussion. A second explanation is that there is an as-of-yet unknown reason for why this gene actually is underexpressed in the hyperproducing strain, despite supposedly being important for the final step of oxytetracycline synthesis. Since OxyS is not discussed or documented in Beganovic *et al* 2023, there is little information to work from.

# Synteny

![HP126_vs_R7_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/eb64d591-fa1c-4199-b0f2-339d2681b883)

![DV3_vs_R7_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/95602fcc-ae19-472f-9eba-d57f97c33415)

![HP126_vs_DV3_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/9260e2e4-57c3-4bd2-b6e9-ba05b6433212)

*Figure 8: MUMmerplot alignments for the two assemblies for synteny comparison. A: Alignment comparison between the R7 wildtype and the HP126 mutant. B: Alignment comparison between the R7 wildtype and the DV3 mutant. C: Alignment comparison between the HP126 mutant and the DV3 mutant.*

![syntenyHP126](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/91bda6c1-6934-4a2a-a21d-3add7ffb200f)

![syntenyDV3](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/68a7d557-3fec-4fec-b377-187921eac506)

![syntenyBig](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/33334fcf-c439-487d-923a-dea278ef80c7)

*Figure 9: Artemis Comparisons for the HP126 and DV3 mutants and the R7 wildtype. Red indicates a direct match, while blue indicates an inverted region. A: Synteny comparison between HP126 (upper) and R7 (lower). B: Synteny comparison between DV3 (upper) and R7 (lower). C: Synteny comparison between DV3 (upper) and HP126 (lower).*

The largest and therefore most visible difference in synteny between R7 and the two mutants is a large inversion which can be seen in Figure 3A of the paper, where regions 3 and 5 switch places and are inverted. This inversion can be seen clearly in both Figure 8A-B and Figure 9A-B meaning that the assembly and Blastn comparisons seem to have been sucessful. The synteny comparison between HP126 and DV3 in Figure 8C and Figure 9C show that the genomes are virtually identical, which corresponds to the main difference between the two mutants being the removal of the oxytetracycline cluster, a region too small to be easily observed in MUMmerplot or ACT. 

# Overall Discussion

While 
















