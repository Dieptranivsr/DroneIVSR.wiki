**Intent:** Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently.

**See also:** [FacadePattern](https://wiki.c2.com/?FacadePattern), [DesignPatterns](https://wiki.c2.com/?DesignPatterns)

**Notes:** Real world implementations of [MediatorPattern](https://wiki.c2.com/?MediatorPattern) tend to result in a growing number of mediated interfaces. When using [MediatorPattern](https://wiki.c2.com/?MediatorPattern) be careful to ensure that it does not become an (expensive) substitute for global variables and all the bad things that come with that [AntiPattern](https://wiki.c2.com/?AntiPattern). Consider using [FacadePattern](https://wiki.c2.com/?FacadePattern) judiciously to reduce the interfaces that need to be shared around.

---

Example Implementations at [CodeProject](https://wiki.c2.com/?CodeProject):
> * http://www.codeproject.com/Articles/186187/Mediator-Design-Pattern
> * http://www.codeproject.com/Articles/388919/Mediator-Pattern-basic_mediator-template-class ( Alive )

---
Links:

> * http://home.earthlink.net/~huston2/dp/mediator.html ( [BrokenLink](https://wiki.c2.com/?BrokenLink) )
> * http://wiki.cs.uiuc.edu/patternStories/MediatorPattern ( [BrokenLink](https://wiki.c2.com/?BrokenLink) )
> * http://sern.ucalgary.ca/courses/SENG/443/W02/assignments/Mediator/ ( [BrokenLink](https://wiki.c2.com/?BrokenLink) )