**Objective**

Read "Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2024-03-24; Date Completed: 2024-03-24

### Progress

**Introduction**

* Four tools for pathway enrichment analysis: g:Profiler, GSEA, Cytoscape, and EnrichmentMap
* First, define a gene list of interest from omics data.
    * This can be either ranked or unranked.
    * Ranking can be done by calculating -log10 p-value multiplied by sign of log fold change.
* g:Profiler can be used for either a ranked or unranked gene list.
* A ranked gene list can also be used in GSEA to perform pathway enrichment analysis.
    * GSEA uses MSigDB as a database for gene signatures and gene sets.
* Use EnrichmentMap to visualize results. An enrichment map represents overlaps among enriched pathways. Each pathway is a vertex. Edges are drawn between two vertices if two pathways share many genes.
    * Color nodes based on their enrichment score (ES).
    * Set the thickness of edges based on the number of shared genes.
* There are some weaknesses with this procedure.
    * Multifunctional genes that are highly ranked may return many enriched pathways that are irrelevant.
    * Pathway databases are biased toward well-known pathways. Genes with no pathway annotations need to be studied separately.

**Equipment**

* You will need a computer with internet access ant at least 8 GB of RAM (for Cytoscape).
* GSEA and Cytoscape run on Java.
* g:Profiler requires a list of genes (one gene per line) as input.
* GSEA requires an RNK file. The first column of an RNK file contains gene IDs while the second column contains gene scores.
    * GSEA takes much longer to run than g:Profiler (around 20 min).

**Timing**

* Navigation and interpretation of the enrichment map may take a while (around 4 hr).
* Finding biological themes may also take a while (around 2.5 hr).

### Conclusion and Outlook

* It seems like there are a lot of steps to take when manipulating the enrichment map. Is it possible to do this entirely in R, or will we have to use EnrichmentMap?
