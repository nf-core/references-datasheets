# hg38_spikeins

UCSC hg38 with the lambda and pUC19 methylation spike-in controls, concatenated by nf-core/references.

- hg38: <https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz>
- lambda (`NC_001416.1`): NCBI assembly GCF_000840245.1
- pUC19 (`M77789.2`): fetched from GenBank:

```bash
curl -sf "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=M77789.2&rettype=fasta&retmode=text" | grep -v '^$' > pUC19_M77789.2.fa
gzip -n pUC19_M77789.2.fa
```
