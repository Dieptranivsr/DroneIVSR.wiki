```
               (^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^(
               /~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\   )
               (( Hmm... what the heck is a Coder...? )  (
               ) \_______________    _______________/   )
               (                  \ /                   (
               )                   (                    )
               (                    (`'`'`'`'`)         (
               )                     |||||||||          )
               (                     |       |          (
               )                     |       |          )
               (   ,-----..        ((.)----  |          )
               )   |       `||     (_        |          (
               (   |        ||       |       |          )
               )   |        ||       |       |          (
               (   |        ||       /\   ..--          )
               )   '--------``   /\  ||-``    \         (
               (      /   \      \ \//   ,,   \---.     )
               )   .---------.    \./ |~| /__\  \  |    (
               (___|_________|__|""-.___ / ||   |  |    )
               )|               | .-----'  ||   |  |    (
               (|               |CC.-----.      |  |    )
               )|               |  '-----'      |  |-ABG(
               (                                |  |    )
               )                                        (
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

<details>
<summary><b>Table of Contents :point_left:</b></summary>
<!-- MarkdownTOC -->
<!-- /MarkdownTOC -->
</details>

---

> 1. [Global Variables](#global-variables)
>    1. [Global Variables Are Bad](https://github.com/Dieptranivsr/DroneIVSR/wiki/Global-Variables-Are-Bad)
>    1. [Global Variables Considered Harmful](https://github.com/Dieptranivsr/DroneIVSR/wiki/Global-Variables-Considered-Harmful)
>    1. [Static Chain](https://github.com/Dieptranivsr/DroneIVSR/wiki/Static-Chain)
> 1. [Design Patterns](#design-patterns)
>    1. [Singleton Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Singleton-Pattern)
>       1. [Cpp Singleton](https://github.com/Dieptranivsr/DroneIVSR/wiki/Cpp-Singleton)
>       1. [Singleton Global Problems](https://github.com/Dieptranivsr/DroneIVSR/wiki/Singleton-Global-Problems)
>    1. [Factory Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Factory-Pattern)
>       1. [Abstract Factory Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory-Pattern)
>       1. [Factory Method Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Factory-Method-Pattern)
>       1. [Abstract Factory Vs Factory Method](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory-Vs-Factory-Method)
>    1. [Adapter Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Adapter-Pattern)
>    1. [Facade Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Facade-Pattern)
>    1. [Template Method Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Template-Method-Pattern)
>    1. [Others Pattern](#others-pattern)
>       1. [Decorator Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Decorator-Pattern)
>       1. [Builder Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Builder-Pattern)
>       1. [Mediator Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Mediator-Pattern)
>       1. [Bridge Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Bridge-Pattern)
>    1. [Pattern Library](#pattern-library)
>       1. [Iterator Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Iterator-Pattern)
>       1. [Visitor Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Visitor-Pattern)
>       1. [Composite Pattern](https://github.com/Dieptranivsr/DroneIVSR/wiki/Composite-Pattern)
> 1. [Compile Time](https://github.com/Dieptranivsr/DroneIVSR/wiki/Compile-Time)
> 1. [Generic Programming](https://github.com/Dieptranivsr/DroneIVSR/wiki/Generic-Programming)
>    1. [Generic Programming Is Better](https://github.com/Dieptranivsr/DroneIVSR/wiki/Generic-Programming-Is-Better)
>    1. [How To Professionalize Programming](https://github.com/Dieptranivsr/DroneIVSR/wiki/How-To-Professionalize-Programming)
>    1. [Ideal Programming Language](https://github.com/Dieptranivsr/DroneIVSR/wiki/Ideal-Programming-Language)
>    1. [Programming Is Hard](https://github.com/Dieptranivsr/DroneIVSR/wiki/Programming-Is-Hard)
>    1. [Programming Is Math](https://github.com/Dieptranivsr/DroneIVSR/wiki/Programming-Is-Math)
> 1. [Python Language](#python)
>    1. [Python Problems](https://github.com/Dieptranivsr/DroneIVSR/wiki/Python-Problems)
>    1. [Optimize Later](https://github.com/Dieptranivsr/DroneIVSR/wiki/Optimize-Later)
> 1. [Object Oriented](https://github.com/Dieptranivsr/DroneIVSR/wiki/Object-Oriented)
>    1. [Object Oriented Programming](#0)
>    1. [Constructor Object](https://github.com/Dieptranivsr/DroneIVSR/wiki/Constructor-Object)
>    1. [Class Factory](https://github.com/Dieptranivsr/DroneIVSR/wiki/Class-Factory)
>       1. [Abstract Factory](https://github.com/Dieptranivsr/DroneIVSR/wiki/Abstract-Factory)
>       1. [Factory Method](https://github.com/Dieptranivsr/DroneIVSR/wiki/Factory-Method)
>       1. [Factory Function](https://github.com/Dieptranivsr/DroneIVSR/wiki/Factory-Function)
>       1. [Interface Factories](https://github.com/Dieptranivsr/DroneIVSR/wiki/Interface-Factories)
>    1. [Object Orientation](#object-orientation)
>       1. [Is Object Orientation More Complex](https://github.com/Dieptranivsr/DroneIVSR/wiki/Is-Object-Orientation-More-Complex)
>       1. [Object Orientation Is Dead](#fed)
>       1. [Object Oriented Design Is Difficult](#ed)
> 1. [Data Structures](https://github.com/Dieptranivsr/DroneIVSR/wiki/Data-Structures)