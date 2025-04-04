# Assignment 2

Estimated time: 15 hours. Actual time: more like 20 (I underestimated the amount of time I would take to find suitable gene sets).

## Preliminary Thoughts

Some preliminary notes on the direction of the assignment:
- Comparing Limma, edgeR and DESEQ2, Limma is the oldest and designed for microarray expression. DESEQ2 and edgeR are much better suited for RNAseq analysis, as they take into consideration the negative binomial distribution of the counts into their linear models determining statistical significance.
- I should use the MDS plot to justify my design matrix and the conditions that I'm investigating. In assignment 1, the control and test conditions clustered well separately, and I'm confident that I'll come across many significant differentially expressed genes. 
- It's interesting to the consider the design matrix as an actual matrix. Categorical variables are encoded with factors (either 0 or 1)
- The general p-value is often not sufficient to determine statistical significance. With differential expression analysis, one is conducting thousands of tests, and multiple hypothesis testing is needed.
- Bonferonni divides the p-value by the number of tests. THis accounts for the familywise error rate (odds of a single test being a false positive) and is often considered too rigorous. 
- Benjamni-Hochberg is generally preferred.

## Thoughts on the original paper and on a ferroptosis focus

[Here's a link](https://www.nature.com/articles/s41419-024-07152-0) to the original paper. I've also cited it here properly:

Majerníková, Naďa, et al. "The link between amyloid β and ferroptosis pathway in Alzheimer’s disease progression." Cell Death & Disease 15.10 (2024): 782.

Reading it over again, here are some important things to consider:
- Treatment strategies targeting beta amyloid and neurofibrillary tangles are generally ineffective, which is why the authors were motivated to identify alternative pathogenic mechanisms of Alzheimer's
- Ferroptosis is iron accumulation-related and lipid peroxidase-driven
- Ferroptosis-related genes are differentially expressed in AD pathology, as shown in mouse models. 
- Does an interaction between beta amyloid and ferroptosis exist? Ie. does diminishing ferroptosis decrease beta amyloid deposits. Furthermore, does reducing beta amyloid diminish ferroptosis?
- Gpx4 is an interesting target -> an antioxidant enzyme that's a key ferroptosis regulator (regulation differs along disease progression, though, so be careful)
- differential expression of AD organoids to isogenic controls -> activation of ferroptotic pathway
- some important ones: ferritin, ferroportin, NCAO4, GPX4, 4HNE

For the part of the paper that discusses the actual RNAseq study on the brain organoids:
- they first looked at neuronal progenitor cells differentiated from iPSCs, which showed a decrease in HMOX1 and Serotransferrin (TF), enrichment of Glutathione synthetase (GSS) and ceruloplasmin (CP). This implies that at early stages, Alzheimer's genotypes may have increased resistance to ferroptosis
- Then, generated brain organoids by cultivating cells for 100 days (for full maturation). By day 50, plaque formation was already significant. 
- AD organoids downregulated MAP1LC3A, ACSL6, GCH1, PRNP, while upregulated GCLC, SAT1, FTl, HMOX1, SLC39A14, TP53, STA2, among others. These are all ferroptosis-related genes.
- This is demonstrated in figure 5B  here:

I should focus on ferroptosis-related gene sets for my gene-set enrichment analysis. 
- Both KEGG and WikiPathways have gene sets for ferroptosis. Make sure to test both of them. 

## Data Analysis for Assignment 2

### Sample Annotations, Model Design and Initial Mishaps

As a refresher from Assignment 1, the subset of replicates I used for the analysis and their corresponding annotations were the following: 

<img width="471" alt="Screenshot 2025-03-10 at 4 00 21 PM" src="https://github.com/user-attachments/assets/6a18a67d-d9b0-4896-bfd8-3714f5fdd61e" />

Where the first four brain organoid samples were annotated as PSEN1 DeltaE9 mutants, and the latter four were annotated as isogenic controls. Something was a little fishy, though. These annotations---taken from GEOQuery---did not match the names of the sample files depicted on the GEO page here:

<img width="222" alt="Screenshot 2025-03-10 at 4 03 05 PM" src="https://github.com/user-attachments/assets/5157b99d-49f8-45a2-84e9-f45fbcaaa332" />

<img width="222" alt="Screenshot 2025-03-10 at 4 03 05 PM" src="https://github.com/user-attachments/assets/e254f4e0-3fa7-4f98-b950-96b184845a4e" />

More specifically, the annotations seem to be opposite to the sample file names, and it was unclear which one was correct. 

First, I opted to go with the annotations grabbed with GEOQuery, obtaining the following design matrix:

<img width="427" alt="Screenshot 2025-03-10 at 4 07 44 PM" src="https://github.com/user-attachments/assets/b6a43bbc-b8d3-4592-9d0d-5ccf879f28a1" />

Using this matrix, I would theoretically obtain fold changes of the isogenic control to mutant expression levels (ie. a positive fold change indicates greater expression levels in the mutant). 

### Corrected Model Design, Differential Gene Expression Analysis and ORA

As Professor Isserlin mentioned in lecture, I opted to use the edgeR package to estimate statistically significant differential expression levels under the understanding that models taking in account the negative binomial distribution of RNAseq were more sensitive than pure linear models. Over 5000 genes met the p-value threshold of 0.05, and over 3500 met a threshold of 0.05 adjusted via Benjamni-Hochberg correction. 

The original paper by Majernikova et al. identified 14 significantly differentially expressed ferroptosis-related genes using a p-value cutoff adjusted for multiple hypothesis testing. They depicted the fold changes as follows:

<img width="273" alt="Screenshot 2025-03-10 at 4 12 36 PM" src="https://github.com/user-attachments/assets/a4058852-8a1c-4877-b96d-face4b2b5180" />

Where genes like SAT1 and HMOX1 were overexpressed in PSEN1 DeltaE9 mutants, while GCH1 was significantly underexpressed. However, with my analysis using edgeR and the model matrix based on the GEOQuery annotations, I obtained the following: 

<img width="600" alt="Screenshot 2025-03-10 at 4 21 52 PM" src="https://github.com/user-attachments/assets/629ee5eb-9ba8-4e14-90af-c6a41fbdd949" />

In essence, all the upregulated ferroptosis genes in the paper were underregulated here, and vice versa. Thus, I realized the names of sample files---and not the QEOQuery annotations---were correct. I changed the sample info annotations as follows:
 
<img width="470" alt="Screenshot 2025-03-10 at 4 24 35 PM" src="https://github.com/user-attachments/assets/a9fb9e58-cff0-4b5b-b594-6a147f6e6b22" />

Used the following design matrix:

<img width="421" alt="Screenshot 2025-03-10 at 4 26 08 PM" src="https://github.com/user-attachments/assets/e6021dbb-c2c9-4651-9283-84179214a64b" />

And obtained these fold change and statistical values for the ferroptosis-related gene expression:

<img width="593" alt="Screenshot 2025-03-10 at 4 27 52 PM" src="https://github.com/user-attachments/assets/c9190664-cd6d-4647-b9ea-48101993a8d6" />

Which match the results in the paper, as desired. Generating a volcano plot for the differentially expressed results and plotting the differentially expressed ferroptosis-related genes, we see:

<img width="663" alt="Screenshot 2025-03-11 at 3 04 24 AM" src="https://github.com/user-attachments/assets/d81c5eff-a6be-4c91-9000-4e63eb631564" />

In total over 3500 genes met the threshold cutoff, which is to be expected given how well the samples for each condition clustered together. 

Unfortunately, many of the ferroptosis-related genes are closer to the bottom of the volcano plot, suggesting that other pathways may dominate the differentially expressed genes list. 

Observing the top 10 genes by adjusted p-value (using Benjamni-Hochberg correction), we see:

<img width="669" alt="Screenshot 2025-03-11 at 3 02 32 AM" src="https://github.com/user-attachments/assets/5ba3590c-4e6f-4636-b0a6-d500b03c18a7" />

Many of the up-regulated genes are transcription factors involved in neurodevelopment. PSEN1 is an important player in neurodevelopment, and thus somewhat strange to see that this is the case. Maybe this is due to the not-necessarily loss-of-function nature of the PSEN1 DeltaE9 mutation. In literature, it has been shown that PSEN1 DeltaE9 is dominant negative, in that the mutated catalytic site is a poison subunit for the gamma-secretase complex responsible for cleaving APP into beta amyloid. However, it is mildly unclear how the mutation affects PSEN1's other roles. Perhaps they are enahanced, which is why most of the up-regulated genes are involved in neurodevelopment? I'm not sure. 

Finally, conducting gene set enrichment analysis, I observed the following (for my upregulated set: 

<img width="1027" alt="up_KEGG" src="https://github.com/user-attachments/assets/814c5695-c3f6-4de9-9492-a1fcbc882a64" />

For my downregulated set:

<img width="1022" alt="down_KEGG" src="https://github.com/user-attachments/assets/dfeb9b6a-0240-4f4e-8cad-e28b03d805e6" />

For all differentially expressed genes:

<img width="1020" alt="all_KEGG" src="https://github.com/user-attachments/assets/8baa732b-350d-4bf2-8ba2-99cb2724aefe" />

The numbers don't quite add up for the differentially expressed genes... I'm not exactly sure why. Since the upregulated and downregualted sets had about 3400 matches, I feel like the complete differentially expressed gene matches should also be around 3400. Where did the 400 remaining ones go? Cause for later analysis. I discuss most of my observations and ground them in existing literature in Assignment 2.