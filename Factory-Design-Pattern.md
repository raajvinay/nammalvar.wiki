### Factory Pattern:

Factory Design Pattern is a creational design pattern where the Factory classes & subclasses create an Object without knowing the exact name of the Object. 

In this design pattern, there are two things;
* Factories
* Products

Factories uses factory methods that produces a Product.


![Factories Products](http://upload.wikimedia.org/wikipedia/commons/thumb/e/ee/Factory_Method_pattern_in_LePUS3.png/300px-Factory_Method_pattern_in_LePUS3.png)


Things can get complicated, where 
* Factory classes are concrete - _this is [Simple Factory Pattern](https://github.com/raajvinay/nammalvar/wiki/Simple-Factory-Pattern)_
* Factory method in the Factory class is static _`this is Static Factory Pattern`_
* Factory classes can be abstract and subclasses decide what Products are created _this is [Factory Method Pattern](https://github.com/raajvinay/nammalvar/wiki/Factory-Method-Design-Pattern)_
* Products can also be abstract _`this is Abstract Factory Pattern`_