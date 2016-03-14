BigBrowser is an application made with the Qt framework. Qt provides differents libraries for different task like Graphics User Interface or Network Management. We are trying to keep the same ease to use, so please respect the coding convention.  

## Coding Style 
We recommend you to follow same rules than [Qt coding style](https://wiki.qt.io/Qt_Coding_Style) and [Qt coding convention](https://wiki.qt.io/Coding_Conventions).  

* CamelCase for class  and Enumeration. eg: MyClass
* Lower case for method and function . eg: maFonction
* Use setValue() and value() as method name for accessor setter and getter
* boolean methods name must start with "is" or "has" if it makes sens. eg: isValid(), hasValue(v), contains()

### Exemple class
    [*.h]
    class Vehicule 
    {
    public : 
      Vehicule();
      int setColor(const QColor& color);
      const QColor& color() const;
    private:
      QColor mColor; 
    }
    [*.cpp]
    const QColor& Vehicule::color() const 
    {
    return mColor; // Not this->mColor
    }


## Qt vs STL 
In most of the case, you don't need to use STL or Boost feature. If you want to add dependancy for solving problems please, check if QtCore doesn't solve it for you. 
If you need to import C or C++ source file which are not Qt based, please add them into the library folder, and ask developers to make your libary works on others platforms

## C++ 11 
In Theory, Big Browser supports C++ 11. Because we are developping for many platform and compiler, please use them in parsimony and keep your code dry.    
Secondly, to make your code readable, use C ++11 feature only if necessary. For instance, do no use "auto" everywhere. Keep your variable typing. 

## Branch management

Please do not commit on master branch. This one should compile everywhere. Please use devel branch instead.
When we are sure about the code, we will merge to the master.
For each version we have branch with name like vX.Y.Z.

## Adding libraries
Due to compile error in the past on Windows, we want you to ask other developers to test your code on different platform before merging to master branch. If you add libraries , C or C++/STL source file, please let us know. 

## Comment 
We are using doxygen to document our code. Please follow the guideline from [Doxygen](https://en.wikipedia.org/wiki/Doxygen)

