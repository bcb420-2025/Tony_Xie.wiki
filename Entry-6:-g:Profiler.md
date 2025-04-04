**Estimated Time:** 30 minutes (I've finished assignment 2 and I am retroactively completing this, so I don't expect it to take too long)

**Actual Time:***

## The Process

- I inputted the genelist.txt file linked in the homework assignment
- I selected Reactome, GO biological process and WikiPathways as the data sources
- I selected the Benjamni-Hochberg FDR correction method for multiple hypothesis testing (threshold 0.05)

## Questions:

### 1. What is the top term returned in each data source?

The top terms and their associated p-values/FDR are as follows:

| Dataset | Top Term | FDR (Benjamni-Hochberg) |
| ------------- | ------------- | ------ |
| GO biological process  | immune response | 1.23x10<sup>-148</sup> |
| Reactome  | Immune system  | 1.04x10<sup>-76</sup> |
| WikiPathways | TYROBP causal network in microglia | 1.47x10<sup>-21</sup> |

### 2. How many genes are in each of the above genesets returned? 

The total number of terms in each of the above genesets are as follows:
- immune response (GO biological process): **2008**
- Immune system (Reactome): **2079**
- TYROBP causal network in microglia (WikiPathways): **60**

### 3. How many genes from our query are found in the above genesets?

The number of genes in our query that are found in the top scoring genesets (the intersection) are as follows:

- immune response (GO biological process): **256**
- Immune system (Reactome): **218**
- TYROBP causal network in microglia (WikiPathways): **27**

Note that 425, 333, and 302 of our total query genes are represented in GO:BP, Reactome, and WikiPathways, respectively.

### 4. Does limiting the size of the returned genesets to between 5 and 200 change the results?

Yes, the top term for now GO:BP is "antigen processing and presentation" (FDR: 1.27x10<sup>-39</sup>) and the top term for Reactome has changed to "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" (FDR: 8.51x10<sup>-28</sup>. The top term for WikiPathways remains the same. These changes make sense, as the previous top terms for GO:BP and Reactome each contained over 2000 genes, while the top term for WikiPathways contained 60. 

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?




