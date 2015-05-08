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

`Other_number`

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

There is something intuitive with these functions right? 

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

> `1`

What is the fifht element?               Please do not mention love. 



Se puede también obtener una serie de elementos del vector a la vez. Para ello, necesitamos indicarle a R todos los "índices" o posiciones de los elementos que queremos. Y recuerden, cuando queremos usar en R una serie de números (en este caso los índices) necesitamos usar c() para combinarlos. Con todo esto tenemos que:

edades[c(1,5)]
Homero Maggie 
    39      1 
Por último, podemos usar índices negativos para indicarle a R que queremos quitar temporalmente ciertos elementos de un vector:

edades[-c(1,5)]
   Marge     Bart     Lisa Snowball  Abraham 
      36       10        8        1       88 
Ejercicios:

Cuál es el promedio de las edades, sin contar el de Maggie?
Quiten a Snowball del vector, ordénenlo y guárdenlo como un nuevo objeto.

Operaciones relacionales

Muchas veces queremos "preguntarle" cosas a los números, como por ejemplo, qué genes tienen un valor de expresión mayor a un umbral. Este tipo de preguntas se contestan mediante operaciones relaciones (mayor que, menor que, igual a, etc). Con nuestro objeto de edades podemos ver esto. Quiénes tienen una edad mayor a 10?

edades

edades > 10
  Homero    Marge     Bart     Lisa   Maggie Snowball  Abraham 
      39       36       10        8        1        1       88 

  Homero    Marge     Bart     Lisa   Maggie Snowball  Abraham 
    TRUE     TRUE    FALSE    FALSE    FALSE    FALSE     TRUE 
Del mismo modo podemos preguntar cuales son menores que, mayores o iguales que, o iguales a, un valor:

edades < 10

edades >= 10

edades == 1    # OJO! Se usa doble signo de igual, para evitar que se asigne 1 a edades
  Homero    Marge     Bart     Lisa   Maggie Snowball  Abraham 
   FALSE    FALSE    FALSE     TRUE     TRUE     TRUE    FALSE 

  Homero    Marge     Bart     Lisa   Maggie Snowball  Abraham 
    TRUE     TRUE     TRUE    FALSE    FALSE    FALSE     TRUE 

  Homero    Marge     Bart     Lisa   Maggie Snowball  Abraham 
   FALSE    FALSE    FALSE    FALSE     TRUE     TRUE    FALSE 
En todos estos casos R nos regresa una serie de valores TRUE/FALSE, usualmente llamados valores lógicos. Un vector de valores lógicos puede resultar muy útil, como se verá en los siguientes ejemplos:

sum(edades > 10)

edades[edades > 10]
Ejercicios:

Qué hacen las últimas instrucciones?
Cómo obtienen aquellas edades que son mayores al promedio de todas las edades?

Graficando con R

R es bastante popular por la calidad y variedad de figuras que puede generar. Una vez que nuestros datos estan en un objeto en R, es relativamente sencillo hacer figuras con ellos. Por ejemplo, podemos simplemente graficar las edades:

plot(edades)
Verán algo así:


Otros tipos de figuras que pueden generar:

barplot(edades)

pie(edades)

hist(edades)

  
Todas estas funciones tienen su página de ayuda, accesible por ejemplo con ?hist. También existe una gran cantidad de información avanzada sobre los parámetros que podemos cambiar al graficar, en ?par. Toma tiempo acostumbrarse a todos ellos. Por ahora veamos un ejemplo de complejidad media:

hist(edades, col="skyblue", main="El Histograma Azul", ylab="Personas")

Hay muchas maneras de guardar estas imágenes. Por ejemplo, para guardar la última en un archivo PDF hacemos lo siguiente:

pdf("histograma.pdf")

hist(edades, col="skyblue", main="El Histograma Azul", ylab="Personas")

dev.off()
La función pdf() crea un archivo "histograma.pdf" y todas las instrucciones de graficación que hagamos de ahí en adelante se guardarán en este archivo (y no saldrán en pantalla). Para cerrar el archivo correctamente, tenemos que usar la función dev.off().


Leyendo archivos y manipulando tablas

Por lo general no queremos estar metiendo nuestros datos a mano en R. Si ya tenemos una serie de números en un archivo de texto, los podemos importar a R fácilmente. Para este ejercicio, bajen el archivo num.txt y guárdenlo en el directorio de trabao de R.

Para esto pueden ser útiles las siguientes funciones, para saber cuál es el directorio de trabajo de nuestra sesión de R y para listar los archivos que se encuentran ahí:

getwd()

list.files()
Si ven el archivo "num.txt" en esta lista?
Para importar el contenido de un archivo vamos a usar la función scan():

num = scan("num.txt")

num
 [1] 252 141 165 174 192 225 176 191 229 170 125 229 176 190 189 ...
Prueben algunas de las funciones que han venido usando sobre estos números

Ya para finalizar esta sesión vamos a usar un ejemplo un poco más realista. El archivo tab.txt contiene una tabla de valores de expresión para 50 genes (renglones) en 3 condiciones (columnas). Salven este archivo también en su directorio de trabajo.

Archivos que se encuentren correctamente formateados como tablas (el mismo número de columnas en cada renglón) los podemos leer directamente con read.table():

tab = read.table("tab.txt")

tab
       cond1 cond2 cond3
gene1    252   233   182
gene2    141   179   216
gene3    165   195   175
gene4    174   190   188
gene5    192   231   194
gene6    225   142   197
...
Una manera de visualizar este tipo de datos es con un boxplot(), que nos muestra la distribución de los valores numéricos en cada columna de una tabla:

boxplot(tab, col=c("red","green","blue"))

Ya habíamos visto que con corchetes cuadrados podemos extraer (con índices positivos) o eliminar (con índices negativos) partes de un vector. Lo mismo podemos hacer para tablas, sin embargo una tabla consta de dos dimensiones: renglones y columnas. En estos casos, los corchetes cuadrados van a aceptar dos series de índicies, separados por una coma:

tab[c(1,6,10), c(1,3)]
       cond1 cond3
gene1    252   182
gene6    225   197
gene10   170   192
Podemos también especificar índices en sólo una de las dimensiones:

tab[c(1,6,10), ]

tab[, c(1,3)]           # OJO, no se les olvide poner la primera coma