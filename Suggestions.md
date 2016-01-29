Wiki in French or English?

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

Sacha: We cannot use the prefix Q. It's dedicated for Qt class. We have to use a namespace instead. cgb ( Cute genome browser) is a small namespace compared to bigBrother. For exemple : 

* cgb::Genom    # Load a genom fie
* cgb::Sequence # Load a Sequence  (fasta, fastq)
* cgb::Location # Load a location (bed,gff, vcf)

### class Location 
* chromosom
* start
* end 
* size
* fields 
* data 

### class Sequence
* text
* size
* reverse  

### class Reader or Parser 
BedParser, FastaParser, GFFParser ... A voir comment structurer tout ca 

## List of litle task

Romain : Structure and a very precise list of tasks ASAP so people can start picking little tasks
Natir : github provide a [issue list](https://github.com/BIG-Tools/BigBrowser/issues) with label we can categorize this list, maybe create a label like "small task"