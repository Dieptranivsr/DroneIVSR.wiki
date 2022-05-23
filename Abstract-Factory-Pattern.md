An [AbstractFactory](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory) is a class that exists to create instances of another class. Described on page 87 of the [DesignPatternsBook](https://wiki.c2.com/?DesignPatternsBook).
Typically, if you want to construct instances of a class, where the class is selected at run time, you...
> 1. Create one [AbstractFactory](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory) class for each existing class (or group of related classes) you wish to create.
> 1. Have a polymorphic "create instance" method on each [AbstractFactory](https://wiki.c2.com/?AbstractFactory) class, conforming to a common method signature, used to create instances of the corresponding class.
> 1. Store and pass around instances of the [AbstractFactory](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory) class to control selection of the class to create.

Suppose an abstract class wants to hide its sub class name and its instantiation. If we request one static method of the class that return its sub class object.
```c++
   abstract class AA
   {
      static AA getInstance()
      {
         return new A();
      }
   }

   class A extends AA
   {

   }

   class Client
   {
      AA aa=AA.getInstance();
      aa.method();
   }
```
See also: [FactoryMethod](https://github.com/Dieptranivsr/DroneIVSR/wiki/Factory-Method), [DesignPatterns](https://github.com/Dieptranivsr/DroneIVSR/wiki/Good-things-for-coding#design-patterns), [AbstractFactoryVsFactoryMethod](https://wiki.c2.com/?AbstractFactoryVsFactoryMethod)