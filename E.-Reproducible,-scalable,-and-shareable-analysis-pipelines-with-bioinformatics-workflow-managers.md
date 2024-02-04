**Objective**

Read "Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers". Take notes on it.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2024-01-14; Date Completed: 2024-01-14

### Progress

**Introduction**

* Many bioinformatics tools perform one step in a pipeline. Ideally, pipelines can be automated.
* Traditional pipelines are not easily generalizable to any machine infrastructure and often lack documentation.

**Data provenance**

* Everything that was used in the past to generate some data.
* Workflow managers automatically track parameters used and versions of software.

**Portability**

* Two main solutions: package managers and containers
* Package managers install and configure software automatically across different machine infrastructures.
* Containers create a virtual machine within a physical machine to allow cross-platform runs.

**Scalability**

* As analyses become bigger and more resource intensive, workflow managers must be able to schedule steps as efficiently as possible.
* Parallelization of jobs, monitoring CPU and memory requirements, dynamic scheduling

### Conclusion and Outlook

* Many different workflow managers are available for users of all different skill sets (GUIs, CLIs, etc.).
* Currently the only one I've seen in bioinformatics is Snakemake though I've never used it.
* The larger a project is, the more useful a workflow manager seems.
