### Simple Factory Pattern

In Simple factory Pattern, there is a ConcreteFactory class that already defines the list of Products that can be produced. 

In the following examples, we have VehicleFactory class that can produce different kinds of Vehicles. For this examples, we have two kinds of Vehicle

* Bus
* Bicycle

ConcreteFactory (a.k.a VehicleFactory) has a factory method called `produceVehicle($type)` that can take `$type` as an argument. In this Simple Factory Design Pattern, the different kind of Vehicle that can be instantiated is already defined inside the ConcreteFactory. Hence the name, **Concrete**Factory.

TODO - insert a diagram


***

This simple factory pattern can be made a static factory pattern when the factory method in the factory class is made **static**. 

> What are the advantages of having this factory method static, as opposed have the constructor as the factory method ?

1. Static functions have name, unlike the constructors, so its more readable
2. Unlike the constructors, they are not required to be instantiated (create the class) every time they are needed
3. Unlike the constructors, they can return an Object of any subtype

But one of the main disadvantages of using the static factory method is that the classes without public/protected constructors can't be subclassed.