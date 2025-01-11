## Creating new dockerfile image

* First, create a file named "Dockerfile"
* Base the new image off of the existing BCB420 image using the "FROM" command as shown below:
```
FROM risserlin/bcb420-base-image:winter2025-arm64
```
* Then, install the required packages using the "RUN" command and specifying "R" after it as follows:
```
RUN R -e "install.packages(c('DESeq2', 'pheatmap', 'enrichplot'), repos='http://cran.rstudio.com/')"
```

## Generating new container and writing the code

I generated the new container using the following command:
```
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects \
  -p 8787:8787 \
  5d33f23d09da
```
Note that "5d33f23d09da" was the image ID of the new image I previously generated.


