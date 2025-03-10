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

After running the differential gene expression analysis with my model design, I realized something was off. 

