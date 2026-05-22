## Assembly (Canu)

**Purpose:** Purpose of assembly is to reconstruct the genome of _E. faecium_ to then be able to use the reconstructed genome for downstream analyses.

### Assembly Read Statistics

| Metric | Raw Reads | Corrected/Trimmed Reads |
|---|---:|---:|
| Number of reads | 100,836 | 12,659 |
| Total bases (bp) | 533,813,323 | 102,240,457 |
| Estimated coverage | 177.9× | 34.1× |
| Read N50 (bp) | 6,915 | 8,259 |
| Mean read length (bp) | 5,295 | 8,076 |
| Maximum read length (bp) | 23,199 | 16,805 |

**Discussion:** Sequencing produced 100836 raw reads totaling 533,813,323 bps with an estimaed coverage of 178x coverage and a N50 of 6915 bp. After correction/trimming with Canu number of reads reduced to 12659 reads totaling 102,240,457 bps with an estimated coverage of 34x and a increased N50 of 8259 bp. Correction/Trimming removed many noisy reads and N50 increased resulting in a higher quality dataset

---

### Contig Details
```bash
grep ">" ~/genome_analysis/analyses/02_assembly/canu/efaecium_e745.contigs.fasta
```

| Contig ID   | Length (bp) | Reads | Repeat | Bubble | Circular | Trim Range     |
|-------------|------------|-------|--------|--------|----------|----------------|
| tig00000001 | 2763566    | 11718 | no     | no     | no       | 0–2763566      |
| tig00000002 | 216000     | 649   | no     | no     | no       | 0–216000       |
| tig00000003 | 28873      | 43    | no     | no     | no       | 0–28873        |
| tig00000004 | 14734      | 7     | no     | no     | no       | 0–14734        |
| tig00000005 | 40013      | 137   | no     | no     | yes      | 5972–38394     |
| tig00000006 | 15015      | 16    | no     | yes    | no       | 0–15015        |
| tig00000007 | 16044      | 9     | no     | no     | yes      | 2415–13170     |
| tig00000008 | 24836      | 29    | no     | no     | no       | 0–24836        |
| tig00000009 | 16483      | 18    | no     | no     | yes      | 2500–11818     |

**Discussion:** 
Result from assembly (Canu) generated 9 sequences containing 8 primary contigs and 1 bubble contig. The paper reported 7 contigs (6 complete plasmids seq and 1 chromosome seq) resulting in Canu generating 1 extra contig if not counting the 1 bubble contig. Most importantly a sequence of length 2,763,566 bp was identified nearly mirroring the chromosomal sequence the paper reported of 2,765,010 bp. Chromosome assembly is more important for DE analysis because most RNA-seq come from chromosomal genes such as houeskeeping genes, regulatory genes etc.

---
## Assembly Evaluation (QUAST and MUMmerplot)

**Purpose:* Evaluate the assembled genome. Even if Canu reported some metrics it is always good to have more evidence and other metrics reported.

#### QUAST

```bash
cat ~/genome_analysis/analyses/03_assembly_eval/quast/report.txt
```
```bash
Total contigs:        9
Chromosome length:    2,763,566 bp (reference: 2,765,010 bp)
Total assembly:       3,135,564 bp
Genome fraction:      99.987%
Misassemblies:        0
N50:                  2,763,566 bp
GC content:           37.79%
Mismatches:           3.88 per 100 kbp
Indels:               4.45 per 100 kbp
```

**Discussion:**
Reference (CP014529) was used when running QUAST hence total length is larger (3,135,564 bp vs 2,763,566 bp) since plasmids are included. To solve one could concatenate all ref seq (CP014529–CP014535) but will only focus on chromosome for this project. The chromsome matches the reference length with 99,987% and the "extra" ~370 kbp are the plasmid contigs. Zero misasseblies and GC content of 37.79% supports the idea of a high quality chromosomal assembly with no major contamination. 

#### MUMmerplot
<img width="600" height="600" alt="efaecium_vs_reference" src="https://github.com/user-attachments/assets/e290315f-8747-4f3b-87e5-2e00843c5953" />

**Discussion:**
The MUMmerplot shows the assembled chromosome (tig00000001) aligning to the reference chromosome (CP014529) in two diagonal segments (purple lines). Possible rearrangement at 1,400,000 bp or most likely because of different start positions when aligning. Bacterial chromosomes are circular so if the reference genome starts at another position and the assembled genome on another position then it makes sense that there are two diagonals. Overall the assembly from PacBio long reads are of high quality.

#### BUSCO
**Discussion:** Ran against the enterococcus_odb12 lineage dataset. BUSCO are genes expected to be present as single-copy genes in most strains in the enterococcus lineage. 98.3% complete BUSCOs with 98.1% single copies, core genes are present once. Very low duplicated (0.2%) or missing genes (0.9%) and low fragmentation (0.8%). Indication of excellent assembly from the PacBio long-reads.

**Overall assembly quality:** Different quality check softwares show support towards a high-quality assembled chromosome indicating a succesful assembly from the PacBio long-reads.

---

#### Quality Check FastQC (MultiQC) Raw Reads

