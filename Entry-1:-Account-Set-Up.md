I recently switched to a new M2 Macbook Air after my Surface laptop broke. I had to download R again, using this link: <https://cran.r-project.org/bin/macosx/>, and downloaded RStudio from here: <https://posit.co/download/rstudio-desktop/>.

Downloading docker from [this link](https://www.docker.com/products/docker-desktop/) was also really simple as well. Make sure after downloading it to **open** the application before running any docker commands on the terminal: there are further installation steps. If you don't do this, the docker command won't be recognized (a mistake that I encountered).

In the terminal, I created a "BCB420_code" folder, cd'ed into it, then ran the following command to create an instance of the BCB420 image:
```
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```
Note the "arm64" at the end of the image identifier required for M-series laptops. The volume maps items from the `BCB420_code` directory to the `/home/rstudio/projects` folder in the container. When the process finished, these messages were produced:
<img width="565" alt="Screenshot 2025-01-09 at 2 28 33 PM" src="https://github.com/user-attachments/assets/fe063a13-45b0-4218-83b9-f469524086c6" />

After opening up RStudio again via localhost:8787, I created some test scripts. Make sure to add them to the projects folder; I initially didn't, and was a little confused when the scripts didn't show in my `BCB420_code` folder. 

I then terminated the docker container, and as expected, trying to open localhost:8787 produced an error.



