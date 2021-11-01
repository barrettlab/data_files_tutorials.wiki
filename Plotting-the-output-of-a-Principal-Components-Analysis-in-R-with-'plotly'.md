# Plotting the output of a Principal Components Analysis in R with 'plotly'

We conducted a PCA on a .vcf file in TASSEL, and copied the first 5 Principal Components into a MS excel spreadsheet

Then, we saved as a '.csv' file so we can import into R

First, open Rstudio and set your working directory to where you store your data

```{r}
setwd("E:/2021_Cam_genome_skim/angsd_out")
```

Or, click the drop down menu 'Session > Set working Directory > Choose directory...' 

## Read in the data

[Data file with PC scores and names of individual samples](https://github.com/barrettlab/data_files_tutorials/blob/26a899035d86224e5c00ed6bf81d27de06c05e9d/Zoe_ISSR_tassel_PCA.csv)

```{r}
tass <- read.csv("Zoe_ISSR_tassel_PCA.csv", header=TRUE)
```
## Examine the data
```{r}
tass
```

## Load the plot_ly library

```{r}
### install.packages("plotly") -- you need to do this part once, the first time you use plotly. This downloads the R program 'plotly'
library(plotly)
```

## Set categories for plotting

```{r}

tass$awn[which(tass$awn == 0)] <- 'Awnless'
tass$awn[which(tass$awn == 1)] <- 'Awned'

## set "awn" categories, which in R we call a 'factor' 
tass$awn <- as.factor(tass$awn)
```

## Now, define the X, Y, and Z axes for plotting

```{r}
fig <- plot_ly(tass, x = ~pc1, y = ~pc2, z = ~pc3, color = ~awn, colors = c('blue', 'red'), text = tass$accession)
## add markers (categories) for plotting
fig <- fig %>% add_markers()

fig <- fig %>% layout(scene = list(xaxis = list(title = 'PC 1'),
								   yaxis = list(title = 'PC 2'),
								   zaxis = list(title = 'PC 3')))
```

## Plot the figure!
```{r}
fig
```
![PCA plot](https://github.com/barrettlab/data_files_tutorials/blob/main/PCA_plotly_stiltgrass_awns.png)

## You can mouse/scroll over each point to identify the sample. Can you find your sample?
