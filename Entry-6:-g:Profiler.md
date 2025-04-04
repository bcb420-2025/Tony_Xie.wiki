**Estimated Time:** 30 minutes (I've finished assignment 2 and I am retroactively completing this, so I don't expect it to take too long)

**Actual Time:*** 1 hour (the bonus took a little more time than expected)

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

Yes, the top term for now GO:BP is "antigen processing and presentation" (FDR: 1.27x10<sup>-39</sup>) and the top term for Reactome has changed to "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" (FDR: 8.51x10<sup>-28</sup>). The top term for WikiPathways remains the same. These changes make sense, as the previous top terms for GO:BP and Reactome each contained over 2000 genes, while the top term for WikiPathways contained 60. 

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

According to The Cancer Genome Atlas program (TCGA), there exist at least 4 expression subtypes of ovarian cancer, notably: Immunoreactive, Differentiated, Proliferative and Mesenchymal <sup>[1]</sup>. Based on the immune system-related nature of most of the top overrepresented genesets, I think it's safe to say that the list probably represents the _immunoreactive_ subtype.  

### 6. Bonus:

I downloaded the g:Profiler results in .csv format to obtain the list of matching genes in each overrepresented gene set. TFEC appeared in the following when the original gene set size settings were used:

- response to stimulus
- response to stress 
- cellular response to stress 
- positive regulation of biological process 
- positive regulation of cellular process
- biological regulation 
- regulation of biological process
- regulation of cellular process 
- positive regulation of biosynthetic process
- positive regulation of macromolecule biosynthetic process
- positive regulation of metabolic process
- positive regulation of macromolecule metabolic process
- negative regulation of biological process
- negative regulation of cellular process
- regulation of gene expression
- regulation of biosynthetic process
- regulation of macromolecule biosynthetic process
- regulation of metabolic process
- regulation of macromolecule metabolic process
- negative regulation of metabolic process
- negative regulation of biosynthetic process
- negative regulation of macromolecule metabolic process

Notably, all the above gene sets are from GO:BP, and each contain well over 200 genes. I somewhat dislike using GO:BP annotations: so many of the above terms are definitely nested within each other, and there seems to be quite a bit of redundancy. Without any further evidence, I assume that TFEC is transcription factor, given how many regulation-related gene sets to which it belongs.


[1]: Chen, Gregory M et al. “Consensus on Molecular Subtypes of High-Grade Serous Ovarian Carcinoma.” Clinical cancer research : an official journal of the American Association for Cancer Research vol. 24,20 (2018): 5037-5047. doi:10.1158/1078-0432.CCR-18-0784


