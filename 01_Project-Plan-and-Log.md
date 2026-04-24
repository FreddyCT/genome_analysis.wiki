###  Genome Analysis Wiki
***

# Project Plan - Paper 1 Zhang et al. BMC Genomics (2017) 18:893<br>
DOI: 10.1186/s12864-017-4299-9<br>
Aim: The aim of this project is to reproduce the core analyses of Zhang et al. 2017 where the study investigates how *Enterococcus faecium* E745 survives and grows in human blood during bloodstream infections. However, the main aim is to identify differentially expressed genes between two conditions, serum vs BHI medium. To get here to that point we first have to assemble the genome from the raw reads and annotate the assembled genome. Mapping RNA-seq reads from both serum and BHI medium to the annotated genome will also be performed. Afterwards counting how many RNA-seq reads map to each annotated gene will be done and a differential expression analysis can then be made. If time allows I will perform additional analyses for learning reasons which might focus on interpretation on which pathway a gene of interest belongs to using eggNOGmapper and which genes does _E. faecium E745_ actually need to survive in serum (TN-seq). Other analyses might be included as time goes during the project.
<br>
<br>
Data that will be handled are .fastq, .fasta, .bam, tables, plots/figures. Larger files such as .fastq and .bam files will most likely be softlinked as they take up a lot of storage space. According to manual 32GB is available which should be plenty but as a precaution softlinks are preferred.  
<br>
<br>
This will be the rough structure of the directory repository for the project. Might change as project goes but updated repository will be in the README.md
```
├── README.md
├── analyses/ <-- Contains outputs from the different analyses
├── code/  <-- Contains scripts/slurms 
└── data/
    ├── metadata/ 
    │	└──sample_information.csv
    ├── raw_data/
    │   ├── DNA/  <-- Softlinked PacBio raw reads
    │   └── RNA/  <-- Softlinked Illumina RNA-seq reads (Serum and BHI)
    ├── reference/
    │   └──CP014529_chromosome.fasta
    └── trimmed_data/ <-- Softlinked trimmed Illumina RNA-seq reads
```

***


**Before analyses<br>**
Setup directory structure $${\color{lightgreen}DONE}$$ <br> 
Find meta-data $${\color{lightgreen}DONE}$$ <br>
Set-up symbolic links $${\color{lightgreen}DONE}$$ <br>

