### Tuesday

This day we are going to work with control structures and different type of data.

Please download [the table](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/expr.txt) where data of expression is present.

Those are the expression values for 10,000 genes between two conditions (wt and ko) each one with three replicates.

This time we are going to analyze the data in a more manual way. 

Do you remember how to import a table? (Remember to keep it in the current working directory)


`expr = read.table("expr.txt")`

`head(expr)`

`dim(expr)`

> `              ko1  ko2   ko3   wt1   wt2  wt3`

> `1416660_at   9.33 9.35 10.65 10.96 10.69 9.16`

> `1422075_at   2.86 2.92  3.78  4.56  4.58 2.81`

> `1439154_at   7.08 7.01  8.21  8.86  8.68 7.17`

> `1457741_at   2.75 2.78  3.90  4.60  4.24 2.70`

> `1455205_a_at 7.59 7.70  9.00  9.35  9.16 7.57`

> `1451253_at   5.24 5.46  6.82  7.49  7.40 5.71`

>` [1] 10000     6`

What we have to know about the data is that they are different genes, they were measured in three samples from the genotype "ko" and three more in the genotype "wt". We have to assume that most of the genes don't have to change between samples and genotype. However, there must be certain genes that have changes, probably some of them will increase their expression values and other decrease.

Let's take a look. 

How do we start? Remember, WE HAVE TO TAKE A LOOK on the data to make an inference. This table is too big to study it with a simple peek, instead we are going to make a graph. For this boxplot it's good!

`boxplot(expr, col=rainbow(6), main="boxplot, raw data")`

