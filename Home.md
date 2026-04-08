###  Genome Analysis Wiki
***

# Project Plan - Paper 1 Zhang et al. BMC Genomics (2017) 18:893<br>
DOI: 10.1186/s12864-017-4299-9<br>
Aim: Reproduce core analyses in the paper<br>
Diagram made with help of AI <br>
<img width="830" height="1198" alt="bild" src="https://github.com/user-attachments/assets/f825b147-136b-465b-a736-6e90e78b4ae6" />

**Before analyses<br>**
Setup directory structure<br>
Find meta-data<br>

**Basic Analyses**
> Deadline 15/4 - Genome assembly with Pacbio Reads + RNA-Seq reads preprocessing (QC-before > trimming > QC-after)
* **Genome Assembly (DNA, long-reads, PacBio)<br>**
Software: Canu (Check student manual for settings(4 cores etc.)<br>
Input: .fastq.gz<br>
Output: .fasta<br>
Purpose: Assemble genome

* **Quality Control before and after trimming (RNA-seq, short-reads, Illumina)(Serum + BHI)<br>**
Software: FastQC<br>
Input: Raw .fastq.gz files<br>
Output: HTML QC Report<br>

* **Trimming<br>**
Software: Trimmomatic<br>
Input: Raw .fastq.gz<br>
Output: Trimmed .fastq.gz<br>
Purpose: Remove adapters/Trim and crop data<br>

> Deadline 28/4 Assembly Evaluation and annotation<br>
* **Assembly Evaluation<br>**
Software: QUAST or/and MUMmerplot<br>
Input: Assembled .fasta and reference genome .fasta<br>
Output: Statistics report (quast) and dot-plot (mummerplot)<br>
Purpose: Assess how good the assembly is<br>

* **Annotation<br>**
Software: Prokka<br>
Input: Assembled .fasta<br>
Output: annotated .fast and .gff (Can be viewed in IGV or Artemis)<br>

> Deadline 11/5 Synteny comparision with closely related genome + RNA-mapping/RNA-seq alignment<br>
* **Synteny<br>**
Software: BLAST, Artemis Comparision Tool (ACT) (Find related genome > BLAST to compare assembled genome + related genome > ACT)<br>
Input: Assembled and closely related genome .fasta<br>
Output: BLAST comparision file and synteny visualisation in ACT<br>
Purpose: Identify genomic rearrangements, indels<br>

* **RNA-mapping<br>**
Software: BWA + SAMtools<br>
Input: Assembled .fasta + trimmed RNA-seq .fastq.gz (Serum + BHI)<br>
Output: Sorted .bam files<br>
Purpose: Map RNA-seq reads to assembled genome and find out where each read comes from. BWA output piped into SAMtools and produces .bam to avoid huge large SAM files<br>

Note to self: Can use IGV to check if reads pile up on genes as expected as a sanity check(BAM files + .gff annotation)<br>

> Deadline 19/5 Read Counting + Differential Expression<br>
* **Read Counting (**Overnight run if paired-end reads(obs check meta-data**)<br>**
Software: HTSeq<br>
Input: Sorted .bam files + Prokka .gff annotation<br>
Output: .txt count table<br>
Purpose: How many reads map to different genomic features (i. e. genes)<br>

* **Differential Expression (DE)<br>**
Software: DESeq2 (R)<br>
Input: .txt count table + sample meta data<br>
Output: plots, DE gene table .csv<br>
Purpose: Check which genes are significantly more expressed in serum vs BHI<br>


> 26/5 Project Presentation <br>

> Extra analyses that are interesting<br>
If time is available:<br>
eggNOGmapper: Helps interpret which pathway a gene of interest belongs to<br>
TN-seq: Answers which genes does _E. faecium E745_ actually need to survive in serum. A upregulated gene that is knocked out could still mean that the bacteria survives. Paper identified pyrK_2, pyrF, purD, purH and manY_2<br>


***

### Results

### Discussion

***

### Log