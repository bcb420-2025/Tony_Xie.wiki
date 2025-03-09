Limma, edgeR and DEseq2:
- Limma is designed for microarray expression -> edgeR is better suited
- they use linear models (how they do so is a little unclear right now, though)

Use an MDS plot first to see if there's clear separation between the conditions

use the model matrix function first to define the model design
- dimensions are number of samples against number of factors (factor values are encoded as 1, 0)

then, empirical bayes function (based on the linear model), and get the top results 

look into rnaseq distributions...

get general p-value (then correction)
- for multiple hypothesis testing, when you're making a ton of comparisons
- as interests performed increases, likelihood of positive result from change increases

bonferonni -> divides overly stringent -> simply divides p-value by number of comparisons
prof prefers BH. 

in prof example, adds patient info (put the actual factor to stratify for last
