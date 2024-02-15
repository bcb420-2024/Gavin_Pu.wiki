**Objective**

Read "Analyzing RNA-seq data with DESeq2". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.25 h; Date Started: 2024-02-14; Date Completed: 2024-02-14

### Progress

**Standard Workflow**

* DESeq2 takes unnormalized counts as input.
* Input can be in many formats, including a count matrix.
* To perform differential expression analysis, simply run `DESeq()` followed by `results()` to view results.
* Other packages like Glimma have useful visualizations for these results.

**Data Transformations and Visualization**

* You can transform count data by taking its logarithm after adding some constant (like 1) to it. This is easier to visualize and prevents the problem of having any logarithms equal to negative infinity.
* PCA is useful for showing the overall effects of covariates and batches.

**Variations to the Standard Workflow**

* Hypothesis tests supported by DESeq2: Wald test and LRT
* You can also fit your own custom dispersion.
* Use Cook's distance to find likely outliers.

### Conclusion and Outlook

* This was a very long document that read as documentation for DESeq2.
* Some parts were highly technical, such as when they began to describe their mathematical model.
