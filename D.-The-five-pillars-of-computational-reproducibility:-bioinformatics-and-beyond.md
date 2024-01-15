**Objective**

Read "The five pillars of computational reproducibility: bioinformatics and beyond". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2024-01-14; Date Completed: 2024-01-14

### Progress

**Introduction**

* Many analyses in bioinformatics lack reproducibility.
* Unscripted data analysis and a lack of documentation can lead to erroneous results.

**Recommendations**

* Pipelines should be coded to run automatically so there is no need to manually redo analyses, which is more prone to error.
    * Do NOT use spreadsheets!
    * Exception: data cleaning is usually done by hand. Document what happened to clean the data.
* Literate programming allows users to insert documentation alongside code, present embedded outputs in order, and generate reports in various file formats.
* Version control systems like Git save past history of code and facilitate collaboration on projects.
* Use virtual machines (VMs) to recreate the software environment needed to run past code.
* If researchers do not share their data, their results are unverifiable. Often, the data is, in fact, not available upon request.

**Challenges**

* Journals often do not ensure that any analyses submitted are reproducible.
* The focus of research is currently on finding novel directions rather than making sure existing information is solid.
* Not everyone in life science has data science training.

### Conclusion and Outlook

* Seems like bioinformatics has a lot of problems in its methodology to address.
* I'm glad to be doing CS and statistics alongside biology. Knowing how to use software and data is very valuable.
