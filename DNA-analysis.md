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

You might be asking yourself about the meaning of [[1]]. Well this is how R represents lists, this is the first element of a list. The function `gregexpr()` returns a list because it can look for characters in arrays. Just for the exercise of learning please type:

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

Also we can delete part of the string and split them when it is deleted.

`words <-  strsplit(text," str")`

`words`

> `[[1]]`

> `[1] "This is a" "ing"`

And what about paste it again, but in invers order? Huh? 

`paste( rev(words[[1]]) , collapse=" ")`

> `[1] "ing This is a"`

## Exercises:

How many characters "i" contains `text`? Do it by two methods.

### Sequences manipulation with Biostrings

Now we are ready!. Let's work with Biostrings. Load the package:


`library(Biostrings)`

Biostrings defines a new class of object called `XString`, which can be of the type BString (generic strings), `DNAString`, `RNAString` o `AAString`. We are going to work with `DNAString`.

`dnaSeq <- DNAString("TTCAGATCTAGTTCGTGTGTGACTGATGATCTGTCACACGTTTTTCTGATCTTCTGACTAGTCGAT")`

`dnaSeq`

> `  66-letter "DNAString" instance`

> `seq: TTCAGATCTAGTTCGTGTGTGACTGATGATCTGTCACACGTTTTTCTGATCTTCTGACTAGTCGAT`

Podemos accesar a parte de la secuencia utilizando `[ ]`:

`dnaSeq[4]`

`dnaSeq[4:10]`

> `  1-letter "DNAString" instance`

> `seq: A`

> `  7-letter "DNAString" instance`

> `seq: AGATCTA`

For bigger sequences the function `substr` is better.

There are multiple "re-defined" functions to work with `Xstrings`:

`length(dnaSeq)`

`reverseComplement(dnaSeq)`

`alphabetFrequency(dnaSeq)`

> `[1] 66`

> ` 66-letter "DNAString" instance`

> `seq: ATCGACTAGTCAGAAGATCAGAAAAACGTGTGACAGATCATCAGTCACACACGAACTAGATCTGAA`

> ` A  C  G  T  M  R  W  S  Y  K  V  H  D  B  N  -  + `

> `12 13 14 27  0  0  0  0  0  0  0  0  0  0  0  0  0 `

We can read files in fasta, using the correct parameters.

`dnaSeqs <- readDNAStringSet("Fasta.fna",format = "fasta")`
https://www.dropbox.com/s/dva2gh7ttjj3gzf/Fasta.fna?dl=0
`dnaSeqs`

> `  A DNAStringSet instance of length 49`
> 
> `     width seq                                        names               `
> ` [1]   926 GACAACAAGTCGACCGACAA...AGATGATTTCTTTTTTTTT contig00002__gene...`

> ` [2]   882 GGCTCCGGGAATCCTTGTGT...CGTTCAGCACTATACCCGC contig00005__gene...`

> ` [3]  1073 GCTGGTTGAGGCCTTCTTGA...TAACAACACAATAATTGAG contig00009__gene...`

> ` [4]   724 CCGAGCACGCTGGCGACGTT...TATATATCGAAGAGCGAGG contig00014__gene...`

> ` [5]  1933 TTTTTTGCATAATTACTTAT...AAAGGAAACAAGACGGGTG contig00028__gene...`

> ` ...   ... ...`

> `[45]   611 TCTTATTTGAGGGGAATGAA...AGGGTTCATGCCCTTTTGT contig00433__gene...`

> `[46]  1351 CACCTGTGTAGTCAACTTTC...CTATCTGCCGGGCGTTCAA contig00518__gene...`

> `[47]   656 GCCCGGCACTTCAACGGATC...CAAGGACTACGACGGTACC contig00520__gene...`

> `[48]   661 CCCACCGTTCTCTCCAACGC...AGACGAAAAAAAAACCACC contig00521__gene...`

> `[49]   607 TCCTTCTTCGCCAAATCTCG...ATGAGCTTCATGCTCGGAT contig00527__gene...`

A DNAStringSet is a collection of DNAString objects. Some functions can manipulate this data:

`length(dnaSeqs)`

`width(dnaSeqs) # Like nchar for dnaSeqs`

`names(dnaSeqs)`
[1] 49

