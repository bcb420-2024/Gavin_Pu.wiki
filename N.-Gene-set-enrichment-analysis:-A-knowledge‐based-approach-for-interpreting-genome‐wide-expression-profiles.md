**Objective**

Read "Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles". Take notes on it.

Time Estimated: 0.25 h; Taken: 0.25 h; Date Started: 2024-03-18; Date Completed: 2024-03-18

### Progress

**Methods**

* Gene set S and ranked gene list L
* GSEA checks if members of S are randomly distributed throughout L or found primarily at the extremes.
* First, an enrichment score (ES) is calculated that reflects the degree of overrepresentation at the extremes of L.
* Next, calculate a p-value based on the ES.
* Finally, adjust p-values based on the number of hypotheses tested. Usually, GSEA is run on a database of gene sets.
    * Originally, GSEA used family-wise error rate (FWER) for correction but has switched to FDR.
* Authors created MSigDB as a catalog of gene sets.

**Results**

* Authors used six well-examined examples to find significantly associated gene sets.

**Discussion**

* GSEA has advantages compared to single-gene methods since it focuses on sets of genes rather than high scoring genes.
* Compared to other methods, GSEA does not have any aribtrary cutoffs and assesses significance by permuting class labels.
* GSEA can be applied to gene sets based on any biological process.

### Conclusion and Outlook

* Similar to ORA but does not use a threshold.
* GSEA seems like it would take longer to run since the method is very complex. Imagine doing it for every single gene set in a database.
