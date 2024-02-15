**Objective**

Read "Count-based differential expression analysis of RNA sequencing data using R and Bioconductor". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2023-02-14; Date Completed: 2023-02-14

### Progress

**Introduction**

* DESeq and edgeR are Bioconductor packages to analyze RNA-seq read data.
* Major steps: sequence data quality checks, mapping reads, feature counting, normalization, differential comparison
* Provides an integrated, complete pipeline that is easy to use.
* Modular design allows users to enter the pipeline in multiple places.
* Authors used Sweave and several other R packages to create their paper.
* They use `<-` instead of `=` for assignment, which is probably better for new users but needlessly confusing for people who know R.
* Recommendation: keep records of all commands used for reproducibility.

**Methods**

* Authors performed all experiments on a Unix-like OS.
* Setup requires bowtie2, tophat2, samtools and (of course) R.
* Methods are written in a tutorial-like format with many imperative verbs.
* I'm not finding them helpful because the authors tend to write code with inadequate explanation as to what is going on. Users who already know R will not need them, and users who do not know R cannot follow them.
* As in almost all analyses, most of the time is spent of getting the data into a form that you can actually use for analysis.

### Conclusion and Outlook

* The R code in this paper might be useful for my project.
* I'm especially interested in the dispersion parameter because I did not put that in Assignment 1 and have little knowledge of what it actually does.
