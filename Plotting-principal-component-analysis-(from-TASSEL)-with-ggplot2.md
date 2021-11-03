# Plotting principal component analysis (from TASSEL) with ggplot2

## Load libraries

```{r}
library(ggplot2)
library(ggrepel)
```

Set your working directory/folder

```{r}
setwd("E:/2021_Cam_genome_skim/angsd_out")
```
Read in data as .csv file

```{r}
aflp <- read.csv("JS_aflpcap_pca.csv",header=TRUE)
```
[Data file with PC scores and names of individual samples](https://github.com/barrettlab/data_files_tutorials/blob/main/JS_aflpcap_pca.csv)

Create the plot with ggplot2

```{r}
p <- ggplot(aflp, aes(PC1, PC2))
```

Plot the data, defining colors and using ggrepel to make the labels less chaotic

```{r}
p+geom_point(aes(color=awn,size=3)) +
scale_color_manual(values=c("red","blue")) +
geom_text_repel()
```
![PCA plot](https://github.com/barrettlab/data_files_tutorials/blob/main/Js_aflp_pca.png)