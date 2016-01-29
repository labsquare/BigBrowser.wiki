Wiki in English first then in French

A couple suggestions/ideas I'm throwing there...

## list of feature

Romain : We need to check the competition and come up with a list of features we want to implement in our program, 

Natir:[see enhancement issue](https://github.com/BIG-Tools/BigBrowser/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aenhancement).

## Internal file format

Romain : Is it worth converting in binary ? (A = 00, T = 11, C = 01, G = 10) -> easy revComp and a pretty big compression.
That would help in RAM usage, and since we stream pieces of sequence anyway, would conversion/deconversion really slow things down a lot?

Natir : It's a good idea but I think we need support [IUPAC alphabet](http://www.bioinformatics.org/sms2/iupac.html)

## Basic object 

Romain : Is it good to have objects to store the data? Example : QGenome to store an entire genome, QSequence for one sequence (with potential inheritance for different types of sequence...)

Natir : Maybe we can create a inheritance graph with graphviz (flat text and human readeable format) for structure and follow evolution of project

Sacha: We cannot use the prefix Q. It's dedicated for Qt class.

* big::browser::Genom    # Load a genom fie
* big::browser::Sequence # Load a Sequence  (fasta, fastq)
* big::browser::Location # Load a location (bed,gff, vcf)

### class Location 
* chromosom
* start
* end 
* size
* fields 
* data 

### class Sequence
* Attributes
    * Identifier
    * Sequence
    * Size
* Methods
    * ReverseComplement
    * ConvertToRna / ConvertToDna ?

### class Reader or Parser 
BedParser, FastaParser, GFFParser ... A voir comment structurer tout ca 

Romain: j'avais commencé à écrire des fonctions à partir des templates qui peuvent tout ouvrir, c'est une bonne idée?
Genre une fonction générale openInputFile qui détecte l'extension et appelle la fonction adaptée openFastaFile, openBedFile....

Natir : I think a UML graph with graphviz is better than a wiki page for describe class

## List of big task
* coggle to UML
* define Qt part from c++ part
  * dont forget: look for performance and cleaness


## List of litle task

Romain : Structure and a very precise list of tasks ASAP so people can start picking little tasks
Natir : github provide a [issue list](https://github.com/BIG-Tools/BigBrowser/issues) with label we can categorize this list, maybe create a label like "small task"