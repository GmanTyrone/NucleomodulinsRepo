# Bacterial nucleomodulins: a curated list

A curated table of bacterial proteins reported to localize to the host-cell nucleus (nucleomodulins), with the position and nature of the nuclear localization signal (NLS) as reported in their corresponding paper.  
All entries are **experimentally validated** or are homologues of experimentally validated strains.

**Version 1.0, December 2026.** 152 entries from 45 species.

## Files

| File | Contents |
|---|---|
| `nucleomodulins.tsv` | Main table, one row per protein (columns described in `data_dictionary.tsv`). |
| `nls_ranges.tsv` | One row per NLS range, with numeric `start` and `end` columns. Use this if you need machine-readable positions.  It also contains the sequences motifs but not for all |
| `data_dictionary.tsv` | Definition and allowed values for every column. |
| `proteins/` | One FASTA file per protein, named `<accession>.fasta`. Residue positions in the tables refer to these sequences. |

## Tables contents

- 72 proteins have an NLS range (66 short motifs, 6 longer mapped regions, 0 short range without a recorded sequence).
- NLS evidence: 9 experimental, 1 predicted then confirmed, 46 predicted only, 16 range given without a stated evidence type, 80 with no NLS information. This pertains to the NLS not the nuclear localization evidence, which all have or is inferred by homology.
- Import route is reported for 22 proteins; for the other 130 it is unknown (not reported).
- 10 entries are included by homology to a protein with experimental evidence (`localization_evidence = homolog_inferred`).

## How to read the table

- `nls_ranges` are 1-based, inclusive, and numbered on the sequence in `proteins/<accession>.fasta`.
- `nls_evidence` describes the evidence for the NLS itself. `localization_evidence` describes the basis for listing the protein as nuclear. These are separate questions.
- A range with no `nls_sequences` and `nls_range_type = region` marks a mapped terminal domain or fragment, not a short motif.

## Limitations

- Localization claims are taken from the cited papers; individual experiments were not re-done or independently re-verified.
- Host system and experimental method (microscopy, fractionation, etc.) are not yet recorded as columns, and they differ between studies but all are: human cells, other animal cells or yeast.
- Import route is unknown for most entries. Most papers objective was to understand the effects of the proteins not the nuclear localization mechanism.
- 38 identifiers are legacy NCBI GI numbers (`identifier_type = legacy_ncbi_gi`); the matching sequences are provided in `proteins/`.
- The list is a literature collection and is biased toward well-studied pathogens.

## Opening the files

The files are tab-separated UTF-8 text. **Do not open them directly in Excel**: it is a known problem that excel converts residue ranges such as `3-13` into dates. In Excel, use Data > From Text/CSV and set the `nls_ranges` column to Text, or use the numeric `start`/`end` columns in `nls_ranges.tsv`.

## References

1. Ahn, S. H., Lee, J. H. & Lee, J. C. Prediction of Nuclear Targeting Proteins with Nuclear Localization Signals in *Staphylococcus aureus* and Nuclear Targeting of β-lactamase in Host Cells. *J Bacteriol Virol* **45**, 36 (2015).

2. Ambrosi, C. et al. The *Shigella flexneri* OspB effector: an early immunomodulator. *International Journal of Medical Microbiology* **305**, 75–84 (2015).

3. Jose, L. et al. Hypothetical protein Rv3423.1 of *Mycobacterium tuberculosis* is a histone acetyltransferase. *The FEBS Journal* **283**, 265–281 (2016).

4. Wang, J. et al. The mycobacterial phosphatase PtpA regulates the expression of host genes and promotes cell proliferation. *Nature Communications* **8**, 244 (2017).

5. Benabdillah, R., Jaime Mota, L., Lützschwab, S., Demoinet, E. & Cornelis, G. R. Identification of a nuclear targeting signal in YopM from *Yersinia* spp. *Microbial Pathogenesis* **36**, 247–261 (2004).

6. Adcox, H. E. et al. *Orientia tsutsugamushi* Nucleomodulin Ank13 Exploits the RaDAR Nuclear Import Pathway To Modulate Host Cell Transcription. *mBio* **12**, 10.1128/mbio.01816-21 (2021).

