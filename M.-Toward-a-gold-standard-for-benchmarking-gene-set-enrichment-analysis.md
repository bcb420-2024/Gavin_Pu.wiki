**Objective**

Read "Toward a gold standard for benchmarking gene set enrichment analysis". Take notes on it.

Time Estimated: 0.25 h; Taken: 0.25 h; Date Started: 2023-03-07; Date Completed: 2023-03-07

### Progress

**Introduction**

* Most popular enrichment methods used include overrepresentation analysis (ORA) and gene set enrichment analysis (GSEA).
    * ORA tests whether a gene set contains disproportionately many genes of significant expression change.
    * GSEA tests whether genes of a gene set accumulate at the top or bottom of a gene vector when ordered by direction and magnitude of expression change.
* GSEA has become a general term to include a wide range of other methods.
* Which method is the best for enrichment analysis (EA)? There is a lack of a standard method to be used for comparison.

**Methods**

* Datasets used are 42 microarrays and 33 RNA-seq datasets.
* Enrichment methods used for benchmarking include ORA and GSEA, as well as other ones including GLOBALTEST, SAFE, GSA.
* `edgeR` was used to estimate the dispersion.
* Multiple testing was used with an FDR cutoff of 0.05.
* Type I error rate was estimated.

**Results**

* `GSEABenchmarkeR` package available on Bioconductor.
* It is a framework for assessing enrichment methods systematically.
* The average runtime per dataset was empirically found to be between 7.7 seconds to 32.6 minutes depending on the choice of method.
* GSEA especially is computationally expensive and showed the greatest runtime.
* Statistical significance can be found using the null hypothesis that no genes in the set of intereset are DE.
* EA methods report different parts of gene sets as significant.

**Discussion**

* Gaps in literature: benchmarking of new methods and testing methods based on compute cost, proportion of rejected null hypotheses, control of type I error rate, relevance of gene set rankings.
* GSEA was originally published base on microarrays, so we need to quantitatively justify why it can work for RNA-seq.
* Authors recommend ORA for simple gene list because it is easy and fast.

### Conclusion and Outlook

* I have not heard about a lot of the EA methods mentioned in this paper (the two that I know are ORA and GSEA).
* There will probably be new methods developed in the future due to the evolving nature of this field.
