# Working on Genomics


Genomic annotation of data mapped to a human genome.

## Introduction

The pursose of these exercises is to get the annotation of a genome in this case the Human Genome. We are going to use this mapping provenient of massive sequencing data. The result of this practice will be the obtentaining of a figure showing the frequency of the things we have sequenced classified by different genomic elements (coding regions, miRNAs, rRNA, snoRNA, etc). Everything using R/Bioconductor. This practice will not teach how to annotate genomes, this practice will show the advantages of usin R/Bioconductor to work on Genomic Data.

However, this process can be applied to any genome as long as it has the description of genomic elements with reference to contigs, ESTs, cDNAs, etc. 

### Packages to use
| Software       | Status|
| ------------- | ------|
| R/Bioconductor       | Installed|
| BioC packages: IRanges,rtracklayer,GenomicRanges,Rsamtools | Installed?|


## Introduction to IRanges.

In this practice wi will manipulate a lot of data, they are in Ranges (coordinates of genes, positions of mapped sequences, etc). One of the best ways to do it is using `IRanges`

`library(Biobase)`

`library(IRanges)`

We can generate an object of the class `IRanges` if we know the `starts` and `ends` of each range:

`x = IRanges(start=c(11,35,40), end=c(20,50,63))`

`x`

> `IRanges of length 3`

> `    start end width`

> `[1]    11  20    10`

> `[2]    35  50    16`

> `[3]    40  63    24`

To extract the basic information of these ranges we use:

`start(x) # All the starts`

`end(x)   # All the endsTodos`

`width(x) # Width of each range`

`range(x) # Total ranges`

There are a lot of useful functions.

`coverage(x) # Which is the sum of the coverage of each position`

> `'integer' Rle of length 63 with 6 runs`

> `  Lengths: 10 10 14  5 11 13`

> `  Values :  0  1  0  1  2  1`

`reduce(x)   # Fussion of the overlaped ranges.`

> `IRanges of length 2`

> `    start end width`

> `[1]    11  20    10`

> `[2]    35  63    29`

Let's see what more we can do:

`exons = reduce(x)`

`reads = IRanges(start=c(1,21,30,50,80), width=20)`

> `reads`

> `IRanges of length 5`

> `    start end width`

> `[1]     1  20    20`

> `[2]    21  40    20`

> `[3]    30  49    20`

> `[4]    50  69    20`

> `[5]    80  99    20`

`countOverlaps(exons, reads)`

> `[1] 1 3`

To get more details, please see the _vignette_ of IRanges `(openVignette(package="IRanges"))`.

## Getting the genome annotation.

First, we have to get the information about the elements to analyse in a genome. In this case we will work justo with known genes of the Human Genome. For all these elements in the genome we have to know the coordinates in the genome and what is the strand. It will be very useful to know what kind of elements are, i.e. if they are proteins, lncRNA, sRNA, etc.

