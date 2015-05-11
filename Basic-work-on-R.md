### Tuesday

This day we are going to work with control structures and different type of data.

Please download [the table](http://datos.langebio.cinvestav.mx/~cei/cursos/R/datos/expr.txt) where data of expression is present.

Those are the expression values for 10,000 genes between two conditions (wt and ko) each one whith three replicates.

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

What we want to know about the data is that they are different genes, they were measured in three samples from the genotyp "ko" and three more in the genotype "wt". We have to assume that most of the genes don't have to change between samples and genotyp. However, there must be certain genes that have changes, probably some of them will increase their expression values and other decrease.

Let's take a look. 

How do we start? Remember, WE HAVE TO TAKE A LOOK on the data to make an inference. This table is too big to study it with a simple peak, instead we are going to make a graph. For this boxplot it's good!

`boxplot(expr, col=rainbow(6), main="boxplot, raw data")`

![](https://cloud.githubusercontent.com/assets/6867095/7572491/67c9a478-f7d3-11e4-907d-ffe2b5ae348f.png)

Do they look good? Did we expect that graph? Remember that we assumed there were no changes.

Probably is not clear enough when using a boxplot, for those familiarized with histograms... How can we represent this data with histograms?

Histograms are made to look a distributions, so we have to specify the data:

`hist(expr[,1], breaks=50, main=1, col="skyblue", xlab="gene expression")`

What are we selecting?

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

If you do this, the "for" cycle will generate each plot one after other, but we cannot watch them together. With R we can control the number of graphs produced in a page. Imagin that the page can be divided in a table with different number of cells but this time they are going to be filled with images not values.  To do so, we have to specify the number of rows and columns.

So if we want to show the same result as the default we have to use `mfrow=c(1,1)` but we don't want that. We want six images. The instruction `par()` opens a new graph display with the parameter given. When plotted a figure it will be filled in each position of the big image.

`par(mfrow = c(2,3))`

Now we have to run again the cycle and... voila!

`for (i in 1:ncol(expr)) {`

`   hist(expr[,i], breaks=50, main=i, col="skyblue", xlab="gene expression")`

`}`

![](https://cloud.githubusercontent.com/assets/6867095/7572856/1fd50344-f7d6-11e4-9102-77a86c2c0b72.png)

Do you find this picture difficult to understand?

Is boxplot a better way to explore the data?

What I want to stress is the idea of that data representation must be taken carefully and the graphs must be shown in the best fashion.

Normalización de los datos

De acuerdo a lo que hemos visto de la distribución de los datos, podemos imaginar que todas las muestras tienen la misma distribución pero que éstas se encuentran recorridas hacia mayor o menor expresión promedio.

Para corregir, o normalizar, estas diferencias, podemos hacer algo tan sencillo como centrar todas las distribuciones a un mismo valor. Cómo creen que podemos hacer esto en R?

Intentemos aprovechando que sabemos utilizar el ciclo for:

exprNorm = expr     # guardemos una copia para no sobreescribir los datos originales

for (i in 1:ncol(exprNorm)) {
   exprNorm[,i] = exprNorm[,i] - median(exprNorm[,i])
}
Cómo saber si funcionó? Fácil, una imágen!

par(mfrow=c(1,2))

boxplot(expr, col=rainbow(6), main="raw data")
boxplot(exprNorm, col=rainbow(6), main="normalized data")

Estos datos son perfectamente válidos, pero si quisieran que los valores se parezcan más a los originales, es decir, que no tengan negativos, cómo le harían?

Comparar valores promedio entre condiciones

Ahora que estamos contentos con cómo se ven los datos, prosigamos a hacer una análisis comparativo. Este experimento es muy sencillo, ya que tiene solamente dos condiciones. Lo que queremos preguntarle a los datos es: qué genes se encuentran expresados diferentemente, en promedio, en los "ko" comparado con los "wt"?

Cómo creen que debemos empezar a contestar esta pregunta?
Primeramente, debemos calcular el promedio de expresión entre las muestras "ko" como las muestras "wt", para cada uno de los genes. Con las herramientas que ya tenemos, probablemente tendríamos que utilizar un ciclo for para esto. Hagamos un pequeño ejemplo:

mini = as.matrix(head(exprNorm, 3))

mini

rownames(mini)    # rownames nos regresa los nombres de los renglones

for (i in rownames(mini)) { 
   koMean = mean(mini[i,1:3])
   wtMean = mean(mini[i,4:6])
   
   print("#############")
   print(i)
   print(koMean)
   print(wtMean)
}
             ko1   ko2   ko3   wt1   wt2   wt3
1416660_at  5.56  5.57  5.67  5.41  5.19  5.43
1422075_at -0.91 -0.86 -1.20 -0.99 -0.92 -0.92
1439154_at  3.31  3.23  3.23  3.31  3.18  3.44

[1] "1416660_at" "1422075_at" "1439154_at"

1] "#############"
[1] "1416660_at"
[1] 5.6
[1] 5.343333
[1] "#############"
[1] "1422075_at"
[1] -0.99
[1] -0.9433333
[1] "#############"
[1] "1439154_at"
[1] 3.256667
[1] 3.31
A pesar de que puede ser "fácil" utilizar un ciclo for el resultado puede ser un poco complicado de acomodar, y es poco eficiente (porque va realizando las instrucciones ciclo por ciclo).

Para hacer estos procesos más eficientes, en R existe una serie de funciones de tipo apply que permiten "aplicar" una función sobre muchos datos a la vez. En este caso podemos usarlo así:
apply(mini[,1:3], 1, mean)

apply(mini[,4:6], 1, mean)
1416660_at 1422075_at 1439154_at 
  5.600000  -0.990000   3.256667 

1416660_at 1422075_at 1439154_at 
 5.3433333 -0.9433333  3.3100000 
Pueden consultar la ayuda de apply, pero básicamente recibe 3 argumentos: una tabla, la dimensión sobre la cual queremos aplicar una función (1 = renglones, 2 = columnas), y finalmente la función.


Ejercicios
Usando apply, para todos los genes de la tabla completa obtengan el promedio en cada condición.
Para todos los genes, obtengan un vector que contenga la diferencia (resta) entre el valor promedio de los "ko" y los "wt".
Obtengan un histograma de este último resultado.
El histograma debe darles algo por el estilo:


Esta distribución es lo esperado? Cómo se vería el resultado si usamos la tabla de datos crudos, antes de normalizar?

La solución al último ejercicio podría ser de la siguiente manera (si quieren trabajar con los datos antes de normalizar, cambien exprNorm por expr):

exprKo = exprNorm[,1:3]
exprWt = exprNorm[,4:6]

koMean = apply(exprKo, 1, mean)
wtMean = apply(exprWt, 1, mean)

diffMean = koMean - wtMean

hist(diffMean, breaks=50, col="skyblue", main="Diferencias entre KO y WT", xlab="")

Pero son "significativas" las diferencias?

Una pregunta muy importante ahora es que si este resultado, específicamente la magnitud del cambio entre los valores promedio de muestras "ko" y "wt", es verdaderamente lo que nos importa obtener.

Esto puede ser ilustrado mejor con dos ejemplos que están contenidos en los datos. En cada figura se muestra el valor de expresión de un gene y en las líneas horizontales el valor promedio para las "ko" y para las "wt". La flecha indica la magnitud de la diferencia que hemos calculado, y se muestra este número en el título.


Claramente el primer gen tiene una magnitud de diferencia (a veces conocido como "fold-change") mayor al del segundo. Sin embargo, cuál resultado nos da mayor confianza y por qué?

Con este ejemplo se pretende ilustrar la "otra cara de la moneda" de cuando comparamos dos muestras de datos. No podemos enfocarnos solamente en la diferencia, si no tenemos que considerar la variabilidad de los datos. Es por esta razón que es muy mala idea hacer experimentos sin réplicas, pues nunca sabremos si una diferencia observada es reproducible o no. Recordemos que cuando estamos midiendo algo con tres individuos representativos de tipo "wt" y tres individuos de tipo "ko", queremos poder extrapolar nuestros resultados a todos los individuos de estos tipos en la población.

Podemos explorar el tema un poco más pensando en los siguientes ejemplos:


Con lo anterior, probablemente nos quede claro que debemos usar la estadística para decidir qué tan confiable es cada una de las diferencias de expresión que observamos. Es decir, queremos preguntar si las diferencias de expresión pudieron haber ocurrido al azar (hipótesis nula). Si encontramos que la probabilidad de que las diferencias pudieron haber ocurrido al azar es muy baja, rechazámos la hipótesis nula, aceptando la alternativa (que las diferencias son reales).


La prueba t de Student

Muchos ya habrán oído sobre la prueba t de Student, o inclusive la han usado. Nos permite comparar dos muestras y decidir si sus medias son iguales o no. Esto es justamente lo que queremos hacer en el caso de la expresión de nuestros genes. Las condiciones para poder aplicar esta prueba son que las muestras deben tener una distribución normal. En general esta prueba se ha utilizado bastante para comparar datos de expresión provenientes de microarreglos, y se acepta que este tipo de datos cumplen con los requisitos de la prueba.

Veamos como usarla en R, aprovechando la mini matriz que preparamos anteriormente:

mini[1,1:3]
mini[1,4:6]

t.test(mini[1,1:3], mini[1,4:6])
 ko1  ko2  ko3 
5.56 5.57 5.67 

 wt1  wt2  wt3 
5.41 5.19 5.43 


   Welch Two Sample t-test

data:  mini[1, 1:3] and mini[1, 4:6]
t = 3.0366, df = 2.8, p-value = 0.06124
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -0.02354655  0.53687988
sample estimates:
mean of x mean of y 
 5.600000  5.343333 
Si quisieramos guardar solamente el p-value del resultado, hay una manera conveniente:

res = t.test(mini[1,1:3], mini[1,4:6])

res$p.value
[1] 0.06123795
Podemos ver que la prueba calcula un valor de probabilidad (p-value) de 0.06 para la hipótesis nula de que la verdadera diferencia en las medias SI es igual a 0. Entonces? Vamos a creer que el gen realmente está cambiando, o no?

Continuemos, ya que nos interesa evaluar todos y no solamente el primer gen. Podemos intentar primero con la mini matriz. Qué tal con un ciclo for?

mini

for (i in rownames(mini)) {
   t = t.test(mini[i,1:3], mini[i,4:6])

   print(i)
   print(t$p.value)  # Si queremos el resultado completo, podemos imprimir el valor de 't'
}
[1] "1416660_at"
[1] 0.06123795
[1] "1422075_at"
[1] 0.7057916
[1] "1439154_at"
[1] 0.5597596
En este caso vamos a evitar la complejidad de utilizar algo como apply, y veremos cómo calcular todos los p-values (de acuerdo a una prueba de t) para nuestros datos de expresión. Dado que va a hacer 10,000 pruebas, esto se puede demorar un poco.

exprNorm$p.value = 1

for (i in rownames(exprNorm)) {
   exprNorm[i,"p.value"] = t.test(exprNorm[i,1:3], exprNorm[i,4:6])$p.value
}

head(exprNorm)
               ko1   ko2   ko3   wt1   wt2   wt3    p.value
1416660_at    5.56  5.57  5.67  5.41  5.19  5.43 0.06123795
1422075_at   -0.91 -0.86 -1.20 -0.99 -0.92 -0.92 0.70579158
1439154_at    3.31  3.23  3.23  3.31  3.18  3.44 0.55975963
1457741_at   -1.02 -1.00 -1.08 -0.95 -1.26 -1.03 0.66980209
1455205_a_at  3.82  3.92  4.02  3.80  3.66  3.84 0.12602410
1451253_at    1.47  1.68  1.84  1.94  1.90  1.98 0.11703935
Podriamos inclusive guardar los puros p.values con los nombres de los genes, parecido al primer ejercicio que hicimos con edades:

pvals = exprNorm$p.value

names(pvals) = rownames(exprNorm)

head(pvals)
  1416660_at   1422075_at   1439154_at   1457741_at 1455205_a_at   1451253_at 
  0.06123795   0.70579158   0.55975963   0.66980209   0.12602410   0.11703935 

Ejercicios:
Cómo obtienen los pvals más chicos? y los más grandes?
Cuántos pvals son menores a un umbral, por ejemplo 0.05 o 0.001?
Cómo interpretan este resultado? Creen que hay algun problema con el análisis hasta ahora?

Simulaciones y datos aleatorios en R

Para entender el problema con el análisis anterior, puede ser más fácil realizar un experimento. Qué tal si en lugar de usar una tabla de valores reales de expresión, simulamos valores aleatorios?

R tiene una bateria muy grande de funciones para trabajar con esto, pero por ahora solo vamos a usar una de las más sencillas, que nos permite generar números aleatorios de una distribución normal. Pueden consultar su ayuda con ?rnorm.

rnorm(5)    # si no especificamos parametros, usa mean=0, sd=1)

rnorm(5, mean=10, sd=2)
[1]  0.3545978 -1.9661450  0.9344630 -0.3965833  1.2821925

[1]  9.901565 11.506199 12.854603 10.874258  9.215825
Ahora generemos una tabla de expresión aleatoria, pero con el mismo número de datos que nuestro experimento:

randExpr = expr

for (i in 1:ncol(randExpr)) {
   randExpr[,i] = rnorm(nrow(randExpr), mean=5, sd=1)
}

boxplot(randExpr, col=rainbow(ncol(randExpr)), main="Random expression")

Quizá demasiado simétrico, pero nos sirve. Repitamos ahora todo el ejercicio de obtener p.values para cada uno de los "genes" con expresión aleatoria.

randExpr$p.value = 1

for (i in rownames(randExpr)) {
   randExpr[i,"p.value"] = t.test(randExpr[i,1:3], randExpr[i,4:6])$p.value
}

randPvals = randExpr$p.value

names(randPvals) = rownames(randExpr)

head(randPvals)
  1416660_at   1422075_at   1439154_at   1457741_at 1455205_a_at   1451253_at 
  0.19576006   0.72234192   0.07783196   0.68217867   0.47030825   0.39960256 

Ejercicios:
Repitan los ejercicios anteriores, pero ahora con los datos aleatorios.
Cuántos randPvals encuentran por debajo de 0.1, 0.05, 0.01, 0.001?
Cómo interpretan estos resultados?
Antes de desesperar, comparen cuántos p-values, tanto de los datos reales como de los aleatorios encuentran debajo de cada umbral. Hay luz al final del túnel?