# Friday

## Gene Differential Expression Analysis from RNA-Seq Data

In this practice we are going to analyse an experiment of RNA-Seq. We will use a package called edgeR from Bioconductor.

This package contains a method called Generalized linear models ([GLMs](http://en.wikipedia.org/wiki/Generalized_linear_model)).  This method specify the probability distributions according to the mean-variance relationship.

This method can takes care of multiple factors by fitting the GLMs with a design matrix.

To start to work please click, and go to dropbox and download the [table] (https://www.dropbox.com/s/1rbn89i0o2i8q7i/GeneCountsToDiffExpr.txt?dl=0) and save it in your current working directory.

`library("edgeR")`

First, we have to take a look to know what we have.

`Counts=read.table("GeneCountsToDiffExpr.txt")`

`dim(Counts)`

`colSums(cpm(Counts))`

`Counts= Counts[rowSums(cpm(Counts) >= 5) >= 2,]`

`colnames(Counts)`

The column names are standardized and well described. It has the condition or treatment, the sample time and after the `.` is the replicate.

In a real life analysis we already know the structure of the experiment and the data. Previously I mentioned that we need a design matrix. Well, to construct a design matrix we have to specify the design.
In order to do it we will contruct a target where we can visualize the summary of samples.

First the replicates

`targets<-cbind(c(rep(1,6),rep(2,6)))`

Then the conditions

`targets<-cbind(targets,cbind(rep(c("Dark",rep("BLP",5)),2)))`

The times of collection

`targets<-as.data.frame(cbind(targets,cbind(rep(c("36h","30m","3h","6h","12h","24h"),2))))`

And the specification of columns

`colnames(targets)<-c("Sample","Treat","Time")`

`Group <- factor(paste(targets$Treat,targets$Time,sep="."))`

`design <- model.matrix(~0+Group)`

`colnames(design) <- levels(Group)`

In edgeR we work with a data class called DGEList:

`DGEDiff<- DGEList(counts=Counts,group=Group)`

`DGEDiff `

> `An object of class "DGEList"`

> `$counts`

> `       Dark36.1 BLP30min.1 BLP3hrs.1 BLP6hrs.1 BLP12hrs.1 BLP24hrs.1 Dark36.2 BLP30min.2 BLP3hrs.2 BLP6hrs.2 BLP12hrs.2 BLP24hrs.2`

> `180501        0          3         0         0          1          3        4          0         1         1          0          3`

> `54943         0          2         0         1          5          2        4          2         2         1          1          0`

> `178083        2         34        35        34         42         33       41         36        26        21         11         34`

> `54991         0          3         0         1          1          1        1          1         1         2          2          0`

> `303132        0          0         0         2          1          1        2          1         2         1          0          2`

> `9995 more rows ...`

> `$samples`

> `              group lib.size norm.factors`

> `Dark36.1   Dark.36h   687759            1`

> `BLP30min.1  BLP.30m  4903974            1`

> `BLP3hrs.1    BLP.3h  3695410            1`

> `BLP6hrs.1    BLP.6h  5222644            1`

> `BLP12hrs.1  BLP.12h  5122495            1`

> `7 more rows ...`

Now that we have the 

`plotMDS(DGEDiff,top = 500)`

![](https://cloud.githubusercontent.com/assets/6867095/7660824/6675780e-fb02-11e4-8ea7-6d357637f7fd.png)

We calculate the Normalizaton Factors.


`DGEDiff = calcNormFactors(DGEDiff)`

The common dispersion.

`DGEDiff <- estimateGLMCommonDisp(DGEDiff,design)`

The common dispersion of genes among samples that depends on the abundance.

`DGEDiff <- estimateGLMTrendedDisp(DGEDiff,design)`

The dispersion of each gene.

`DGEDiff <- estimateGLMTagwiseDisp(DGEDiff,design)`

Once the data has everything to fit the GLM.

`plotBCV(DGEDiff)`

![](https://cloud.githubusercontent.com/assets/6867095/7660821/650a25aa-fb02-11e4-8171-c3de04b76e20.png)

`fit <- glmFit(DGEDiff,design)`

`names(DGEDiff)`

> ` [1] "counts"             "samples"            "AveLogCPM"          "common.dispersion"  "trended.dispersion" "trend.method"       "bin.dispersion"     "bin.AveLogCPM"     `

> ` [9] "prior.df"           "span"               "tagwise.dispersion"`

GLM uses contrasts to know the comparisons to make. This is a substractive model to represent the comparisons.

    mDGEDiff.contrasts <- makeContrasts(

    BLPvsDark.30m = BLP.30m-Dark.36h,

    BLPvsDark.3h = BLP.3h-Dark.36h,

    BLPvsDark.6h = BLP.6h-Dark.36h,

    BLPvsDark.12h = BLP.12h-Dark.36h,

    BLPvsDark.24h = BLP.24h-Dark.36h,
  
    levels=design)


Now the real analysis

`contrasts=mDGEDiff.contrasts`

`fitted=fit`

`cutoffFDR=0.01`

`cutoffLFC=0`



`WholeDgeGenes<-NULL;topTab<-NULL;dgeGenes<-NULL;lrt<-NULL`

    for(i in 1:ncol(mDGEDiff.contrasts))
    {
    
      lrt <- glmLRT(fit, contrast=mDGEDiff.contrasts[,colnames(mDGEDiff.contrasts)[i]]) # This is the Diff. Expr. Analysis.

      topTab=topTags(lrt, n=Inf)$table # We take 

      # dgeGenes = rownames(topTab)[topTab$FDR < cutoffFDR & abs (topTab$logFC)>cutoffLFC] 
  
      ####Joining whole genes differentialDGEDiff expressed.
    
      WholeDgeGenes = append(WholeDgeGenes,rownames(topTab)[topTab$FDR < cutoffFDR & abs (topTab$logFC)>cutoffLFC]  )
    }

We got the total number of Diff. Expr. Genes.

`UniqueDEG<-unique(WholeDgeGenes)`

Let's put all the DIff. Exp Genes in a table to manipulate.

`DEGMatrixLFC<-matrix(0,length(UniqueDEG),ncol(mDGEDiff.contrasts))`

`colnames(DEGMatrixLFC)<-colnames(mDGEDiff.contrasts)`

`rownames(DEGMatrixLFC)<-UniqueDEG`
  
`DEGMatrixFDR<-matrix(0,length(UniqueDEG),ncol(mDGEDiff.contrasts))`

`colnames(DEGMatrixFDR)<-colnames(mDGEDiff.contrasts)`

`rownames(DEGMatrixFDR)<-UniqueDEG`
  
Now we repeat the procees, but we are going to save the information in a data.frame that contains just Diff. Expr. Genes among samples.

`WholeDgeGenes<-NULL;topTab<-NULL;dgeGenes<-NULL;lrt<-NULL`

    for(i in 1:ncol(mDGEDiff.contrasts))
  
    {
    
      lrt <- glmLRT(fit, contrast=mDGEDiff.contrasts[,colnames(mDGEDiff.contrasts)[i]])
    
      topTab=topTags(lrt, n=Inf)$table
   
      DEGMatrixLFC[,colnames(mDGEDiff.contrasts)[i]]<-topTab[UniqueDEG,]$logFC
   
      DEGMatrixFDR[,colnames(mDGEDiff.contrasts)[i]]<-topTab[UniqueDEG,]$FDR

     }

Now we are going to separate the activated and repressed genes.

`DEGListPos<-as.list(colnames(DEGMatrixFDR))`

`DEGListPosTimeLapse<-NULL`

`DEGPosGenes<-NULL`

`DEGListNegTimeLapse<-as.list(colnames(DEGMatrixLFC))`

`DEGNegGenes<-NULL`

We will select a LFC bigger than one. (2 fold)

    for(i in 1:ncol(DEGMatrixFDR))

    {

    DEGListPosTimeLapse[[i]]<-rownames(DEGMatrixFDR)[which(DEGMatrixLFC[,i] > 1 & DEGMatrixFDR[,i] < .01)]

    DEGPosGenes<-append(DEGPosGenes,DEGListPosTimeLapse[[i]])
  
    DEGListNegTimeLapse[[i]]<-rownames(DEGMatrixLFC)[which(DEGMatrixLFC[,i]< -1 & DEGMatrixLFC[,i] < .01)]

    DEGNegGenes<-append(DEGNegGenes,DEGListNegTimeLapse[[i]])

    }


`names(DEGListPosTimeLapse)<-colnames(DEGMatrixLFC)`

`names(DEGListNegTimeLapse)<-colnames(DEGMatrixLFC)`

Let's count the number of genes repressed and activated in all samples.

`GenesUpReg=unlist(lapply(DEGListPosTimeLapse,length))`

`GenesDwnReg=unlist(lapply(DEGListNegTimeLapse,length))`

And plot it!

`plot(x=rep(1:5,2),y=c(GenesUpReg,GenesDwnReg),col=c(rep(4,5),rep(2,5)),pch=19)`


![](https://cloud.githubusercontent.com/assets/6867095/7661300/42c907b4-fb06-11e4-8dae-4a795550fe57.png)