There are many ways to get this kind of information. In this case we can download this information from [_Ensembl_](http://www.ensembl.org/index.html) from a GTF (Gene Transfer Format) file where all the genome annotation is written. For any other organism you can use a GTF and work with this doing it the same way.

Please download the file [human.Rdata](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/human.Rdata) and load it in the console.


`library(rtracklayer)`

`load("human.Rdata")`

`human`

> `GRanges with 852534 ranges and 11 metadata columns:`
> `                    seqnames                 ranges strand   |         source     type     score     phase`

> `                       <Rle>              <IRanges>  <Rle>   |       <factor> <factor> <numeric> <integer>`

> `       [1] HG104_HG975_PATCH [144766623, 144766712]      +   | protein_coding     exon      <NA>      <NA>`

> `       [2] HG104_HG975_PATCH [144772227, 144772293]      +   | protein_coding     exon      <NA>      <NA>`

> `       [3] HG104_HG975_PATCH [144773243, 144773369]      +   | protein_coding     exon      <NA>      <NA>`

> `...`

> `                   gene_id   transcript_id exon_number   gene_name   gene_biotype transcript_name         exon_id`

> `               <character>     <character>   <numeric> <character>    <character>     <character>     <character>`

> `       [1] ENSG00000261516 ENST00000564532           1      ZNF707 protein_coding      ZNF707-003 ENSE00002607083`

> `       [2] ENSG00000261516 ENST00000564532           2      ZNF707 protein_coding      ZNF707-003 ENSE00003182566`

> `       [3] ENSG00000261516 ENST00000564532           3      ZNF707 protein_coding      ZNF707-003 ENSE00003068724`

Can anyone tell what kind of object is `human`.


***


***


***

It is an object of the class GRanges and is very useful to save coordinates in genomic context.

How can we access to general information of this object?

`seqnames(human)`

`ranges(human)`

`strand(human)`

`mcols(human)`

The last function access to the metadata information, this information are descriptions of the elements in a GRange.

Manipulate them is very simple:


`table(mcols(human)$gene_biotype)`

> `       lincRNA          miRNA       misc_RNA        Mt_rRNA        Mt_tRNA `

> `         27478           3401           2187              2             22 `


> `    non_coding protein_coding           rRNA         snoRNA          snRNA `

> `            61         815138            566           1613           2066 `

There are many columns of annotation, we will use some of them. We can select them:

`mcols(human) = mcols(human)[,c("source","gene_id","gene_name","gene_biotype")]`

`mcols(human)`

> `DataFrame with 852534 rows and 4 columns`

> `               source         gene_id   gene_name   gene_biotype`

> `             <factor>     <character> <character>    <character>`

> `1      protein_coding ENSG00000261516      ZNF707 protein_coding`

> `2      protein_coding ENSG00000261516      ZNF707 protein_coding`

> `3      protein_coding ENSG00000261516      ZNF707 protein_coding`

> `...`

### Exercises:

How do you get just the "snRNA" annotations?

And What about just the annotations in the "-" strand?


## Annotation of mapped sequeces

We already have the annotation data. Now, we have to get the positions of mapped reads in reference with a genome, e.g. mapped reads in BAM file. Let's use a small bam file called: [human_mapped_small.bam](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/human_mapped_small.bam)

The package Rsamtools, will help us to import the data from SAM/BAM files. To avoid the importation of all the information from the BAM file, we are going to select those we want. Finally, we are going to keep them in a GRanges object; in order to do it we have to use the name of the chromosome (contig, fragment, scaffold or any other reference sequence), the strand, the position and the length of the mapped sequences.

`library(Rsamtools)`

`what = c("rname", "strand", "pos", "qwidth")`

`param = ScanBamParam(what=what)`

`bam = scanBam("human_mapped_small.bam", param=param)`

`class(bam)`

`lapply(bam, names)`

> `[1] "list"`

> `[[1]]`

> `[1] "rname"  "strand" "pos"    "qwidth"`

The function `scanBam` gives a very rudimentary but flexible way to read data froma a BAM file. The outcome is a list of list, because the function allows to extract certain ranges (first level of the list), also certain fields (second level of the list, this time we specified them).

We can construct a GRanges of these data. 


    mapGR = GRanges(

    seqnames = bam[[1]]$rname,   ####We access to the first element and extact the field "rname"`

    ranges   = IRanges(start=bam[[1]]$pos, width=bam[[1]]$qwidth), #Make ranges based in BAM coordinates.`

    strand   = bam[[1]]$strand    ###The associated strand.`

    )

`mapGR`

> `GRanges with 7877511 ranges and 0 metadata columns:`

> `              seqnames                 ranges strand`

> `                 <Rle>              <IRanges>  <Rle>`

> `        [1]          5 [148808541, 148808560]      +`

> `        [2]          5 [148808541, 148808562]      +`

> `        [3]          9 [139565105, 139565126]      +`

> `        ...        ...                    ...    ...`

> `  [7877509]          6 [ 72086706,  72086729]      -`

> `  [7877510]          3 [ 52302352,  52302374]      -`

> `  [7877511]          X [151128148, 151128171]      -`

> `  ---`

> `  seqlengths:`

> `            1         10         11         12         13 ...`

> `           NA         NA         NA         NA         NA ...`

With the function `countOverlaps` we can find how many sequences mapped are overlapped with each one of the annotations. We can save the result directly in a new columns in metadata:


WARNING. Even thoug we are not considering the fact that many ranges are part of other ranges, we could count short read in more than one range.


`mcols(human)$counts = countOverlaps(human, mapGR)`

`mcols(human)`

> `DataFrame with 852534 rows and 5 columns`

> `               source         gene_id   gene_name   gene_biotype    counts`

> `             <factor>     <character> <character>    <character> <integer>`

> `1      protein_coding ENSG00000261516      ZNF707 protein_coding         0`

> `2      protein_coding ENSG00000261516      ZNF707 protein_coding         0`

> `3      protein_coding ENSG00000261516      ZNF707 protein_coding         0`

> `...`

If a `warnings()` appear, it will be regarding that not all the names ms matches with the chromosomes in the object that we are comparing. This is pretty normal, because not all the sequences align or map to the chromosomes or all the annotations used.

Finally, we can add different values in the most convenient fashion. In this case it might be of the kind gene or by individual gene.


`typeCounts = aggregate(mcols(human)$counts, by=list("biotype"=mcols(human)$gene_biotype), sum)`

`typeCounts`

> `          biotype       x`

> `1         lincRNA 1117980`

> `2           miRNA 6522639`

> `3        misc_RNA   11385`

> `4         Mt_rRNA   13617`

> `5         Mt_tRNA   18651`

> `6      non_coding     177`

> `7  protein_coding 1053202`

> `8            rRNA   47733`

> `9          snoRNA   46574`

> `10          snRNA    2061`

`geneCounts = aggregate(mcols(human)$counts, by=list("id"=mcols(human)$gene_name), sum)`

`head(geneCounts)`

> `         id  x`

> `1 100507229  0`

> `2 100652820  0`

> `3   5S_rRNA  1`

> `4    61E3.4  4`

> `5       7SK 80`

> `6 A-575C2.4  1`

The counts associated to genes could be used directly in a differential expression analysis. Also we can visualize the distribution of the analyses short reads among the different biotypes.

`minCount = 40000`

`typeCountsHigh = typeCounts[typeCounts$x > minCount,]`

`typeCountsHigh = typeCountsHigh[order(typeCountsHigh$x),]`

    typeCountsHigh = rbind(data.frame("biotype"="other",

    "x"=sum(typeCounts$x[typeCounts$x <= minCount])),

    typeCountsHigh)


`pie(typeCountsHigh$x, labels=typeCountsHigh$biotype, col=rev(rainbow(nrow(typeCountsHigh))), main="Number of aligned reads per biotype")`

                    
 