# Getting Started

## Getting the data loaded and first steps

Prerequisites:

- Download [R](https://cran.r-project.org/)
- Download [Rstudio](https://www.rstudio.com/products/rstudio/download/#download)
- Download data

The dataset is saved in the RDS.gz format. After you download and unpack the .zip file from your group. RDS is a R specific file format for saving R single R objects. To load it into R run 

```R
input_data <- readRDS(file = "PATH/TO/AML_Mono_list.RDS.gz")
# OR if your the file is in your working directory
readRDS("AML_Mono_list.RDS.gz")
```

The resulting object is a list with four slots containing data frames.

- tiling (5Kb window of the genome)
- genes
- promoters
- cpgislands

```R
names(input_data)
Gene_data_frame<- input_data[["genes"]]
# OR
Gene_data_frame <- input_data$genes
```

Lets have a look at the genes table.

```R
> dim(Gene_data_frame)
[1] 56187    30
```

There are 56187 rows and 30 columns in this dataframe. In the following I will give the columnnames and explain them:

| Name |   Explaination |
| ------| ------|
| Chromosome | ... |
| Start   | Start Position (bp)|
| End | End Position (bp) |
| Strand | ... |
| Symbol | Corresponding gene sympbol (only in gene table) |
| entrezID | Gene ID from entrezGene Database |
| CpG | # of CpGs in region |
| GC | Number of GCs in region |
| G | Number of Gs in region |
| C | Number of Cs in region |

After these columns comes the data. For each sample there are two columns; one column contains the methylation BETA value (Percentage of Methylation) and the column with `_coverage` at the end has the sequencing depth at this position aka. the number of reads mapped to this region (an important QC measure). Beta values range from 0 (demethylated) to 1 (fully methylated) denoting the amount of CpG methylation in these regions. Whole geneome bisulfite sequencing uses short read sequencing to get the amount of methylated CpGs [Wikipedia in case you don't know how bisulfite sequencing works](https://en.wikipedia.org/wiki/Bisulfite_sequencing). The coverage denotes how many reads where mapped during the alignment procedure (Bioinfo 3. FS). What could it mean when the coverage is very low (or very high)?

## Sample_annotation

There is also a sample annotation sample_annotation.csv file. A CSV file is table which is separated by commas. You can import this format into Microsoft Excel or Pages or whatever you use. However you can also load it into R using the `read_table` function.

This table has a bunch of information on the samples. Don't worry a lot of it is not relevant for you so if you don't understand a column you probably don't need it. Here you can check which samples are from Tumor and which aren't if the naming in the table is unclear. 

## What should I do first

Since most of you are R novices you should start off getting used to working with R commands. To get started I would recommend to tidy up the data. Load one dataset in (not tiling since it is huge) and split off the coverage and beta values into a new dataframe. Consider which rownames to keep and which not. Try to get your data into a easy usable format. Be careful about variable types. R likes to transform these variables into factors which you can't calculate with. Try to plot the density function of methylation in one sample using `plot(density(INSERT VECTOR OF CPG VALUES HERE))`

## About Git(hub)

Git can be a bit difficult to get used to at first. Some have already forked the group repository. While this is could to create a Playground for testing, I highly recommend that all of you try to work on the main repository. 
While apps/programs for git are great, be careful with them since they can also sometimes break things. But they are a great starting point.

The standard workflow for a project as yours would be to create branches when you work on something (one concrete function or idea) and then merge it to the master branch when it is finished. Make sure to `git fetch` changes from master often, because if your branch is too different from the master branch you will arrive in merge hell and this can take hours to resolve. 

But basic git is easy so don't worry about it to much

![git is easy](https://imgs.xkcd.com/comics/git.png)




