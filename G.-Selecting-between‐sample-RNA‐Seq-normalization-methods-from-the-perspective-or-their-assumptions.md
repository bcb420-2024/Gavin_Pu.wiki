**Objective**

Read "Selecting between-sample RNA-Seq normalization methods from the perspective or their assumptions". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2024-02-04; Date Completed: 2024-02-04

### Progress

**Introduction**

* RNA-Seq produces RNA fragments that are converted to cDNA. Normalization is required to account for factors that affect read mappings like GC-content, length, and sequencing depth.
* Different normalization methods rely on different assumptions, which biologists don't often pay attention to.

**Gene expression and normalization**

* Correct normalization should result in correct relationships in read counts. The ratios of expression of DE genes should represent the true ratios found in cells.
* Naive comparison of reads does not account for how the number of reads aligned to a specific gene varies greatly or for how the number of reads across samples is not constant.

**Normalization methods and assumptions**

* Genes are DE between two different conditions if their expression levels are different under said two conditions.
* Normalization by library size: RPKM (reads per kilobase per million mapped reads)
    * Assume that each condition has the same amount of mRNA per cell.
* Normalization by distribution or testing using statistical distributions or statistical tests to compare samples.
    * Assume that DE and non-DE genes behave the same and that there is roughly the same number of up-regulated and down-regulated genes across conditions.
    * TMM (trimmed mean of the M-values) is implemented in the edgeR package.
    * Chi-square GOF tests can identify non-DE genes.
* Normalization by controls is important if other conditions are violated. Controls are not affected by any conditions present, so normalizing on controls can correct expression levels and fold changes.
    * Assume that controls for the experiment behave like non-control genes.
    * Housekeeping genes are commonly used as a control since we assume that they are not DE.

**Importance of the assumptions**

* Knowing assumptions allows us to choose the method of normalization that is best suited to our experiment.
* If the total mRNA per cell is equivalent over all conditions, try normalization by library size.
* If there is symmetric DE across conditions, try normalization by distribution or testing.
* Authors present many simulations of different normalization methods under different initial parameters (such as amount of mRNA per cell, symmetry vs. asymmetry).

**Evaluation of methods and assumptions**

* Usually, total count and RPKM/FPKM perform worse than other methods.
* DESeq and TMM usually perform well, but it is difficult to know whether their assumptions have been met (DE and non-DE genes behave the same and have balanced expression).
* Authors recommend that the method chosen should depend on defining DE and determining which assumptions suit the experiment.

### Conclusion and Outlook

* In MGY441H1, I learned RPKM/FPKM and TPM from Jesse Gillis as two methods of normalization often used in bioinformatics.
* It looks like there are much better alternatives, as FPKM is probably the worst one.