**Basic Analyses**
> Deadline 15/4 - Genome assembly with Pacbio Reads + RNA-Seq reads preprocessing (QC-before > trimming > QC-after)
* **Genome Assembly (DNA, long-reads, PacBio)<br>**
Software: Canu (Check student manual for settings(4 cores etc.) $${\color{lightgreen}DONE}$$ <br>
Input: .fastq.gz<br>
Output: .fasta<br>
Time: ~2.5h (4 cores)<br>
Purpose: Assemble genome<br>

* **Quality Control before and after trimming (RNA-seq, short-reads, Illumina)(Serum + BHI)<br>**
Software: FastQC $${\color{lightgreen}DONE}$$ <br>
Input: Raw .fastq.gz files<br>
Time: ~10m <br>
Output: HTML QC Report<br>

* **Trimming<br>**
Software: Trimmomatic $${\color{lightgreen}DONE}$$ <br>
Input: Raw .fastq.gz<br>
Output: Trimmed .fastq.gz<br>
Time: ~50m per file (1 core)<br>
Purpose: Remove adapters/Trim and crop data<br>

> Deadline 28/4 Assembly Evaluation and annotation<br>
* **Assembly Evaluation<br>**
Software: QUAST and MUMmerplot and BUSCO $${\color{lightgreen}DONE}$$ <br>
Input: Assembled .fasta and/or reference genome .fasta<br>
Output: Statistics report (quast/busco) and dot-plot (mummerplot)<br>
Time: QUAST ~15m (1 core), MUMmerplot ~5min(1 core), BUSCO ~5min<br>
Purpose: Assess how good the assembly is<br>

* **Annotation <br>**
Software: Prokka $${\color{lightgreen}DONE}$$<br>
Input: Assembled .fasta<br>
Output: annotated .fast and .gff (Can be viewed in IGV or Artemis)<br>
Time: ~5 min (1 core) <br>
Purpose: Annotation of genome<br>

> Deadline 11/5 Synteny comparision with closely related genome + RNA-mapping/RNA-seq alignment<br>
* **Synteny<br>**
Software: BLAST, Artemis Comparision Tool to visualize (ACT) $${\color{lightgreen}DONE}$$ <br>
Input: Assembled and closely related genome .fasta<br>
Output: BLAST comparision file and synteny visualisation in ACT<br>
Time: - fast <br>
Purpose: Identify genomic rearrangements, indels<br>

* **RNA-mapping<br>**
Software: BWA + SAMtools $${\color{lightgreen}DONE}$$ <br>
Input: Assembled .fasta from PROKKA + trimmed RNA-seq .fastq.gz (Serum + BHI)<br>
Output: Sorted .bam files<br>
Time: Paired-end reads ~ 30min (1 core), Single reads ~15min (1 core)<br>
Purpose: Map RNA-seq reads to assembled genome and find out where each read comes from. BWA output piped into SAMtools and produces .bam to avoid huge large SAM files<br>

Note to self: Can use IGV to check if reads pile up on genes as expected as a sanity check(BAM files + .gff annotation)<br>

> Deadline 19/5 Read Counting + Differential Expression<br>
* **Read Counting (**Overnight run if paired-end reads(obs check meta-data**)<br>**
Software: HTSeq<br>
Input: Sorted .bam files + Prokka .gff annotation<br>
Output: .txt count table<br>
Time: Paired-end ~2-7 h(1 core), single read ~10min (1 core)<br>
Purpose: How many reads map to different genomic features (i. e. genes)<br>

* **Differential Expression (DE)<br>**
Software: DESeq2 (R)<br>
Input: .txt count table + sample meta data<br>
Output: plots, DE gene table .csv<br>
Time: - 
Purpose: Check which genes are significantly more expressed in serum vs BHI<br>


> 26/5 Project Presentation <br>

> Extra analyses that are interesting<br>
If time is available:<br>
eggNOGmapper: Helps interpret which pathway a gene of interest belongs to<br>
TN-seq: Answers which genes does _E. faecium E745_ actually need to survive in serum. A upregulated gene that is knocked out could still mean that the bacteria survives. Paper identified pyrK_2, pyrF, purD, purH and manY_2<br>


***

## Log

### 2026-04-08
- Edited README.md with help of AI (Diagram and directory structure)

### 2026-04-10
- Set up directory structure, copied over metadata, made symbolic links for DNA (PacBio) and RNA, added .gitignore. 
```
ln -s /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*.fastq.gz ~/genome_analysis/data/raw_data/DNA
ln -s /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw/*.fastq.gz .
ln -s /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw/*.fastq.gz .
```

### 2026-04-11

- Directory structure editing, wrote canu script[(03_assembly.sh)](https://github.com/FreddyCT/genome_analysis/blob/main/code/03_assembly.sh) and submitted, job 4865014

- Assembly done, submitted QUAST and MUMmerplot for assembly evaluation. Interpret the outputs

### 2026-04-13

- 00_qc_raw.sh, 01_trimming.sh, 02_qc_trimmed.sh done. Submitted 00_qc_raw.sh (Job 4875022). Submitted 01_trimming.sh (Job 4875102). Report results for qc on raw reads.

### 2026-04-14
- Trimming script failed. Updated code and submitted job (4877498) again. 
- Updated 06_annotation.sh and submitted job (4877706)
* Seems like it failed for last sample ERR1797974 (couldn't write so I stopped the job). Might move data to no-backup and rerun only that sample. Also sample ERR1797969 is suspiciously small
* Sample ERR1797969 is now correct. Todo, create folder in nobackup and move trimmed seq to nobackup(except ERR..69 and ERR..74). Redo fastq on ERR1797969 > Trim ERR1797969 and ERR1797974 > move ERR..69 and ERR..74 seq to no backup > create symbolic links > fastq on trimmed sequences 
* or just redo everything. But split up serum + BHI runs
* New softlinks created for the serum samples
* sbatch ~/genome_analysis/code/00_qc_raw.sh. Submitted batch job 4879435.
* Redoing trimming and saving them in nobackup/chiki/trimmed_data (softlinked) also running serum (job 4888265) and BHI samples (job 4888284) separately (01_trimmming_BHI.sh and 01_trimming_serum.sh)
```
ln -s /proj/uppmax2026-1-61/nobackup/chiki/trimmed_data/ \
    ~/genome_analysis/data/trimmed_data
```
* Submitted 02_qc_trimmed.sh (job 4888999) for qc after trimming

### 2026-04-15
* Decided to also do BUSCO do evaluate genome completeness, 07_busco.sh (job 4911633). 

### 2026-04-17
* Ran 08_synteny.sh (job 4938010). Downloaded Artemis Comparison Tool (ACT) for synteny comparison and copied over files to own computer to run locally.
* Chosen closely related genom. Use case for example distinguising core vs accesory genome structures and identify rearrangements such as inversions and translocations. Aus0004 is also a VRE and was isolated from the bloodstream, [hospital-related](https://www.kegg.jp/kegg-bin/show_organism?org=T01772).
``` 
https://www.ncbi.nlm.nih.gov/nuccore/CP003351.2 
```
```
scp chiki@pelle.uppmax.uu.se:~/genome_analysis/analyses/02_assembly/canu/efaecium_e745.contigs.fasta .
scp chiki@pelle.uppmax.uu.se:~/genome_analysis/data/reference/Aus0004.fasta .
scp chiki@pelle.uppmax.uu.se:~/genome_analysis/analyses/05_synteny/e745_vs_Aus0004.blast .
```
* Submitted 09_rna_mapping.sh (job 4938814) for rna mapping, output will be in nobackup.
* Created symbolic links for .bam and .bam.bai files, found in ~/genome_analysis/data/bam_files/
* Note: Visualize reads mapped to the genome with Integrated Genome Viewer (IGV).
```
ln -s /proj/uppmax2026-1-61/nobackup/chiki/rna_mapping/*.bam /home/chiki/genome_analysis/data/bam_files/
ln -s /proj/uppmax2026-1-61/nobackup/chiki/rna_mapping/*.bam.bai /home/chiki/genome_analysis/data/bam_files/
```
* Cleaned nucleotide sequence in file efaecium_e745.gff to prepare for HTSeq.
```
grep -n "##FASTA" ~/genome_analysis/analyses/04_annotation/efaecium_e745.gff
Output: 3200:##FASTA
head -n 3199 ~/genome_analysis/analyses/04_annotation/efaecium_e745.gff \
    > ~/genome_analysis/analyses/04_annotation/efaecium_e745_clean.gff
```

### 2026-04-20

* Ran 3 different runs on one sample (ERR1797969) to determine which parameter for --stranded reverse / no / yes to use in HTSeq script
```
grep "__no_feature" ~/genome_analysis/analyses/07_counting/ERR1797969_counts_stranded.txt -> __no_feature 12625098
grep "__no_feature" ~/genome_analysis/analyses/07_counting/ERR1797969_counts_unstranded.txt -> __no_feature 4158378
grep "__no_feature" ~/genome_analysis/analyses/07_counting/ERR1797969_counts_stranded.txt -> __no_feature 4251463
```
* Will run --stranded no since it gives about same amount of no features.
* 4158378/26412206 = ~16% are not assigned to any CDS for sample ERR1797969
* Updated results page and messed around with ACT

### 2026-04-24

* Reran htseq with --stranded yes after some research. --stranded yes is more biologically correct (the reads match the gene strand). --stranded no can inflate counts on some reads. Don't think it will affect results too much but it is more correct I think.