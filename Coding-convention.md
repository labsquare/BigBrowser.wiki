BigBrowser is an application made with the Qt framework. Qt provides differents libraries for different task like Graphics User Interface or Network Management. We are trying to keep the same ease to use, so please respect the coding convention.  

## Coding Style 
We recommend you to follow same rules than [Qt coding style](https://wiki.qt.io/Qt_Coding_Style).   
For instance, here is a simple class using Qt convention. 


    class Vehicule 
    {
    public : 
      Vehicule();
      int setColor(const QColor& color);
      const QColor() const;

    }

## Qt vs STL 
In most of the case, you don't need to use STL or Boost feature. Qt provides many class from QtCore library. Try to use them in the most of the case. 
If you need to import full C++ code, please considere them as a library, and put them in the right directory. 


## C++ 11 
In Theory, Big Browser supports C++ 11. Because we are developping for many platform and compiler, please use them in parsimony and keep your code dry. 

## Comment 
We are using doxygen to document our code. Please follow the guideline from [Doxygen](https://en.wikipedia.org/wiki/Doxygen)