7. Steiert, B. et al. The *Chlamydia trachomatis* secreted effector CebN targets nucleoporins and Rae1 to antagonize STAT1 nuclear import. Preprint at https://doi.org/10.1101/2024.04.25.587017 (2025).

8. Bisht, M. K. et al. The PPE2 protein of *Mycobacterium tuberculosis* is secreted during infection and facilitates mycobacterial survival inside the host. *Tuberculosis* **143**, 102421 (2023).

9. Raheem, A. et al. The Identification of a Novel Nucleomodulin MbovP467 of *Mycoplasmopsis bovis* and Its Potential Contribution in Pathogenesis. *Cells* **13**, 604 (2024).

10. Chen, L. et al. A conserved mycobacterial nucleomodulin hijacks the host COMPASS complex to reprogram pro-inflammatory transcription and promote intracellular survival. *eLife* **14**, RP107677 (2026).

11. Chen, L. et al. Mycobacterial metallophosphatase MmpE acts as a nucleomodulin to regulate host gene expression and promote intracellular survival. *eLife* **14**, RP108037 (2026).

12. Chernov, A. V. et al. Mycoplasma CG- and GATC-specific DNA methyltransferases selectively and efficiently methylate the host genome and alter the epigenetic landscape in human cells. *Epigenetics* **10**, 303–318 (2015).

13. Choi, C. H. et al. *Acinetobacter baumannii* outer membrane protein A targets the nucleus and induces cytotoxicity. *Cellular Microbiology* **10**, 309–319 (2008).

14. Zhu, B. et al. Nuclear Translocated *Ehrlichia chaffeensis* Ankyrin Protein Interacts with a Specific Adenine-Rich Motif of Host Promoter and Intronic Alu Elements. *Infection and Immunity* **77**, 4243–4255 (2009).

15. Nishikubo, S. et al. An N-terminal Segment of the Active Component of the Bacterial Genotoxin Cytolethal Distending Toxin B (CDTB) Directs CDTB into the Nucleus. *Journal of Biological Chemistry* **278**, 50671–50681 (2003).

16. Weber, M. M. et al. Identification of *Coxiella burnetii* Type IV Secretion Substrates Required for Intracellular Replication and Coxiella-Containing Vacuole Formation. *Journal of Bacteriology* **195**, 3914–3924 (2013).

17. Eckart, R. A. et al. Antiapoptotic Activity of *Coxiella burnetii* Effector Protein AnkG Is Controlled by p32-Dependent Trafficking. *Infection and Immunity* **82**, 2763–2771 (2014).

18. Burette, M. et al. Modulation of innate immune signaling by a *Coxiella burnetii* eukaryotic-like effector protein. *Proceedings of the National Academy of Sciences* **117**, 13708–13718 (2020).

19. Carey, K. L., Newton, H. J., Lührmann, A. & Roy, C. R. The *Coxiella burnetii* Dot/Icm System Delivers a Unique Repertoire of Type IV Effectors into Host Cells and Is Required for Intracellular Replication. *PLOS Pathogens* **7**, e1002056 (2011).

20. Jubelin, G. et al. Pathogenic Bacteria Target NEDD8-Conjugated Cullins to Hijack Host-Cell Signaling Pathways. *PLOS Pathogens* **6**, e1001128 (2010).

21. Lebreton, A. et al. A Bacterial Protein Targets the BAHD1 Chromatin Complex to Stimulate Type III Interferon Response. *Science* **331**, 1319–1321 (2011).

22. Lebreton, A. et al. Structural Basis for the Inhibition of the Chromatin Repressor BAHD1 by the Bacterial Nucleomodulin LntA. *mBio* **5**, 10.1128/mbio.00775-13 (2014).

23. Kim, D. J. et al. *Helicobacter pylori* proinflammatory protein up-regulates NF-κB as a cell-translocating Ser/Thr kinase. *Proceedings of the National Academy of Sciences* **107**, 21418–21423 (2010).