> `[1]  926  882 1073  724 1933  892  645 2024 1652 1019 1942 1988 1139  866`

> `[15] 1478  830  883 1963  560  900  589  606  650  522  969 1654 2152  535`

> `[29]  541 1849  603  508 1060  576  600  754 1137  588  567  690  626  970`

> `[43]  908 1561  611 1351  656  661  607`

> ` [1] "contig00002__gene=isogroup00001__length=926__" `

> ` [2] "contig00005__gene=isogroup00001__length=882__" `

> ` [3] "contig00009__gene=isogroup00001__length=1073__"`

> ` [4] "contig00014__gene=isogroup00001__length=724__" `

> ` [5] "contig00028__gene=isogroup00001__length=1933__"`

> ` [6] "contig00031__gene=isogroup00001__length=892__" `

> ` ...`
  
`dinucleotideFrequency(dnaSeqs)`

> `       AA  AC  AG  AT  CA  CC  CG  CT  GA  GC  GG  GT TA  TC  TG  TT`

> ` [1,]  78  55  91  56  58  47  61  39 118  64  51  27 26  39  56  59`

> ` [2,]  50  51  44  42  66  82  71  57  45  60  44  60 26  84  49  50`

> ` [3,]  82  90  61  54  99  75  59  84  61  70  42  33 45  82  44  91`

> ` [4,]  47  32  63  38  44  41  52  27  66  61  81  41 23  29  54  24`

> ` [5,] 177  97 161 145 153 100  95  85 157 132 115  90 93 104 124 104`

> ` [6,]  91  61  60  47  72  46  49  63  60  67  40  37 36  55  56  51`

> ` [7,]  25  31  30  25  44  60  46  71  30  63  41  19 12  66  36  45`

> ` ...`

`narrow(dnaSeqs,1,100)`

> `  A DNAStringSet instance of length 49`

> `     width seq                                        names       
        `
> ` [1]   100 GACAACAAGTCGACCGACAA...ATTCACGAGATGAAGAATA contig00002__gene...`

> ` [2]   100 GGCTCCGGGAATCCTTGTGT...AAAATGGCTCGCCGTCCTG contig00005__gene...`

> ` [3]   100 GCTGGTTGAGGCCTTCTTGA...ACACCGCTATCAATTCCTA contig00009__gene...`

> ` [4]   100 CCGAGCACGCTGGCGACGTT...GAGATCCAGAAGCCACCGT contig00014__gene...`

> ` [5]   100 TTTTTTGCATAATTACTTAT...TCGATAACATCAACGCGTT contig00028__gene...`

> ` ...   ... ...`

> `[45]   100 TCTTATTTGAGGGGAATGAA...GAGAATTCACCCAGGTAGT contig00433__gene...`

> `[46]   100 CACCTGTGTAGTCAACTTTC...AGGGCCGATTAAACGCAGC contig00518__gene...`

> `[47]   100 GCCCGGCACTTCAACGGATC...CGCTAGGCTCCTCTGCGTC contig00520__gene...`

> `[48]   100 CCCACCGTTCTCTCCAACGC...GTTGAGGGTCTCATGACCA contig00521__gene...`

> `[49]   100 TCCTTCTTCGCCAAATCTCG...TACAGCGTCCCAGGGTTAG contig00527__gene...`




Y al final siempre podemos accesar a la secuencia como una cadena de texto normal:

`as.character(dnaSeqs[[1]][1:50])`

> `[1] "GACAACAAGTCGACCGACAAGCAGTCAGAGAGTAAGCCGTCAGCCAAGAA"`

###  Exercises:

How many sequences are have more than 1000 characters?

Which is the %GC of the shortest sequence? (?alphabetFrequency)

Show the frequency of all nucleotide for the 10 largest sequences (barplot)


##  Write a fasta file from Biostrings.

Sometimes after sequences manipulation we want to write a fasta file for further analysis. For the purpose of the exercise, let's ask how to write the first 10 nucleotides of `dnaSeqs` and write it in a fasta file.


`ToFastadnaSeqs = narrow(dnaSeqs,1,10)`

writeXStringSet(x = ToFastadnaSeqs , filepath = "./Nucleotides10.DNASeqs.fas", format = "fasta")


###  Exercises:
