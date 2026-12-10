## Manuscript figures

### Figure 1

Cladogram based on a simple species tree generated with the NCBI ETE v3.1.3 toolkit based on published Hexacorallian genomes (see manuscript for corresponding references).

- **Processed data:** [`Cmic_ETE/`](./Cmic_ETE/)
- **Principal files:** `taxonomy_IDs.txt`, and `Cmic_ETE_ncbi.newick`
- **Visualization:** ETE v3.1.3 toolkit

### Figure 2

Genome size estimation plot based on k-mer distribution (k = 21)

- **Processed data:** [`Cmic_Kmer/`](./Cmic_kmer/)
- **Principal files:** `Cmic_Illu_FastK_histogram.tabula`, and `Cmic_kmerpairs_L100.smu` 
- **Visualization:**  GenomeScope 2.0 and sumdgeplot v0.4.0

### Figures 3
BlobToolKit assembly-quality visualization summarizing scaffold-length distribution, nucleotide composition, and BUSCO completeness.

 **Processed data:** [`Cmic_BTK/`](./Cmic_BTK/)
- **Principal files:** `length.json`, `gc.json`, `ncount.json`, `identifiers.json`, `meta.json`, `metazoa_odb10_busco.json`, and `eukaryota_odb10_busco.json`.
- **Software:** BlobToolKit.
  
The BlobToolKit dataset used for Figures 3A and 3b can be opened remotely as follows:

```bash
conda create -n btk python=3.9
conda activate btk
pip install blobtoolkit

blobtools view --remote./Cmic_BTK/
```

### Figure 4

*Cyphastrea microphthalma* mitochondrial genome assembly and annotation based on the mitochondrial genome available through GenBank as a single contig ```CM182515.1``` of the *Cyphastrea microphthalma* assembly [CM182515.1](https://www.ncbi.nlm.nih.gov/nuccore/CM182515.1/).

- **Processed data:** [../Genomic_Data/annotation/Cmic_mito.gff3](../Genomic_Data/annotation/Cmic_mito.gff3)
- **Principal files:** `Cmic_mito.gff3` 
- **Visualization:**  [Proksee](https://proksee.ca/) web service. 

### Figure 5 

Summary of the abundance and classification of repetitive elements identified in the *Cyphastrea microphthalma* genome assembly.

- **Repeat annotations:** [../Genomic_Data/annotation/Cmic_V1_RE.gff.gz](../Genomic%20Data/annotation/Cmic_V1_RE.gff.gz)
- **Analysis workflow:** [../06.repeats.sh](../06.repeats.sh)
- **Software:** RepeatModeler, EDTA, and RepeatMasker.
- **Processed data:** [`Cmic_RE/`](./Cmic_RE/)
- **Principal files:** `Cmic_RE.tsv`
- **Visualization:**  Plotly Express library in Python (Plotly Technologies Inc.).
