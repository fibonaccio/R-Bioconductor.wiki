Starting with R

R can run via Shell in Unix and Unix-like systems and in R 

[RStudio](http://www.rstudio.com/) as a interface to work on R

***

When opening RDesktop it might look like this. It doesn't matter the Operative System used.

![](https://cloud.githubusercontent.com/assets/6867095/7532044/1a0dd682-f517-11e4-95de-62248630378b.png)

You can work by termianl in the lower panel or with an R script in the upper panel.
 
During this course you can copy and paste the code on the Script.

As is common we have to say hello world.

`print("Hello world")`

> `[1] "Hello world"`

To get help in R of any function, we have to writte "?" before the name of the function. 

`?print`

Depending on the operative system the information could be displayed in the same or other window.

So far we don't want to quit our session but to finish is necessary to write.

`q()`

or

`quit()`

When variables have been generated R always asks if you want to "Save workspace image?", this allows to save the data generated, this time we will say no.

Open RStudio again and let's start to do some basic mathematical operation and asignation.

R is among other thins a calculator. So, when needed is possible to do some basic operations:

`1+1+2+3+5+8`

> `[1] 20`

Feel free to try others... 

`8-13`

`13*21`

`34*34`

`55/34 * sqrt(89)` 

To keep one of these results, we have to assign it to an "object", Variables are for commands and functions (this could be considered technical). 

We can name it as we want, but the name cannot start with a number. To do so we can use the symbol = (but also can be used <-).

`x = 2+1`

This one is not displayed because is saved in x.

`Other_number = 55/34 * sqrt(89)`

To see the content of this objects just type the name:

`Other_number`

> `[1] 15.26085`

You can use this object whenever you want during the session. 

You can do operations directly on the object

`Other_number*2`

> `[1] 30.5217`

To erase object use the command.

`rm(Other_number)`

To create object with more than one element is necessary to use c()


`Sold= c(1,1,2,3,5,8,13)`

To see the numbers... you know what to do.

`Sold`

> `[1] 39 36 10  8  1  1 88`

One of the main advantages of R is the recursive method to do operations on certain class of objects. For instance we can make an operation on the object multiple times with one single operation.

`Sold+ 5`

`Sold* 1.3`

Beside functions, we can use R with functions. A function is a word followed by parenthesis. They must be open and closed or R will not detect when the function finishes or when the arguments are already typed.

Let's try some functions.

`sum(Sold)`

`mean(Sold)`

`max(Sold)`

`min(Sold)`

`ranges(Sold)`

`unique(Sold)`

Functions have arguments that have to be filled. If they are put in order, R will take it in the order showed in the help, in case of selecting a specific one it has to be named and assigned.

`sort(Sold,decreasing=TRUE)`

What are those functions doing?

There is something intuitive with these functions, isn't it? 

If you don't know the name of the function you can search for part of it with ??

`??nique`

What is the function for "standar deviation"?

# Object and vectors

So far we have used just numeric values. However, in R is easier to used other kind of data such as text which is denoted by "quotes". Also, we can save it in an object.

`Fruits=c("apple","banana","watermelon","pineapple","lemon","strawberry","orange")`

**Remember. A vector has to be done with c() and each element reparated by , **

Sometimes, values are associated with features or names. To assign names there is a function called names().

`names(Sold)= Fruits`

Do you notice something different when observed the object Number.

Yes, they are named with it's respective position. This is part of the natural recursivity of R.

The object Sold is a vector. The vector has multiple elements with a given position. The first position starts with `[1]` some other programming languages start with `[0]`

When we want to access to the first position of the vector we just type:

`Sold[1]`

> `apple`

> `    1`

What is the fifth element?               Please do not mention love. 

Multiple series of elements can be obtained at the same time. To do that, we need to indicate the positions of elements required. Remember, multiple numbers are used as a vector so we always have to use c().

Type:

`Sold[c(1,5)]`

> `apple lemon`

> `    1     1`

What if we don't want to include but exclude some elements? Any ideas?

Don't scroll ¬¬   


`Sold[-c(1,5)]`

> `banana watermelon  pineapple strawberry     orange`

> `     1          2          3          8         13` 


Exercise:

What is the mean of sold fruits with out counting strwaberries?

Put out the watermelons, sort the new data and keep it in a new object. (If feel lucky use nested functions)

### Relational operators

Sometimes we want to know features from the numbers, such as, The number of sharks with a length bigger than 2 meters. This kind of questions can be answered by relational operators (greater than, less than, equal to, etc).

Whit the object Sold. What fruits were sold more than 3 times?

`Sold`

`Sold > 10`

>`      apple     banana watermelon  pineapple      lemon strawberry     orange` 

>`          1          1          2          3          5          8         13`

>`      apple     banana watermelon  pineapple      lemon strawberry     orange`

>`      FALSE      FALSE      FALSE      FALSE       TRUE       TRUE       TRUE`

We also can ask which of the are less tha, greater than or equal to a certain value:

`Sold < 10`

`Sold == 5 #We used "==" to avoid the assignation of 5 in the object 5`


> `     apple     banana watermelon  pineapple      lemon strawberry     orange`

> `      TRUE       TRUE       TRUE       TRUE       TRUE       TRUE      FALSE`


>`      apple     banana watermelon  pineapple      lemon strawberry     orange` 

>`      FALSE      FALSE      FALSE      FALSE       TRUE      FALSE      FALSE`

All this comparisons returned values of TRUE/FALSE, usually called logical vectors, also we can think of them of as values of 1/0 respectively. A vector of logical values can be very usefull:


`sum(Sold > 3)`

`Sold [Sold > 3]`


Exercises:

What's going on the last instructions?

How do you get the fruit that were sold upper the average of all fruits?


### Let's do some graphs!

R is very popular for the cality and variety of figures that it can generate. Once the data are in an object, is sort of simple to make figures with them. For example, we can graph the sold fruits:

`plot(Sold)`


And you will see something like this:

![](https://cloud.githubusercontent.com/assets/6867095/7541920/bc96c96c-f56d-11e4-8fe5-a53e16b0ae24.png)

Or we can use other figures just typing:

`barplot(Sold)`

`pie(Sold)`

`hist(Sold)`

All these functions have their own help, you can access to it using ? symbol before the function `?hist`. There is a great variety of information about the arguments and parameters to make more detailed graphics using `?par`. Takes a bit of time to get used to them. By now let's do an example with some complexity.



`hist(Sold, col="skyblue", main="Blue Histogram", ylab="Sold Fruits")`

![](https://cloud.githubusercontent.com/assets/6867095/7544792/35ab2ae8-f585-11e4-9949-eab8addc92b1.png)


There are different ways to save images. We can do it in PDF typing:


`pdf("histogram.pdf")`

`hist(Sold, col="skyblue", main="Blue Histogram", ylab="Sold Fruits")`

`dev.off()`

The function `pdf()` creates a file "histogram.pdf" and all the graph instruction will be keep in the file. The outcome will not be displayed. To close the file and indicate that we already have finished the graph we use the function `dev.off()`.

### Reading files and tables manipulation.

In general, we don't want to edit tables by hand in R. If we already have values in a text file, we can import them in R easily. For this exercise, download the [file](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/num.txt) using right click and selecte "Save as". Please save it in the current working directory. This information can be obtained using the fucntion `getwd()`.


Para esto pueden ser útiles las siguientes funciones, para saber cuál es el directorio de trabajo de nuestra sesión de R y para listar los archivos que se encuentran ahí:

`getwd()`

`list.files()`


Do you se the file "num.txt" in this list?

Let's assume we don't care about the content of the file and we will use the function `scan()`;
Para importar el contenido de un archivo vamos a usar la función `scan()`:

`num = scan("num.txt")`

> `num`

> `[1] 252 141 165 174 192 225 176 191 229 170 125 229 176 190 189 ...`

Try some of the functions used previously...


To finish this session, we are goint to use a more realistic example. In the file [tab.txt](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/tab.txt) there is a table with 50 genes (each row) in 3 conditions (columns). Save this file in the current working directory.

If the file is the correct format (same number of columns in each raw) we can read it using the function `read.table()`

`tab = read.table("tab.txt")`

`tab`


>`        cond1 cond2 cond3`

>` gene1    252   233   182`

>` gene2    141   179   216`

>` gene3    165   195   175`

>` gene4    174   190   188`

>` gene5    192   231   194`

>` gene6    225   142   197`

>` ...                     `

There is a simple way to see this data using `boxplot()`, this shows the distribution of the numeric values in each column of the table:

`boxplot(tab, col=c("red","green","blue"))`

![](https://cloud.githubusercontent.com/assets/6867095/7545969/75ef04b8-f58e-11e4-9e4f-c9708a88f51b.png)

We have seen that using `[]` we can select or restrict the elements of the vector. We can do the same things with tables, nonentheless a table is two dimensional. In this case, brackets must be separated by a ",". 

Find out what happens when selecting certain elements before and after the comma.


`tab[c(1,6,10), c(1,3)]`

>`        cond1 cond3`

>` gene1    252   182`

>` gene6    225   197`

>` gene10   170   192`

Podemos también especificar índices en sólo una de las dimensiones:

tab[c(1,6,10), ]

tab[, c(1,3)]           # OJO, no se les olvide poner la primera coma``