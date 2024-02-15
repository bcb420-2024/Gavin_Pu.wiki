**Objective**

Read "edgeR 4.0: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.25 h; Date Started: 2024-02-14; Date Completed: 2024-02-14

### Progress

**Introduction**

* This is a preprint introducing edgeR version 4, which includes a continuous version of the negative binomial distribution (for fractional counts) and unbiased QL-dispesion estimates.
* For increased speed and reduced memory, parts of edgeR were rewritten using C++.

**Materials and Methods**

* edgeR assumes that the expected number of reads can be modelled as a log-linear model.
* Empirical Bayes estimation can estimate the dispersion parameter of negative binomial models.
* You can also set library sizes for individual observations.

**Results**

* Negative binomial distributions can model count data where the variance is not necessarily equal to the mean.
* The dispersion parameter is an estimate of the coefficient of variation, $\frac{\sigma}{\mu}$.
    * Unbiased estimation of the dispersion conditions the likelihood on the linear model estimators rather than evaluating the MLE directly.
* The negative binomial distribution is also easily incorporated into a GLM.
* edgeR now supports fractional counts with the help of a continuous generalization of the negative binomial distribution.
    * Replaced all binomial coefficients with gamma functions.
    * Calculated normalizing constant to ensure density has area 1.
* Major pipeline steps supported: importing data, preprocessing, dispersion estimation, differential expression analysis
* Like limma, edgeR has tools to create an MDS plot.
* To support OOP, use `as.data.frame()` to coerce any edgeR object into a data frame.

### Conclusion and Outlook

* edgeR has features that are useful throughout all steps of the analysis pipeline.
* The new tools created seem to be rigorous and well-thought out.
