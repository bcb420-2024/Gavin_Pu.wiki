**Objective**

Read "RNA sequencing: the teenage years". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started:2024-02-04; Date Completed: 2024-02-04

### Progress

**Introduction**

* RNA-seq workflow: RNA extraction, mRNA enrichment/rRNA depletion, cDNA synthesis, sequencing using high-throughput platform, aligning/assembling to transcript, quantifying overlaps, normalization, statistical analysis
* Illumina short-read sequencing has been the most influential on this standard workflow.

**Advances in RNA-seq technologies**

* De facto standard: short-read cDNA sequencing
    * Issues with this include unscalability to entire transcriptome and handling of ambiguous reads.
* Long-read cDNA sequencing has an advantage in that it does not require the assembly of short reads and thus removes some ambiguity.
* Long-read direct RNA sequencing does not rely on converting mRNA to cDNA.
    * mRNA can be sequenced directly with some new technologies like ONT.
* Problems with long-read sequencing include lower throughput and higher error rates. RNA molecules are also not always present in the cell as full-length transcripts.

**Improved RNA-seq library preparation**

* Separation of poly(A) tails and rRNA from rest of transcript.
* RNA 5' and 3' ends can both be enriched to determine other features including prompters, transcription start sites, and poly(A) sites.
* PCR duplicates can be removed from downstream analyses using UMIs.

**Designing better RNA-seq experiments**

* Replication is needed to account for the effect of random variation in biological systems. Otherwise, we are less confident in our analyses.
* Papers have suggested that four or six replicates should be used, unless the sample is highly diverse.
* Read depths are typically around 10–30 million reads per sample.
* Longer reads provide more coverage, but length no longer matters once read positions can be mapped unambiguously.

**RNA-seq data analysis**

* First, map sequencing reads to a known genome or transcriptome.
* Quantification of transcript abundance might have the most impact on results.
* Gene or transcript counts are then filtered and normalized for read depth.
    * Assumptions: expression levels of genes are the same across replicate groups, different samples do not have a significant difference in overall levels of mRNA.
* Finally, differential expression modelling determines which genes may have changed their level of expression across samples.

**Beyond bulk RNA analysis**

* scRNA-seq (single-cell RNA-seq) obtains transcripts from individual cells, which can then be amplified using PCR or converted to cDNA.
* Methods are being developed to determine how spatial encoding (the cellular context) relates to expression.

**Beyond analysis of gene expression**

* RNA–RNA interactions (RRIs) can be found via RNA-seq and reveal insights into post-transcriptional regulation (like miRNA targeting of 3' UTRs).
* Intramolecular RNA interactions form RNA structure, a key component of RNA function.
* RNA–protein interactions can be analyzed using methods that may or may not involve crosslinking.

## Conclusion and Outlook

* Extremely big review article with lots of detailed information on individual methods.
* I think that for this class, we'll probably just be doing analysis on standard RNA-seq.
