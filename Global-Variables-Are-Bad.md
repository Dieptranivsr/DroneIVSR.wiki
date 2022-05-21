> This is something I have a hard time putting in words. I've been bitten by
> globals in the past, so I 'know' they're 'bad', but for the life of me, I can't
> explain why. What I'd like is to have some straightforward "Here's why
> globals are bad" document I can point other people to, preferably with some
> concrete (if toy) examples.

> As with all `HeuristicRules`, this is not a rule that applies 100% of the time.
> Code is generally clearer and easier to maintain when it does not use globals,
> but there are exceptions. It is similar in spirit to `GotoConsideredHarmful`,
> although use of global variables is less likely to get you branded as an
> inveterate hacker.

## Why Global Variables Should Be Avoided When Unnecessary

* **Non-locality** -- Source code is easiest to understand when the scope of its
individual elements are limited. Global variables can be read or modified
by any part of the program, making it difficult to remember or reason about
every possible use.

* **No Access Control or Constraint Checking** -- A global variable can be
get or set by any part of the program, and any rules regarding its use can be
easily broken or forgotten. (In other words, get/set accessors are generally
preferable over direct data access, and this is even more so for global data.)
By extension, the lack of access control greatly hinders achieving security
in situations where you may wish to run untrusted code (such as working
with 3rd party plugins).

* **Implicit coupling** -- A program with many global variables often has tight
couplings between some of those variables, and couplings between
variables and functions. Grouping coupled items into cohesive units
usually leads to better programs.

* **Concurrency issues** -- if globals can be accessed by multiple threads of
execution, synchronization is necessary (and too-often neglected). When
dynamically linking modules with globals, the composed system might not
be thread-safe even if the two independent modules tested in dozens of
different contexts were safe.

* **Namespace pollution** -- Global names are available everywhere. You may
unknowingly end up using a global when you think you are using a local
(by misspelling or forgetting to declare the local) or vice versa. Also, if you
ever have to link together modules that have the same global variable
names, if you are lucky, you will get linking errors. If you are unlucky, the
linker will simply treat all uses of the same name as the same object.

* **Memory allocation issues** -- Some environments have memory allocation
schemes that make allocation of globals tricky. This is especially true in
languages where "constructors" have side-effects other than allocation
(because, in that case, you can express unsafe situations where two globals
mutually depend on one another). Also, when dynamically linking
modules, it can be unclear whether different libraries have their own
instances of globals or whether the globals are shared.

* **Testing and Confinement** - source that utilizes globals is somewhat more
difficult to test because one cannot readily set up a 'clean' environment
between runs. More generally, source that utilizes global services of any
sort (e.g. reading and writing files or databases) that aren't explicitly
provided to that source is difficult to test for the same reason. For
communicating systems, the ability to test system invariants may require
running more than one 'copy' of a system simultaneously, which is greatly
hindered by any use of shared services - including global memory - that are
not provided for sharing as part of the test.

## Why the Convenience of Global Variables Sometimes Outweighs the Potential Problems

* In a very small or one-off programs, especially of the 'plugin' sort where
you're essentially writing a single object or short script for a larger system,
using globals can be the simplest thing that works.

* When global variables represent facilities that truly are available
throughout the program, their use simplifies the code.
Some programming languages provide no support or minimal support for
non-global variables.

* Some people jump through very complicated hoops to avoid using globals.
Many uses of the SingletonPattern are just thinly veiled globals. If
something really should be a global, make it a global. Don't do something
complicated because you might need it someday. *If a global variable exists,
I would assume that it is used. If it is used, there are methods associated
with it. Colocate those methods in a single class and one has created a
singleton. It really is better to specify all of the rules for use of a global
variable in one place where they can be reviewed for consistency. The veil
may be thin, but it is valuable.*

=> Example ?

Even in the above cases, it's wise to consider using one of the Alternatives to
Global Variables to control access to this facility. While this does help future-
proof the code -- e.g. when your 'small' program grows into a very large one -
it can also simplify more immediate problems such as testing the code or
making it work correctly in a concurrent environment.

## Really Bad Reasons to Use Global Variables
* "What's a 'local variable'?"
* "What's a 'data member'?"
* "I'm a slow typist. Globals save me keystrokes."
* "I don't want to pass it around all the time."
* "I'm not sure in what class this data belongs, so I'll make it global."

**Problem:** Adding globals is really easy. It's easy to get in the habit of
declaring them. It is much faster than thinking of a good design.

**Compounded:** In some simple circumstances, it really is the simplest thing
to do.

**Even worse:** Once you have a global variable, it's much harder to get rid of it
as time goes on.

**Question:** How does a programmer learn to avoid this temptation except in
the simplest of cases?

For experienced programmers, there is little temptation. Using a local or the
SingletonPattern is usually easy, even if it does take a few extra seconds to
type. After you get burned a couple of times, you will forget the notion that
globals would make things easier.

But SingletonsAreEvil. But besides that contentious fact, could you give a toy
example of how using a local or parameter would be fairly easy (remember,
the list is being used 'in a lot of different places').

Perhaps SingletonsAreEvil, but SingletonsAreBetterThanGlobals. Wouldn't
that mean that GlobalVariablesAreBad is an understatement?

A toy example is unlikely to demonstrate any problem with globals. How
about we start with you giving a real example of code that you think is
simplest with globals, and then somebody can show equivalent global-less
code?

I currently don't have any real examples, since I avoid globals like the plague,
and any examples I may have come across in the past are not mine to publish
(and would take up lots of space anyway).

*Well, here's a toy example, which I'm sure will convince nobody. Say you have
to write a program that reads a bunch of strings from files and then does
things with that list of strings. Here's the globals-are-simplest approach:*

```c++
list<string> myList;
// global
void read_strings() { /* read strings into myList */ }
void print_strings() { /* write contents of myList to stdout */ }
void sort_strings() { /* sort contents of myList */ }
void sort_strings_reverse() { /* reverse-sort contents of myList */ }
void unique_strings() { /* remove duplicate strings */ }

int main()
{
   read_strings();
   sort_strings();
   print_strings();
   sort_strings_reverse();
   print_strings();
   unique_strings();
   print_strings();
   return 0;
}
```