**Objective**

Read "A scaling normalization method for differential expression analysis of RNA-seq data". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.25 h; Date Started: 2024-02-04; Date Completed: 2024-02-04

### Progress

**Background**

* Normalization is critical for estimating and detecting DE accurately by removing technical biases.
* Scaling to library size alone may be too simple for many biological contexts, especially with DE genes that take reads away from other genes.

**Results and discussion**

* The proportion of reads attributed to a given gene in a library depends on the entire sample's expression.
* TMM (trimmed mean of M values) is a normalization method that can be built into the statistical model for testing DE.

**Materials and methods**

* Trimmed mean: mean after removing upper and lower percentage of data.
* Assume that counts mapping to a gene follow a Poisson distribution.

### Conclusion and Outlook

* TMM has been released in the edgeR package in Bioconductor, so I will probably be using it some point in my analysis.
