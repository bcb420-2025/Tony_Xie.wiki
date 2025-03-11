# Assignment 2

Estimated time: 15 hours. Actual time: more like 20 (I underestimated the amount of time I would take to find suitable gene sets).

Some preliminary notes on the direction of the assignment:
- Comparing Limma, edgeR and DESEQ2, Limma is the oldest and designed for microarray expression. DESEQ2 and edgeR are much better suited for RNAseq analysis, as they take into consideration the negative binomial distribution of the counts into their linear models determining statistical significance.
- I should use the MDS plot to justify my design matrix and the conditions that I'm investigating. In assignment 1, the control and test conditions clustered well separately, and I'm confident that I'll come across many significant differentially expressed genes. 
- It's interesting to the consider the design matrix as an actual matrix. Categorical variables are encoded with factors (either 0 or 1)
- The general p-value (then correction)
- for multiple hypothesis testing, when you're making a ton of comparisons
- as interests performed increases, likelihood of positive result from change increases

bonferonni -> divides overly stringent -> simply divides p-value by number of comparisons
prof prefers BH. 

in prof example, adds patient info (put the actual factor to stratify for last


estimating dispersion using normalized values: 

genes of interest:
- NEUROD1: https://pmc.ncbi.nlm.nih.gov/articles/PMC3967760/ (down regulated)
- GABRA1: https://www.science.org/doi/10.1126/sciadv.abb5398 (down regulated)

Original Paper: Link between amyloid B and ferroptosis pathway
- Treatment strategies targeting beta amyloid and neurofibrillary tangles are generally ineffective
- ferroptosis -> iron accumulation-related and lipid peroxidase-driven
- ferroptosis-related genes are diff. expressed in AD pathology
- does an interaction between beta amyloid and ferroptosis exist?
- Gpx4 is an interesting target -> an antioxidant enzyme that's a key ferroptosis regulator (regulation differs along disease progression, though, so be careful)
- differential expression of AD organoids to isogenic controls -> activation of ferroptotic pathway
- some important ones: ferritin, ferroportin, NCAO4, GPX4, 4HNE

For the actual brain organoid study:
- they first looked at neuronal progenitor cells differentiated from iPSCs -> decrease in HMOX1 and Serotransferrin (TF), enrichment of Glutathione synthetase (GSS) and ceruloplasmin (CP) -> at early stages, increased resistance to ferroptosis
- then, generated brain organoids by cultivating cells for 100 days (for maturation)
- AD organoids downregulated MAP1LC3A, ACSL6, GCH1, PRNP
- upregulated GCLC, SAT1, FTl, HMOX1, SLC39A14, TP53, STA2, among others
- figure 5B -> there are quite a few to star

these are all ferroptosis-related genes

(note that I may have removed some of them...)

only 10 of the ferroptosis-related genes are expressed at a sufficiently high level in our dataset (not very many...) 
- maybe go back and change it a little bit?
- double check this when you go back
- the dataset is from the WP dataset (provided by MSigDB)


As a refresher from Assignment 1, the subset of replicates I used for the analysis and their corresponding annotations were the following: 

<img width="471" alt="Screenshot 2025-03-10 at 4 00 21 PM" src="https://github.com/user-attachments/assets/6a18a67d-d9b0-4896-bfd8-3714f5fdd61e" />

Where the first four brain organoid samples were annotated as PSEN1 DeltaE9 mutants, and the latter four were annotated as isogenic controls. Something was a little fishy, though. These annotations---taken from GEOQuery---did not match the names of the sample files depicted on the GEO page here:

<img width="222" alt="Screenshot 2025-03-10 at 4 03 05 PM" src="https://github.com/user-attachments/assets/5157b99d-49f8-45a2-84e9-f45fbcaaa332" />

<img width="222" alt="Screenshot 2025-03-10 at 4 03 05 PM" src="https://github.com/user-attachments/assets/e254f4e0-3fa7-4f98-b950-96b184845a4e" />

More specifically, the annotations seem to be opposite to the sample file names, and it was unclear which one was correct. 

First, I opted to go with the annotations grabbed with GEOQuery, obtaining the following design matrix:

<img width="427" alt="Screenshot 2025-03-10 at 4 07 44 PM" src="https://github.com/user-attachments/assets/b6a43bbc-b8d3-4592-9d0d-5ccf879f28a1" />

Using this matrix, I would theoretically obtain fold changes of the isogenic control to mutant expression levels (ie. a positive fold change indicates greater expression levels in the mutant). 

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
