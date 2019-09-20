## Scope

Variables can be in one of three places in which Python will look for, these places are called *scopes* (or *namespaces*):
1. **Local scope** - Variables that are defined inside of functions.
1. **Global scope** - Variables that are defined at the global level.
1. **Built-in scope** - Variables that are predefined in Python.

Whenever Python looks for a variable, it will always look for it in the previous order.  
**Note:** As all functions, classes and modules are also variables, Python will look for them in the same order.

After you invoke a function and its execution ends, all the local variables created by it are deleted by the garbage collector.

Although we use global variables in this workshop, you should avoid using them whenever possible, as they diminish readibility and lead to increased memory usage. Functions and classes can be a great way to avoid them. 

#### Sections
Previous: [Iterators](Iterators)  
Next: [Comprehensions and Generators](Comprehensions-and-Generators)
