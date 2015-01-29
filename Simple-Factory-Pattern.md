### Simple Factory Pattern

In Simple factory Pattern, there is a ConcreteFactory class that already defines the list of Products that can be produced. 

In the following examples, we have VehicleFactory class that can produce different kinds of Vehicles. For this examples, we have two kinds of Vehicle

* Bus
* Bicycle

ConcreteFactory (a.k.a VehicleFactory) has a factory method called `produceVehicle($type)` that can take `$type` as an argument. In this Simple Factory Design Pattern, the different kind of Vehicle that can be instantiated is already defined inside the ConcreteFactory. Hence the name, **Concrete**Factory.

