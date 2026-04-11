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
