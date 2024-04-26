# Feature expression analysis

![heatmap_HP126](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/a3990e0b-2e0f-485b-8408-0ea0daba968d)

![heatmap_HP126_2](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/45f1cadd-6f41-4aed-845d-afccafbd7040)

*Figure 4: Heatmaps of log2fold expression for the HP126 mutant compared to the R7 wildtype. The upper map shows the top 20 features with the highest log2fold absolute value, while the lower map shows the top 21 to 40 features.*

![heatmap_DV3](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/ab7f2d06-ac04-4555-a7e9-2ddc22585dcb)
![heatmap_DV3_2](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/f1990356-06bf-42dc-84d5-0d265d1f063b)

*Figure 5: Heatmaps of log2fold expression for the DV3 mutant compared to the R7 wildtype. The upper map shows the top 20 features with the highest log2fold absolute value, while the lower map shows the top 21 to 40 features.*


![hp126_volcano](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/5959efc3-1629-408f-b3a8-7f5b5626d691)

![dv3_volcano](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/4309a780-0b7e-4c11-86c6-47dda7515757)

*Figure 6: Volcano plots for HP126 (upper) and DV3 (lower) annotated to show the position of the nonhypothetical genes identified in Figure 4.*

![MA_hp126_fil](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/726a6795-d971-4e18-9c6a-3a34a7666e77)

![MA_DV3_fil](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/188af0fa-003f-41f2-9ea5-0b3fa853f812)

*Figure 7: MA plots for HP126 (upper) and DV3 (lower) obtained through LFC shrinking of the data, using the apelgm method*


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

# Synteny

![HP126_vs_R7_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/eb64d591-fa1c-4199-b0f2-339d2681b883)

![DV3_vs_R7_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/95602fcc-ae19-472f-9eba-d57f97c33415)

![HP126_vs_DV3_mummerplot](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/9260e2e4-57c3-4bd2-b6e9-ba05b6433212)

*Figure 8: MUMmerplot alignments for the two assemblies for synteny comparison. A: Alignment comparison between the R7 wildtype and the HP126 mutant. B: Alignment comparison between the R7 wildtype and the DV3 mutant. C: Alignment comparison between the HP126 mutant and the DV3 mutant.*

![syntenyHP126](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/91bda6c1-6934-4a2a-a21d-3add7ffb200f)

![syntenyDV3](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/68a7d557-3fec-4fec-b377-187921eac506)

![syntenyBig](https://github.com/LordKitchen/Genome_Analysis/assets/115065119/33334fcf-c439-487d-923a-dea278ef80c7)

*Figure 9: Artemis Comparisons for the HP126 and DV3 mutants and the R7 wildtype. Red indicates a direct match, while blue indicates an inverted region. A: Synteny comparison between HP126 (upper) and R7 (lower). B: Synteny comparison between DV3 (upper) and R7 (lower). C: Synteny comparison between DV3 (upper) and HP126 (lower).*

