24. Guralnick, B., Thomsen, G. & Citovsky, V. Transport of DNA into the nuclei of xenopus oocytes by a modified VirE2 protein of *Agrobacterium*. *Plant Cell* **8**, 363–373 (1996).

25. Haraga, A. & Miller, S. I. A *Salmonella enterica* Serovar Typhimurium Translocated Leucine-Rich Repeat Effector Protein Inhibits NF-κB-Dependent Gene Expression. *Infection and Immunity* **71**, 4052–4058 (2003).

26. Horard, B. et al. Paternal transmission of the Wolbachia CidB toxin underlies cytoplasmic incompatibility. *Current Biology* **32**, 1319–1331.e5 (2022).

27. Hou, M. et al. Identification and functional characterization of EseH, a new effector of the type III secretion system of *Edwardsiella piscicida*. *Cellular Microbiology* **19**, e12638 (2017).

28. Hu, M. et al. Nucleolar c-Myc recruitment by a Vibrio T3SS effector promotes host cell proliferation and bacterial virulence. *EMBO Journal* **40**, EMBJ2020105699 (2020).

29. Sun, H., Kamanova, J., Lara-Tejero, M. & Galán, J. E. A Family of *Salmonella* Type III Secretion Effector Proteins Selectively Targets the NF-κB Signaling Pathway to Preserve Host Homeostasis. *PLOS Pathogens* **12**, e1005484 (2016).

30. Kaczmarczyk, S. J., Sitaraman, K., Hill, T., Hartley, J. L. & Chatterjee, D. K. Tus, an *E. coli* Protein, Contains Mammalian Nuclear Targeting and Exporting Signals. *PLOS ONE* **5**, e8889 (2010).

31. Kaur, R., Leigh, B. A., Ritchie, I. T. & Bordenstein, S. R. The Cif proteins from Wolbachia prophage WO modify sperm genome integrity to establish cytoplasmic incompatibility. *PLOS Biology* **20**, e3001584 (2022).

32. Khairalla, A. S. et al. Nuclear trafficking, histone cleavage and induction of apoptosis by the meningococcal App and MspA autotransporters. *Cellular Microbiology* **17**, 1008–1020 (2015).

33. Kibler, C. E. et al. *Ehrlichia chaffeensis* TRP47 enters the nucleus via a MYND-binding domain-dependent mechanism and predominantly binds enhancers of host genes associated with signal transduction, cytoskeletal organization, and immune response. *PLOS ONE* **13**, e0205983 (2018).

34. Kim, Y., Wang, J., Clemens, E. G., Grab, D. J. & Dumler, J. S. *Anaplasma phagocytophilum* Ankyrin A Protein (AnkA) Enters the Nucleus Using an Importin-β-, RanGTP-Dependent Mechanism. *Frontiers in Cellular and Infection Microbiology* **12** (2022).

35. Saha, C. et al. Guide-free Cas9 from pathogenic *Campylobacter jejuni* bacteria causes severe damage to DNA. *Science Advances* **6**, eaaz4849 (2020).

36. Prokop, A. et al. OrfX, a Nucleomodulin Required for *Listeria monocytogenes* Virulence. *mBio* **8**, 10.1128/mbio.01550-17 (2017).

37. Grahl, M. V. C. et al. *Proteus mirabilis* Urease: Unsuspected Non-Enzymatic Properties Relevant to Pathogenicity. *International Journal of Molecular Sciences* **22**, 7205 (2021).

38. Neupane, S. Functional Analysis of *Legionella pneumophila* Effector Protein. Master's Thesis & Specialist Projects (2022). https://digitalcommons.wku.edu/theses/3608

39. Lee, J. H. et al. Prediction and screening of nuclear targeting proteins with nuclear localization signals in *Helicobacter pylori*. *Journal of Microbiological Methods* **91**, 490–496 (2012).

40. Lee, J. C. et al. Prediction of bacterial proteins carrying a nuclear localization signal and nuclear targeting of HsdM from *Klebsiella pneumoniae*. *Journal of Microbiology* **47**, 641–645 (2009).

