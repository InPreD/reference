# Files

- README.md
- centromeres_hg19.tsv
- centromeres_hg38.tsv
- md5sum.txt

# Origin

[UCSC Genome Browser](https://genome.ucsc.edu/) database, downloaded on 2026-12-15:

- hg19: [`gap.txt.gz`](https://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/gap.txt.gz)
- hg38: [`centromeres.txt.gz`](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/centromeres.txt.gz)

# Method

Each table holds one centromere region per chromosome (chr1–22, X, Y), with columns `chrom`, `centromere_start` and `centromere_end` in UCSC coordinates (0-based start, end exclusive), sorted by chromosome.

- hg19: rows of the `gap` table with type `centromere` (one per chromosome).
- hg38: the `centromeres` table has several records per chromosome; they are merged into one region per chromosome, from the lowest start to the highest end.

The following commands, run in this folder, reproduce the tables.

```bash
# hg19
curl -sSfO https://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/gap.txt.gz
{ printf 'chrom\tcentromere_start\tcentromere_end\n'
  zcat gap.txt.gz | awk -F'\t' 'BEGIN{OFS="\t"} $8=="centromere"{print $2,$3,$4}' | sort -k1,1V
} > centromeres_hg19.tsv

# hg38
curl -sSfO https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/centromeres.txt.gz
{ printf 'chrom\tcentromere_start\tcentromere_end\n'
  zcat centromeres.txt.gz | awk -F'\t' 'BEGIN{OFS="\t"}
    {if(!($2 in s)||$3<s[$2])s[$2]=$3; if(!($2 in e)||$4>e[$2])e[$2]=$4}
    END{for(c in s)print c,s[c],e[c]}' | sort -k1,1V
} > centromeres_hg38.tsv

rm gap.txt.gz centromeres.txt.gz
```

# Responsible

Omer Ali (@Omer0191), Bioinformatician, InPreD OUS
