# hg38_spikeins

UCSC hg38 with the lambda and pUC19 methylation spike-in controls, for aligners that need the control contigs in the reference they index (e.g. bwa-mem3 `--meth` with nf-core/methylseq `--control_contigs`).

## Sources

| Part   | Contig(s)       | Source                                                                                                                                    |
| ------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| hg38   | `chr*`          | `https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz`                                                                      |
| lambda | `NC_001416.1`   | NCBI assembly GCF_000840245.1: `https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/840/245/GCF_000840245.1_ViralProj14204/GCF_000840245.1_ViralProj14204_genomic.fna.gz` (same sequence as GenBank J02459.1, 48,502 bp) |
| pUC19  | `M77789.2`      | `s3://nf-core-references/genomes/Cloning_vector_pUC19/NCBI/M77789.2/Sequence/WholeGenomeFasta/pUC19_M77789.2.fa.gz` (2,686 bp)          |

pUC19 has no NCBI assembly, so it has no NCBI download file. It was fetched from GenBank and gzipped without name or timestamp, so rerunning these commands gives the same file (md5 `8bc78b168ef095db5f5025b7fc16e6bc`):

```bash
curl -sf "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=M77789.2&rettype=fasta&retmode=text" \
    | grep -v '^$' > pUC19_M77789.2.fa
gzip -n pUC19_M77789.2.fa
```

## Concatenation

nf-core/references concatenates the `fasta` list of the datasheet into one `hg38_spikeins.fasta`, in file name order: lambda, hg38, pUC19.
The contigs keep their source names, so the controls are `NC_001416.1` (lambda) and `M77789.2` (pUC19).

`hg38_chr21_spikeins.yml` is the test version: UCSC `chromosomes/chr21.fa.gz` with the same control files.