41. Li, T. et al. SET-domain bacterial effectors target heterochromatin protein 1 to activate host rDNA transcription. *EMBO Reports* **14**, 19 (2013).

42. Lu, D. et al. Identification of potential nucleomodulins of *Mycoplasma bovis* by direct biotinylation and proximity-based biotinylation approaches. *Frontiers in Microbiology* **15** (2024).

43. Zhu, B. et al. *Ehrlichia chaffeensis* TRP120 Binds a G+C-Rich Motif in Host Cell DNA and Exhibits Eukaryotic Transcriptional Activator Function. *Infection and Immunity* **79**, 4370–4381 (2011).

44. Ma, Z. et al. *Brucella abortus* BspJ Is a Nucleomodulin That Inhibits Macrophage Apoptosis and Promotes Intracellular Survival of *Brucella*. *Frontiers in Microbiology* **11** (2020).

45. McSweeney, L. A. & Dreyfus, L. A. Nuclear localization of the *Escherichia coli* cytolethal distending toxin CdtB subunit. *Cellular Microbiology* **6**, 447–458 (2004).

46. Monteiro, I. P. et al. A Search for Novel *Legionella pneumophila* Effector Proteins Reveals a Strain Specific Nucleotropic Effector. *Frontiers in Cellular and Infection Microbiology* **12** (2022).

47. Chan Moon, D. et al. Screening of nuclear targeting proteins in *Acinetobacter baumannii* based on nuclear localization signals. *Research in Microbiology* **163**, 279–285 (2012).

48. Moon, D. C. et al. Nuclear Translocation of *Acinetobacter baumannii* Transposase Induces DNA Methylation of CpG Regions in the Promoters of E-cadherin Gene. *PLOS ONE* **7**, e38974 (2012).

49. Mujtaba, S. et al. Anthrax SET Protein: A POTENTIAL VIRULENCE DETERMINANT THAT EPIGENETICALLY REPRESSES NF-κB ACTIVATION IN INFECTED MACROPHAGES. *Journal of Biological Chemistry* **288**, 23458–23472 (2013).

50. Mukherjee, S. et al. *Yersinia* YopJ Acetylates and Inhibits Kinase Activation by Blocking Phosphorylation. *Science* **312**, 1211–1214 (2006).

51. Nagamatsu, K. et al. *Bordetella* evades the host immune system by inducing IL-10 through a type III effector, BopN. *Journal of Experimental Medicine* **206**, 3073–3088 (2009).

52. Pennini, M. E., Perrinet, S., Dautry-Varsat, A. & Subtil, A. Histone Methylation by NUE, a Novel Nuclear Effector of the Intracellular Pathogen *Chlamydia trachomatis*. *PLOS Pathogens* **6**, e1000995 (2010).

53. Zurawski, D. V., Mitsuhata, C., Mumy, K. L., McCormick, B. A. & Maurelli, A. T. OspF and OspC1 Are *Shigella flexneri* Type III Secretion System Effectors That Are Required for Postinvasion Aspects of Virulence. *Infection and Immunity* **74**, 5964–5976 (2006).

54. Pourpre, R. et al. A bacterial virulence factor interacts with the splicing factor RBM5 and stimulates formation of nuclear RBM5 granules. *Scientific Reports* **12**, 21961 (2022).

55. Lei, L., Dong, X., Li, Z. & Zhong, G. Identification of a Novel Nuclear Localization Signal Sequence in *Chlamydia trachomatis*-Secreted Hypothetical Protein CT311. *PLOS ONE* **8**, e64529 (2013).

56. Rolando, M. et al. *Legionella pneumophila* Effector RomA Uniquely Modifies Host Chromatin to Repress Gene Expression and Promote Intracellular Bacterial Replication. *Cell Host & Microbe* **13**, 395–405 (2013).

57. Schuelein, R. et al. Targeting of RNA Polymerase II by a nuclear *Legionella pneumophila* Dot/Icm effector SnpL. *Cellular Microbiology* **20**, e12852 (2018).

