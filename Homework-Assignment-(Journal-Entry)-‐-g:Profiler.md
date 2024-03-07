**Objective**

Run a [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis on a list of genes. Answer some questions based on the results.

Time Estimated: 0.5 h; Taken: 0.5 h; Date Started: 2024-03-07; Date Completed: 2024-03-07

### Progress

**Running g:Profiler**

* Given a list of [genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt).
* Set parameters for g:Profiler.
    * Data sources: Reactome, GO biological process, WikiPathways
    * Advanced options: Benjamini-Hochberg FDR for Significance threshold

**1. What is the top term returned in each data source?**

* For GO biological processes, it is immune system process (GO:0002376).
* For Reactome, it is Immune System (REAC:R-HSA-168256).
* For WikiPathways, it is TYROBP causal network in microglia (WP:WP3945).

**2. How many genes are in each of the above gene sets returned?**

* There are 2,776 genes in immune system process (GO:0002376).
* There are 2,052 genes in Immune System (REAC:R-HSA-168256).
* There are 60 genes in TYROBP causal network in microglia (WP:WP3945).

**3. How many genes from our query are found in the above gene sets?**

* 287 genes from our query are found in immune system process (GO:0002376).
* 218 genes from our query are found in Immune System (REAC:R-HSA-168256).
* 27 genes from our query are found in TYROBP causal network in microglia (WP:WP3945).

**4. Change g:Profiler settings so that you limit the size of the returned gene sets. Make sure the returned gene sets are between 5 and 200 genes in size. Did that change the results?**

* It did not change the results for WikiPathways because TYROBP causal network in microglia (WP:WP3945) only has 60 terms, but it did change the results for the other two data sources.
* The top term for GO biological processes is antigen processing and presentation (GO:0019882). There are 115 genes in this set, and 42 genes from our query are in this set.
* The top term for Reactome is Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (REAC:R-HSA-198933). There are 181 genes in this set, and 46 genes from our query are in this set.

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

* I think that this list represents the immunoreactive subtype because the terms we found suggest that there is some interaction (perhaps through antigen processing) happening between a lymphoid cell (perhaps a microglia) and a non-lymphoid cell (perhaps the ovarian cancer cell).

**6. Bonus: The top gene returned for this comparison is TFEC (Ensembl gene ID: ENSG00000105967). Is it found annotated in any of the pathways returned by g:Profiler for our query? What terms is it associated with it g:Profiler?**

* TFEC is not found annotated in any results with between 5 and 200 genes. However, for terms of up to 10,000 genes, TFEC is found in response to stimulus (GO:0050896), response to stress (GO:0006950), cellular response to stimulus (GO:0051716), and positive regulation of biological process (GO:0048518).

### Conclusion and Outlook

* g:Profiler is an easy way to find associated pathways (as well as other terms) for a gene set.
* The term size will probably have to be adjusted when using it to find more specific terms rather than general ones like "immune system process".
