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
* Finally, build the image using the Dockerfile.

## Generating the container

I generated the new container using the following command:
```
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects \
  -p 8787:8787 \
  5d33f23d09da
```
Note that "5d33f23d09da" was the image ID of the new image I generated.

## Complete basic R task

* The random matrix of integers:

<img width="391" alt="Screenshot 2025-01-11 at 12 31 28 AM" src="https://github.com/user-attachments/assets/f92f0549-a0b9-4eb9-927a-d942ba946ed3" />

* The fold change in data frame format:

<img width="342" alt="Screenshot 2025-01-11 at 12 28 36 AM" src="https://github.com/user-attachments/assets/ea516403-4b17-4173-8fc0-4e3386bbe74a" />