58. Sinclair, S. H. G., Garcia-Garcia, J. C. & Dumler, J. S. Bioinformatic and mass spectrometry identification of *Anaplasma phagocytophilum* proteins translocated into host cell nuclei. *Frontiers in Microbiology* **6** (2015).

59. Abe, A., Nishimura, R., Tanaka, N., Kurushima, J. & Kuwae, A. The *Bordetella* Secreted Regulator BspR Is Translocated into the Nucleus of Host Cells via Its N-Terminal Moiety: Evaluation of Bacterial Effector Translocation by the *Escherichia coli* Type III Secretion System. *PLOS ONE* **10**, e0135140 (2015).

60. Toyotome, T. et al. *Shigella* Protein IpaH9.8 Is Secreted from Bacteria within Mammalian Cells and Transported to the Nucleus. *Journal of Biological Chemistry* **276**, 32071–32079 (2001).

61. Evans, S. M., Rodino, K. G., Adcox, H. E. & Carlyon, J. A. *Orientia tsutsugamushi* uses two Ank effectors to modulate NF-κB p65 nuclear transport and inhibit NF-κB transcriptional activation. *PLOS Pathogens* **14**, e1007023 (2018).

62. Singh, P. R. et al. The *Mycobacterium tuberculosis* methyltransferase Rv2067c manipulates host epigenetic programming to promote its own survival. *Nature Communications* **14**, 8497 (2023).

63. Sharma, N. et al. *Mycobacterium tuberculosis* Protein PE6 (Rv0335c), a Novel TLR4 Agonist, Evokes an Inflammatory Response and Modulates the Cell Death Pathways in Macrophages to Enhance Intracellular Survival. *Frontiers in Immunology* **12** (2021).

64. Bhat, K. H., Srivastava, S., Kotturu, S. K., Ghosh, S. & Mukhopadhyay, S. The PPE2 protein of *Mycobacterium tuberculosis* translocates to host nucleus and inhibits nitric oxide production. *Scientific Reports* **7**, 39706 (2017).

65. Zurawski, D. V. et al. The NleE/OspZ Family of Effector Proteins Is Required for Polymorphonuclear Transepithelial Migration, a Characteristic Shared by Enteropathogenic *Escherichia coli* and *Shigella flexneri* Infections. *Infection and Immunity* **76**, 369–379 (2008).

66. Mishra, P. et al. vp1524, a *Vibrio parahaemolyticus* NAD+-dependent deacetylase, regulates host response during infection by induction of host histone deacetylation. *The Journal of Biochemistry* **171**, 673–693 (2022).

67. Von Dwingelo, J. et al. Interaction of the Ankyrin H Core Effector of *Legionella* with the Host LARP7 Component of the 7SK snRNP Complex. *mBio* **10**, 10.1128/mbio.01942-19 (2019).

68. Sharma, G., Upadhyay, S., Srilalitha, M., Nandicoori, V. K. & Khosla, S. The interaction of mycobacterial protein Rv2966c with host chromatin is mediated through non-CpG methylation and histone H3/H4 binding. *Nucleic Acids Research* **43**, 3922–3937 (2015).

69. Weinthal, D. M. et al. Characterization of nuclear localization signals in the type III effectors HsvG and HsvB of the gall-forming bacterium *Pantoea agglomerans*. *Microbiology* **157**, 1500–1508 (2011).

70. Yaseen, I., Kaur, P., Nandicoori, V. K. & Khosla, S. Mycobacteria modulate host epigenetic machinery by Rv1988 methylation of a non-tail arginine of histone H3. *Nature Communications* **6**, 8922 (2015).

71. Zhang, Y. et al. Nuclear Localization of Effector BPE159: A Pivotal Mechanism for Intracellular Persistence of *Brucella* by Hampering Host Autophagy. *Microorganisms* **14**, 663 (2026).

72. Zhao, G. et al. Novel mycoplasma nucleomodulin MbovP475 decreased cell viability by regulating expression of CRYAB and MCF2L2. *Virulence* **13**, 1590–1613 (2022).

## Contact

lefrancoma@correo.url.edu.gt