**Purpose:** RNA-seq reads are trimmed to increase accuracy in downstream analysis. Adapter sequences are trimmed to remove adapter contamination which could affect mapping later on. Noisy, low-quality are also removed for the same reasons.

<img width="800" height="533" alt="fastqc_adapter_content_plot" src="https://github.com/user-attachments/assets/3e2085f0-9c9e-487e-8df1-91fed77c827e" /><br>
**Discussion:** All sequences show TruSeq3 adapter content steadily increasing to about 35-45% at 90 bp, showing adapter contamination which may affect downstream analysis. Goal is to remove this to improve mapping and increase reliability in DE analysis.

<img width="800" height="533" alt="fastqc_per_base_sequence_quality_plot" src="https://github.com/user-attachments/assets/9d7eed08-4ffc-4b4b-a3ff-b8bdd50cbf95" /> <br>
**Discussion:** Raw reads show a slight decline at the end of the read (3'-end) but reported a mean Phred score >Q30. 

#### Quality Check FastQC (MultiQC) Trimmed Reads
<img width="800" height="533" alt="fastqc_adapter_content_plot(1)" src="https://github.com/user-attachments/assets/7fe4bf47-67dd-471f-9e05-49b5bef5f304" /><br>
**Dicussion:** After trimming adapter content dropped to < 3% across the positions in all samples and trimming is succesful. Adapter trimming could have been done more aggressively but 2-3% of adapter signal should be negliable in downstream analyses. Trimming it more aggressive could remove real data which would then affect downstream analyses.

<img width="800" height="533" alt="fastqc_per_base_sequence_quality_plot(1)" src="https://github.com/user-attachments/assets/0492374e-6a6d-4ce3-ba06-7e624418f3b7" /><br>
**Discussion:** Trimming the adapter improved the slight decline at the end of the read while containing the high mean Phred score of >Q30. Overall trimming has been succesfull. 

<br>

| Sample | Raw Reads (PE) | Trimmed Reads (PE) | Retention (%) |
|---|---:|---:|---:|
| ERR1797969 | 25.9M | 13.2M | 51.0 |
| ERR1797970 | 26.6M | 14.8M | 55.6 |
| ERR1797971 | 27.6M | 14.2M | 51.4 |
| ERR1797972 | 27.1M | 13.9M | 51.3 |
| ERR1797973 | 24.0M | 13.8M | 57.5 |
| ERR1797974 | 23.2M | 12.5M | 53.9 |

<br>

**Discussion:** Raw reads contained 23.2 - 27.6M reads per sample. After trimming 12.5 - 14.8M reads were retained which corresponds to 51 - 58% read retention across the samples. Indicates that noisy, low-quality reads has been removed increasing the accuracy for downstream analysis.

--- 

#### Synteny E745 vs Aus0004 (Using ACT)
**Purpose:** Helps confirm syntenic regions between genomes. Identifies structural rearrangements, conserved blocks, what the differences are between the two strains E745 and Aus0004. 

<img width="1000" height="700" alt="260419_42000_synteny" src="https://github.com/user-attachments/assets/244a24f5-099f-4a2b-81e6-b25c668fe45c" /> <br>

Genome on top is strain E745 and bottom is strain Aus0004.

<img width="600" height="150" alt="260419_purine_biosynthesis" src="https://github.com/user-attachments/assets/47404c57-6bd1-4cac-b330-a245fec9ecba" /> <br>

**Discussion:** Strain Aus0004 was chosen based on that it was also a hospital strain and would be interesting to see the differences between the strains. Observed strong overall conservation with syntenic regions showing in red blocks and inversions in blue blocks across the chromosome. Red blocks may indicate a shared core genome between the two strain. Observation of large inversions can also be seen, blue blocks, which may indicate accessory genome diversity.

Paper reported genes associated with purine biosynthesis that was found to be essential for serum survival which could also be found in Aus0004 strain. Might be an indication of an essential adaptive pathway contributing to survival in serum in hospital associated *E. faecium* strains.

---

#### RNA-Mapping (Using IGV)

**Purpose:** Find which genes are upregulated/downregulated in the two different conditions by mapping RNA-seq reads to the assembled genome. 

<img width="705" height="449" alt="manY_2" src="https://github.com/user-attachments/assets/f7f44b69-cf1c-4a12-a3cf-91d738248421" />
<img width="705" height="449" alt="purD" src="https://github.com/user-attachments/assets/1c1f6301-32d6-4e22-b595-19d942b7ff89" />

| Sample ID | % Mapped | % Properly Paired |
|---|---:|---:|
| ERR1797969 | 98.23% | 96.03% |
| ERR1797970 | 98.33% | 96.19% |
| ERR1797971 | 98.27% | 96.35% |
| ERR1797972 | 98.56% | 96.71% |
| ERR1797973 | 98.63% | 96.79% |
| ERR1797974 | 98.61% | 96.79% |


**Discussion:** Visualization mainly used for a sanity check to see if reads maps to genome. Genes reported as essential in the paper was identified and observed a misannotation of essential gene manY_2, which was annotated as sorA_1. BLAST was used to identify manY_2 by looking up manY_2 sequence and BLASTed against the assembled genome and found to be a 100% match to misannotated sorA_1. All samples achieved a mapping rate of above 98% and properly paired rates of above 96% confirming that the assembled genome and the trimmed RNA-seq reads are of sufficient quality for DE analysis.

---

#### HTseq (Counting)

**Purpose:** Counts number of reads associated with a gene which then represents the genes expression level. 

| Sample  | Condition | Total Reads | Assigned to genes | % assigned | No Feature | Ambiguous    |
|-------------|------------|-------|--------|--------|----------|----------------|
| ERR1797969 | Serum   | 13,206,103 | 7,926,770     | 60.0%     | 4,251,463       |553,205      |
| ERR1797970 | Serum     | 14,843,614   | 9,069,770     | 61.1%     | 4,583,309       | 658,717      |
| ERR1797971 | Serum      | 14,186,338    | 8,469,312     | 59.7%     | 4,618,036       | 587,330        |
| ERR1797972 | BHI      | 13,896,690     | 11,493,653     | 82.7%     | 1,005,474       | 1,036,101        |
| ERR1797973 | BHI      | 13,831,750   | 11,369,030     | 82.1%     | 985,856      | 1,136,372     |
| ERR1797974 | BHI      | 12,544,127    | 10,305,730     | 82.1%    | 950,249       | 972,797        |

**Discussion:** Looking at the serum vs BHI samples you observe there is a lower gene assignment rate in the serum samples (60% vs 80%). Serum samples also show a higher no-feature rate compared to BHI (4.5m vs 1m). The higher no-feature rate in serum might be because of transcriptional activity in non-coding regions under stress conditions, such as regulatory small RNAs (sRNAs) that regulate gene expression. The counts for annotated genes is high and consistent across the replicates and should be suitable for DE analysis.

---

### DESeq2 (DE)

**Purpose:** Identify and visualize differently expressed genes between serum and BHI conditions.

<img width="600" height="500" alt="PCA_plot" src="https://github.com/user-attachments/assets/f585fdc6-af95-4831-904c-ff174e21a886" />

**Discussion:** PCA plot shows complete cluster separation between the two conditions, which explains 100% of the variance (PC1). PC2 explaining 0% of the variance and PC1 explaining 100% would draw the conclusion that the replicates are of high quality (very similar results). 

```
Total significant DE genes: 1221
Upregulated in serum:       626 
Downregulated in serum:     595 
Paper reports:              860 significant DE genes
```

**Discussion:** Observed a total of 1221 significant DE genes using the same significance criteria as the paper did (padj < 0.001 and fold-change > 2). 626 genes were upregulated in serum and 595 downregulated in serum. Total significant DE genes compared to the paper may be explained by different sequencing data used (Only used Pacbio long-reads in this project), different assemblers and preprocessing of the data compared to the paper. More importantly than quantification of significant DE genes is the qualitative aspect of finding essential genes for serum survival such as the purine biosynthesis cluster among the upregulated genes in serum.

<img width="800" height="600" alt="MA_plot" src="https://github.com/user-attachments/assets/0cd583ad-5937-4637-928b-92065af7029f" /> <br>

**Discussion:** X-axis in the MA-plot shows mean of normalized counts and y-axis shows log fold change. MA-plot shows clear differential gene expression between serum and BHI conditions. Blue dots above the line shows significantly upregulated genes in serum condition and below the line shows significatly downregulated genes in serum condition. Grey dots are genes that are not significant. MA-plot suggest that serum conditions influences gene expressions in _E. faecium E745_.


<img width="500" height="500" alt="heatmap_top50" src="https://github.com/user-attachments/assets/79e68da8-a32d-475c-bc5b-4b138eee7968" /> <br>

**Discussion:** Heatmap of top 50 most differential expressed genes. First 3 samples (left) are from serum condition and last 3 samples (right) are from BHI condition. Heatmap shows complete separation between the two conditions. Some of the purine genes can be observed in serum samples that are upregulated. 

<img width="600" height="500" alt="Rplot" src="https://github.com/user-attachments/assets/f971ca3a-cc88-4f32-ab65-04d8879d4376" />

**Discussion:** Volcano plot shows some of the essential genes reported in the paper such as the purine biosynthesis cluster, pyrK_2 gene and the manY_2 (sorA_1) gene. It is in line with the results that manY_2 transcription is not showing a significant difference in the two conditions after reviewing the papers result of RNA seq DE gene list. This shows that a gene can be essential for growth in a specific condition without being upregulated. In this case _E. faecium_ requires the manY_2 gene for survival in serum even if the expression levels are relativly same in the two conditions. At the same time it also shows how complementary analysis such as TN-seq are necessary to explain biological important mechanisms.

**Overall conclusion:** Results are broadly consistent with paper's findings. Quantitative difference between total significant DE genes from the project and paper's findings due to different assemblers and preprocessing of the data. The purine biosynthesis is one of the main causes for the _E. faecium E745_ survival in blood and as such a possible target for novel antibiotics. 


