On the previous chapter the set of basic different interfaces now, how do we blend them together? 

##Modules

Each feature is going to be a standalone module which is able to function independently from the other, it will be  a black box that will be accessed by other through the interface, exposed by using the facade patter.

###Facade pattern

The objective is to *Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use*

![ Image taken from: sourcemaking.com ](https://sourcemaking.com/files/v2/content/patterns/Facade_1-2x.png)

This means that the interfaces we have presented individually before must correspond to the facade we'll show, but that doesn't mean that a module is form by just one interface and one implementation. This comes handy when dealing with some system that require sub systems of its one. For example the input system has to control keyboard input, mouse input and touch input. These functionalities can be modeled individually and brought together at the facade. 

//Overall structure
//Objects generators as interface + factory
//Controller
//Launcher - GW 
//config object for default

//common initialize method

//nuilding pipeline
//tooling in implementation
//testing how and why its benefitial
//documentation