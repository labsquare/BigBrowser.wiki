Wiki in French or English?

A couple suggestions/ideas I'm throwing there...

- We need to check the competition and come up with a list of features we want to implement in our program, [see enhancement issue](https://github.com/BIG-Tools/BigBrowser/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aenhancement).
- Is it worth converting in binary ? (A = 00, T = 11, C = 01, G = 10) -> easy revComp and a pretty big compression.
That would help in RAM usage, and since we stream pieces of sequence anyway, would conversion/deconversion really slow things down a lot?
- Is it good to have objects to store the data? Example : QGenome to store an entire genome, QSequence for one sequence (with potential inheritance for different types of sequence...)
- Structure and a very precise list of tasks ASAP so people can start picking little tasks [is here](https://github.com/BIG-Tools/BigBrowser/issues)