I first thought of using this Alzheimer's dataset: [GSE266358](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE266358)

Unfortunately, after extracting the contents of the TAR file offered on GEO, each sample's counts was contained in a different file, with naming that was slightly confusing. 

Instead, I opted to use this dataset: [GSE211993](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211993)

Once I reached the gene mapping stage, though, I realized that many of the rows' identifiers began with "CAT" rather than "ENS". I did not find any gene naming systems that began with "CAT", and opted to choose a different dataset instead. 

# Now we get rid of low counts
- filter out if not expressed in all samples for any conditions (so just one being low is enough to remove)
- remember, do it by counts per million (based on library size, I guess reads?)
 

