[ClassFactory](http://wiki.c2.com/?ClassFactory) - one of several [DesignPatterns](http://wiki.c2.com/?DesignPatterns) that abstract the creation of object instances.

If you find yourself wishing for a [VirtualConstructor](http://wiki.c2.com/?VirtualConstructor) (creation of instances from a runtime-selected class), you probably need some kind of [ClassFactory](http://wiki.c2.com/?ClassFactory):
> * [AbstractFactory](http://wiki.c2.com/?AbstractFactory) = class exists just to create instances of another class.
> * [FactoryMethod](http://wiki.c2.com/?FactoryMethod) = method on existing classes used to create new object instances.
> * [FactoryFunction](http://wiki.c2.com/?FactoryFunction) = procedural (non-OO) function creates instances of appropriate class, of its selection.
> * Java [InterfaceFactories](http://wiki.c2.com/?InterfaceFactories)
> * [DelphiBaseClassFactory](http://wiki.c2.com/?DelphiBaseClassFactory)

I'm not sure I understand why you call these "class factories"? Surely it's objects they're making. Am I missing something? (If it weren't for the second sentence of the page, I could just assume that actually "class" is parallel to "category" but at a lower level of the taxonomy...)

*I've been contemplating the utility of [MetaClass](http://wiki.c2.com/?MetaClass)es lately. That is, classes whose instances are also classes. Can anyone weigh in on the utility of such beasts? I'm going to think about this some more, and hopefully implement one, and post my own thoughts.* -- [AndrewMccormick](http://wiki.c2.com/?AndrewMccormick)

Perhaps "InstanceFactoryMethod/Function/Object" would be "more correct." But we've gotten into the habit of calling them ClassFactories. -- [JeffGrigg](http://wiki.c2.com/?JeffGrigg)

Yes, surely a [ClassFactory](http://wiki.c2.com/?ClassFactory) is where [SoftwareLabourers](http://wiki.c2.com/?SoftwareLabourers) work? -- [MatthewAstley](http://wiki.c2.com/?MatthewAstley)

Andrew: Yes, in a language that has classes, it's useful for those classes to be objects that you can pass around - and so if every object is supposed to be an instance of a class, then a class ought to be an instance of a metaclass. That's the way it works in Smalltalk, and it's pretty good. The Point class object is a factory for Point objects. And constructor methods get inherited properly, and all that.

*An even better approach, I think, is to just get rid of classes altogether and do [PrototypeBasedProgramming](http://wiki.c2.com/?PrototypeBasedProgramming). If you want a new object, you clone an existing object. This gives you all the benefits (I think) of having classes as first-class values, with none of the mind-bending confusion of metaclasses.*
--[AdamSpitz](http://wiki.c2.com/?AdamSpitz)