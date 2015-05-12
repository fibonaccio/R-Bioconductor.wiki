### Wednesday

Sequences manipulation and Biostrings.

Today we are going to work using DNA data. 


Introduction

This day we are going to dedicate our work in a packger called Biostrings from Bioconductro. This package is designed to work with character strings that might be too long such as DNA and RNA sequences, in a simple and quick manner.

Allow me to start with a text string:

`text <- "This is a string"`

This time we have just one element in the object text. We can verify the class of the object typing `class()`. This time is a character.

To know the number of character of a single string we type:

`nchar(text)`

> `[1] 16`

Sometime we want to subtitute some characters:

`gsub(" " , "_" , text)`

> `[1] "This_is_a_string"`

Extract part of the text:

`substr(text,9,14)`

> `[1] "a stri"`

Also we can search the positions of a regular expression:


`gregexpr("[aeiou]",text)`

> `[[1]]`

> `[1]  3  6  9 14`

> `attr(,"match.length")`

> `[1] 1 1 1 1`

> `attr(,"useBytes")`

> `[1] TRUE`

You might be asking yourself about the meaning of [[1]. Well this is how R represents lists, this is the first element of a list. The function `gregexpr()` returns a list because it can look for characters in arrays. Just for the exercise of learning please type:

`Other_text=c("This is text","This also is text")`

`gregexpr("[aeio]",Other_text)`

> `[[1]]`

> `[1]  3  6 10`

> `attr(,"match.length")`

> `[1] 1 1 1`

> `attr(,"useBytes")`

> `[1] TRUE`

> 

> `[[2]]`

> `[1]  3  6  9 11 15`

> `attr(,"match.length")`

> `[1] 1 1 1 1 1`

> `attr(,"useBytes")`

> `[1] TRUE`

This time it returns two elements with the characters found.

Also we can delete part of the string and split them when it is deleted-

`words <-  strsplit(text," str")`

`words`

> `[[1]]`

> `[1] "This is a" "ing"`

And what about paste it again, but in invers order? Huh? 

`paste( rev(words[[1]]) , collapse=" ")`

> `[1] "ing This is a"`

Ejercicios:

Cuántas letras "e" contiene texto? (obténganlo de dos maneras diferentes)

Manipulación de secuencias con Biostrings

Ahora si empecemos a ver que nos ofrece Biostrings. Carguemos el paquete:

library(Biostrings)
Biostrings define una nueva clase de objeto XString, el cual puede ser de tipo BString (cadenas genéricas), DNAString, RNAString o AAString. Veamos como trabajar con un DNAString.

dnaSeq <- DNAString("TTCAGATCTAGTTCGTGTGTGACTGATGATCTGTCACACGTTTTTCTGATCTTCTGACTAGTCGAT")
dnaSeq
  66-letter "DNAString" instance
seq: TTCAGATCTAGTTCGTGTGTGACTGATGATCTGTCACACGTTTTTCTGATCTTCTGACTAGTCGAT
Podemos accesar a parte de la secuencia utilizando [ ]:

dnaSeq[4]
dnaSeq[4:10]
  1-letter "DNAString" instance
seq: A

  7-letter "DNAString" instance
seq: AGATCTA
(aunque para secuencias muy grandes, el autor de Biostrings recomienda usar la función substr que se encuentra optimizada para estas operaciones)

Existen muchas funciones definidas (o re-definidas) para trabajar con objetos tipo Xstring:

length(dnaSeq)
reverseComplement(dnaSeq)
alphabetFrequency(dnaSeq)
[1] 66

 66-letter "DNAString" instance
seq: ATCGACTAGTCAGAAGATCAGAAAAACGTGTGACAGATCATCAGTCACACACGAACTAGATCTGAA

 A  C  G  T  M  R  W  S  Y  K  V  H  D  B  N  -  + 
12 13 14 27  0  0  0  0  0  0  0  0  0  0  0  0  0 
También podemos leer archivos fasta, directamente generando el objecto apropiado:

faFile  <- system.file("extdata", "someORF.fa", package="Biostrings")
dnaSeqs <- readDNAStringSet(faFile,"fasta")
dnaSeqs
  A DNAStringSet instance of length 7
    width seq                                               names               
[1]  5573 ACTTGTAAATATATCTTTTATTT...CTTATCGACCTTATTGTTGATAT YAL001C TFC3 SGDI...
[2]  5825 TTCCAAGGCCGATGAATTCGACT...AGTAAATTTTTTTCTATTCTCTT YAL002W VPS8 SGDI...
[3]  2987 CTTCATGTCAGCCTGCACTTCTG...TGGTACTCATGTAGCTGCCTCAT YAL003W EFB1 SGDI...
[4]  3929 CACTCATATCGGGGGTCTTACTT...TGTCCCGAAACACGAAAAAGTAC YAL005C SSA1 SGDI...
[5]  2648 AGAGAAAGAGTTTCACTTCTTGA...ATATAATTTATGTGTGAACATAG YAL007C ERP2 SGDI...
[6]  2597 GTGTCCGGGCCTCGCAGGCGTTC...AAGTTTTGGCAGAATGTACTTTT YAL008W FUN14 SGD...
[7]  2780 CAAGATAATGTCAAAGTTAGTGG...GCTAAGGAAGAAAAAAAAATCAC YAL009W SPO7 SGDI...
Un DNAStringSet es simplement una colección de objetos DNAString. Algunas funciones básicas para manipularlas son:

length(dnaSeqs)
width(dnaSeqs) # equivalente a nchar(dnaSeqs)
names(dnaSeqs)
[1] 7

[1] 5573 5825 2987 3929 2648 2597 2780

[1] "YAL001C TFC3 SGDID:S0000001, Chr I from 152168-146596, reverse complement, Verified ORF"
[2] "YAL002W VPS8 SGDID:S0000002, Chr I from 142709-148533, Verified ORF"                    
[3] "YAL003W EFB1 SGDID:S0000003, Chr I from 141176-144162, Verified ORF"                    
[4] "YAL005C SSA1 SGDID:S0000004, Chr I from 142433-138505, reverse complement, Verified ORF"
[5] "YAL007C ERP2 SGDID:S0000005, Chr I from 139347-136700, reverse complement, Verified ORF"
[6] "YAL008W FUN14 SGDID:S0000006, Chr I from 135916-138512, Verified ORF"                   
[7] "YAL009W SPO7 SGDID:S0000007, Chr I from 134856-137635, Verified ORF"     
dinucleotideFrequency(dnaSeqs)
      AA  AC  AG  AT  CA  CC  CG  CT  GA  GC  GG  GT  TA  TC  TG  TT
[1,] 802 266 370 524 317 147 145 290 405 182 223 259 437 304 331 570
[2,] 688 320 325 555 362 225 147 350 382 184 221 268 456 355 362 624
[3,] 361 179 162 244 187 119  94 187 194 108  93 135 204 180 181 358
[4,] 488 209 255 292 247 146 115 226 283 129 170 224 226 250 266 402
...
narrow(dnaSeqs,1,100)
  A DNAStringSet instance of length 7
    width seq                                               names               
[1]   100 ACTTGTAAATATATCTTTTATTT...CTCATGTAATAAAAGGTAACTAA YAL001C TFC3 SGDI...
[2]   100 TTCCAAGGCCGATGAATTCGACT...ATTTATTCGGTTCCGACGATGAA YAL002W VPS8 SGDI...
[3]   100 CTTCATGTCAGCCTGCACTTCTG...GATTCATAGCAGCTTGATTCTTA YAL003W EFB1 SGDI...
[4]   100 CACTCATATCGGGGGTCTTACTT...AAGTAATCATTATTAGTTAACTT YAL005C SSA1 SGDI...
[5]   100 AGAGAAAGAGTTTCACTTCTTGA...AAAAAAAATTATTCGGGGCGAGC YAL007C ERP2 SGDI...
[6]   100 GTGTCCGGGCCTCGCAGGCGTTC...AGCATCGATGATTTTCAGGAATT YAL008W FUN14 SGD...
[7]   100 CAAGATAATGTCAAAGTTAGTGG...GCTTAAACTTACTAACCCTAACC YAL009W SPO7 SGDI...
Y al final siempre podemos accesar a la secuencia como una cadena de texto normal:

as.character(dnaSeqs[[1]][1:50])
[1] "ACTTGTAAATATATCTTTTATTTTCCGAGAGGAAAAAGTTTCAAAAAAAA"

Ejercicios:

Cuántas secuencias miden más de 5000?
Cuál es el %GC de la secuencia más corta? (tip: ?alphabetFrequency)
Muestra la frecuencia de nucleótidos de todas las secuencias gráficamente (barplot)