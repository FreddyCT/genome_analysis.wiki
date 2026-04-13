## Assembly (Canu)

#### Count contigs
```bash
grep -c ">" ~/genome_analysis/analyses/02_assembly/canu/efaecium_e745.contigs.fasta
```

**Output:**
```
9
```

**Summary:**  
Result from assembly (Canu) gave **9 contigs**, while the paper reported **7 contigs**.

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

**Summary:** 
tig00000001 is clearly the chromosome, paper reports 2,765,010 bp. tig00000006 flagged bubble by Canu, possible artefact.

---
## Assembly Evaluation (QUAST and MUMmerplot)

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

**Summary:**
Only used reference (CP014529) when running QUAST hence total length is larger (3,135,564 bp vs 2,763,566 bp). To solve could concatenate all ref seq (CP014529–CP014535) but see no reason to why since the chromsome matches the reference length with 99,987%. "Extra" ~370 kbp are the plasmid contigs. Total contigs (9 vs 7 (paper)): tig00000006 is probably an artefact(duplicated region that canu cannot solve) and then we have one extra contig that might be a plasmid that assembled into 2 contigs instead of 1 contig. 

#### MUMmerplot
<img width="600" height="600" alt="efaecium_vs_reference" src="https://github.com/user-attachments/assets/e290315f-8747-4f3b-87e5-2e00843c5953" />

**Summary:**
The MUMmerplot shows the assembled chromosome (tig00000001) aligning to the reference chromosome (CP014529) in two diagonal segments (purple lines). Possible rearrangement at 1,400,000 bp. Overall high quality assembly.

---

## Quality Check FastQC(MultiQC) Raw Reads

<img width="700" height="400" alt="fastqc_per_sequence_quality_scores_plot" src="https://github.com/user-attachments/assets/1519add0-7e27-49fd-bda7-f4aea8790086" />
<br>
Reads look good, high Phred score(?) Add more after trimming and qc_trim