![](https://cloud.githubusercontent.com/assets/6867095/7572491/67c9a478-f7d3-11e4-907d-ffe2b5ae348f.png)

Do they look good? Did we expect that graph? Remember that we assumed there were no changes.

Probably is not clear enough when using a boxplot, for those familiarized with histograms... How can we represent this data with histograms?

Histograms are made to look distributions, so we have to specify the data:

`hist(expr[,1], breaks=50, main=1, col="skyblue", xlab="gene expression")`

What are we selecting? Yes, the first column.

![](https://cloud.githubusercontent.com/assets/6867095/7572579/0eedd26a-f7d4-11e4-8e80-edfad66252e5.png)

The histogram has more details than a boxplot, but we have 6 columns... How do we see all of them?

So, at this moment we are goint to introduce in a simple way Controls Structures in R, this time is the structure for. It is used in a very simple way.


`for (i in 1:5) {`

`   print(i)`

`}`


(The symbol `:` create a sequence of numbers from 1 to 5 increasing 1 by 1.)

> `[1] 1`

> `[1] 2`

> `[1] 3`

> `[1] 4`

> `[1] 5`

Let's go back to the data. How many histograms do we need? If you don't know the dimension you can use `dim()` and `nrow()` and `ncol()`. This time we have 6 columns.

`ncol(expr)`

>` [1] 6`

This time we are going to nest the outcome of a function in other structure to produce 6 histograms.

`for (i in 1:ncol(expr)) {`

`   hist(expr[,i], breaks=50, main=i, col="skyblue", xlab="gene expression")`

`}`

If you do this, the "for" cycle will generate each plot one after other, but we cannot watch them together. With R we can control the number of graphs produced in a page. Imagine that the page can be divided in a table with different number of cells but this time they are going to be filled with images not values.  To do so, we have to specify the number of rows and columns.

So if we want to show the same result as the default we have to use `mfrow=c(1,1)` but we don't want that; we want six images. The instruction `par()` opens a new graph display with the parameter given. When plotted a figure it will be filled in each position of the big image.

`par(mfrow = c(2,3))`

Now we have to run again the cycle and... voila!

`for (i in 1:ncol(expr)) {`

`   hist(expr[,i], breaks=50, main=i, col="skyblue", xlab="gene expression")`

`}`

![](https://cloud.githubusercontent.com/assets/6867095/7572856/1fd50344-f7d6-11e4-9102-77a86c2c0b72.png)

Do you find this picture difficult to understand?

Is boxplot a better way to explore the data?

What I want to stress is the idea of that data representation must be taken carefully and the graphs must be shown in the best fashion.

We already know how to see this data... but can we work with it?

We have to normalize the data.

So far we have observed that they have a very similar distribution. Let's assume they have the same distribution with some skewed data.

This time to normalize we are going to use median value. How can we do it? Let's use a for.

`exprNorm = expr     # Let's save a copy. (When using "#" you can comment a line)`

`for (i in 1:ncol(exprNorm)) {`

`   exprNorm[,i] = exprNorm[,i] - median(exprNorm[,i])`

`}`

How do we know if it worked? Easy, an image!


`par(mfrow=c(1,2))`

`boxplot(expr, col=rainbow(6), main="Raw data")`

`boxplot(exprNorm, col=rainbow(6), main="Normalized data")`

![](https://cloud.githubusercontent.com/assets/6867095/7581147/237bd794-f834-11e4-97a0-81307ff8b37f.png)

### Compare values between conditions

So far we are satisfied how the data is shown. Let's make a comparative analysis. This experiment is very simple, because we have just two conditions. In this case what we want to know is: 
Differentially expressed genes (BE CAREFUL, THERE ARE MULTIPLE WAYS TO GET DIFFERENTIALLY EXPRESSED GENES) between genes of "ko" conditions and "wt", this time we will used the average value as the value to test.

How can we do it? (This is part of thinking before doing).

First, take a look again to the data.

`head(exprNorm)`

1. We have to calculate the average expression in "ko" samples and in "wt" for each gene.

2. Compare the average value of each gene between "ko" and "wt".

To get the average values of each condition for each gene we can do a `for()` again. This is what we would do usually with any other language. We will do it  with part of the data just to make a proof of principle:

We will change the table, which is a `data.frame` to a matrix using the function `as.matrix`. We can change multiple kind of objects using the function `as.XXX()`

`mini = as.matrix(head(exprNorm, 3))`

`mini`

`rownames(mini)    # rownames nos regresa los nombres de los renglones`

`for (i in rownames(mini)) { `

`   koMean = mean(mini[i,1:3])`

`   wtMean = mean(mini[i,4:6])`
   
`   print("#############")`

`   print(i)`

`   print(koMean)`

`   print(wtMean)`

`}`

> `             ko1   ko2   ko3   wt1   wt2   wt3`

> `1416660_at  5.56  5.57  5.67  5.41  5.19  5.43`

> `1422075_at -0.91 -0.86 -1.20 -0.99 -0.92 -0.92`

> `1439154_at  3.31  3.23  3.23  3.31  3.18  3.44`


> `[1] "1416660_at" "1422075_at" "1439154_at"`

> `[1] "#############"`

> ` [1] "1416660_at"`

> `[1] 5.6`

> `[1] 5.343333`

> `[1] "#############"`

> `[1] "1422075_at"`

> `[1] -0.99`

> `[1] -0.9433333`

> `[1] "#############"`

> `[1] "1439154_at"`

> `[1] 3.256667`

> `[1] 3.31`

As is commonly used a `for()` could be "easy" to use but, the result could be difficult to assign to values, and is not so efficient.

To do this processes more efficiently, in R exist some functions with related to `apply()` that allow us to "apply" a function on many elements in one step. In this specific case we can do it this way (feel free to use `?apply` to know more parameters):


`apply(mini[,1:3], 1, mean)`

`apply(mini[,4:6], 1, mean)`


> `1416660_at 1422075_at 1439154_at `

> `  5.600000  -0.990000   3.256667 `

>`  1416660_at 1422075_at 1439154_at `

>`  5.3433333 -0.9433333  3.3100000 `

We can observe that `apply()` need 3 arguments:

1. A table

2. Which dimension (1=rows, 2=columns)

3.The function to `apply `in the data.

Now feel powerful. From this moment you will not have to copy + paste in a calculator all the information generated in your projects. As simple as a single line!


### Exercises
Use apply, to get the average expression by condition, not by gene (6 conditions).

For all the genes, get a vector that contains the difference between the average value of "ko" and "wt". Create a histogram.

It might look like this:

![](https://cloud.githubusercontent.com/assets/6867095/7581728/53499e32-f83b-11e4-9e6a-d5e1090567c7.png)


Is this distribution expected? How do we see the result if we use the raw expression data before normalization? We just have to change `exprNorm` by `expr` and repeat the process.

`exprKo = exprNorm[,1:3]`

`exprWt = exprNorm[,4:6]`

`koMean = apply(exprKo, 1, mean)`

`wtMean = apply(exprWt, 1, mean)`

`diffMean = koMean - wtMean`

`hist(diffMean, breaks=50, col="skyblue", main="Diferencias entre KO y WT", xlab="")`

So far we have observed the differences, but Are they "significative"?

Let's discuss.

One of the main goals in expression analyses are the changes associated with gene expression. However greater changes is not synonym of a more trustable change. We have to consider the variation of values within samples of the same condition. For this have been developed different statistical methodologies or test.

What we want to get from a statistical test is to know if the data occured by chance (null hypothesis). If we found that the probability to get the difference by chance is to small we will reject the null hypothesis, hence we accept the alternative hypothesis(the differences are real). Today we are going to use a T test or t-Student.


### T-test

Many of you have heard about T-test, or even some of you have used it. This test allows to compare two samples and decide if their mean values are equal or not. This is clearly what we want to do when comparing expression values of genes. As all the statistical test we have to assume certain features of the data, this time is that they have a normal distribution. T-test have been used in microarray data.

Let's see how to use it in R. We are going to work first with `mini` table previously made:

`mini[1,1:3]`

`mini[1,4:6]`

`t.test(mini[1,1:3], mini[1,4:6])`

> ` ko1  ko2  ko3 `

> `5.56 5.57 5.67 `

> ` wt1  wt2  wt3 `

> `5.41 5.19 5.43 `



> `   Welch Two Sample t-test`

> `data:  mini[1, 1:3] and mini[1, 4:6]`

> `t = 3.0366, df = 2.8, p-value = 0.06124`

> `alternative hypothesis: true difference in means is not equal to 0`

> `95 percent confidence interval:`

> ` -0.02354655  0.53687988`

> `sample estimates:`

> `mean of x mean of y `

> ` 5.600000  5.343333 `

The outcome has a lot of information. To know what information have the outcome we can save the result in an object and ask for `names()` associated with the object.

`res = t.test(mini[1,1:3], mini[1,4:6])`

`names(res)`

> `[1] "statistic"   "parameter"   "p.value"     "conf.int"   `

> `[5] "estimate"    "null.value"  "alternative" "method"     `

> `[9] "data.name" `


`res$p.value`

> `[1] 0.06123795`

We can see that it gives a p-value of 0.06 for the null hypothesis. This means that the probability to get this difference by chance is .06. Have the expression changed? Really?

Let's continue. We decided to evaluate all the genes and not only the first one. How can we do it? (Use `mini ` matix).
 
With a `for()` cycle?

`mini`

`for (i in rownames(mini)) {`

`   t = t.test(mini[i,1:3], mini[i,4:6])`

`   print(i)`

`   print(t$p.value)  #Just print the 't' value `

`}`

> `[1] "1416660_at"`

> `[1] 0.06123795`

> `[1] "1422075_at"`

> `[1] 0.7057916`

> `[1] "1439154_at"`

> `[1] 0.5597596`

This time we are going avoid using `apply()`. It not always so easy to implement.  We are going to use a `for()`

`exprNorm$p.value = 1 #By recursivity, the table will be filled with 1 in a new column called p.value`

`for (i in rownames(exprNorm)) {`

`   exprNorm[i,"p.value"] = t.test(exprNorm[i,1:3], exprNorm[i,4:6])$p.value`

`}`


`head(exprNorm)`

> `               ko1   ko2   ko3   wt1   wt2   wt3    p.value`

> `1416660_at    5.56  5.57  5.67  5.41  5.19  5.43 0.06123795`

> `1422075_at   -0.91 -0.86 -1.20 -0.99 -0.92 -0.92 0.70579158`

> `1439154_at    3.31  3.23  3.23  3.31  3.18  3.44 0.55975963`

> `1457741_at   -1.02 -1.00 -1.08 -0.95 -1.26 -1.03 0.66980209`

> `1455205_a_at  3.82  3.92  4.02  3.80  3.66  3.84 0.12602410`

> `1451253_at    1.47  1.68  1.84  1.94  1.90  1.98 0.11703935`

Or we can save just the p-valued with the name of the genes:

`pvals = exprNorm$p.value`

`names(pvals) = rownames(exprNorm)`

`head(pvals)`

> `  1416660_at   1422075_at   1439154_at   1457741_at 1455205_a_at   1451253_at `

> `  0.06123795   0.70579158   0.55975963   0.66980209   0.12602410   0.11703935 `

Ejercicios:
Cómo obtienen los pvals más chicos? y los más grandes?
Cuántos pvals son menores a un umbral, por ejemplo 0.05 o 0.001?
Cómo interpretan este resultado? Creen que hay algun problema con el análisis hasta ahora?

### Simulations and random data in R

To understand better the shown analysis, it could be easier to do an experiment. What if we use a table of rando values instead of real expression data?

R has a lot of function to work with with this. By now we are goin to use one of the most simple. This will generate random values in a normal distribution. Feel free to consul `?rnorm`


`rnorm(5)    # By default, mean=0, sd=1)`

`rnorm(5, mean=10, sd=2)`

> `[1]  0.3545978 -1.9661450  0.9344630 -0.3965833  1.2821925`

> `[1]  9.901565 11.506199 12.854603 10.874258  9.215825`

Now lets make a table of random expresion with the same number of elements (10,000):

`randExpr = expr`

`for (i in 1:ncol(randExpr)) {`

`   randExpr[,i] = rnorm(nrow(randExpr), mean=5, sd=1)`

`}`

`boxplot(randExpr, col=rainbow(ncol(randExpr)), main="Random expression")`

![](https://cloud.githubusercontent.com/assets/6867095/7582423/322ce450-f842-11e4-8a34-8e44ccf12335.png)

They are too symetric, but thats what we wanted. Now we are going to repeat the exercise to get p.values from these random values saved in `randExpr`.

`randExpr$p.value = 1`

`for (i in rownames(randExpr)) {`

`   randExpr[i,"p.value"] = t.test(randExpr[i,1:3], randExpr[i,4:6])$p.value`

`}`

`randPvals = randExpr$p.value`

`names(randPvals) = rownames(randExpr)`

`head(randPvals)`

> `  1416660_at   1422075_at   1439154_at   1457741_at 1455205_a_at   1451253_at `

> `  0.19576006   0.72234192   0.07783196   0.68217867   0.47030825   0.39960256 `

Exercises:

Explore the p-values generated. Make a histogram and compare the `randPvals `with the `pvals`.

How many randPvals are under 0.01, 0.05, 0.001?

Explain why you found different number of differentially expressed genes between `randPvals `and `pvals`.