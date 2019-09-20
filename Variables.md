## Variables as Objects

In Python all variables point to objects. These objects have 3 components: id, value and type.  
For example, when we execute this line `foo = 420`, internally python creates a new object with a unique id,  value of 420 and type of Type:Integer. The variable `foo` will be pointing to that object.  
As all variables point to an object, their type can be reassigned. By atrributing our variable to a string `foo = "IEEE`, python will create a new object with a new ID, value of "IEEE" and type of Type:String. 
 
<p align="center">
    <img src="images/variables-objects.png" alt="Relationship between variables and objects" height="400px" width="auto">
</p>

To summarize, the type of a variable is only attached to the object it points to. This allows you to change its type whenever you want/need to. As the variables are light (they only point to the object), reusing the same variable for different types doesn't result in a significant memory improvement. However, this can lead to confusing code, so it's good practice to keep the types of your variables consistent.

## Scope


- Local scope - Variables that are defined inside of functions.
- Global scope - Variables that are defined at the global level.
- Built-in scope - Variables that are predefined in Python.

## Garbage Collection

The explanation for the reassigned objects being deleted is that every object has a reference count, the number of times it is referenced. This number is always positive and once it reaches zero, the garbage collector is called to free the memory used by that object, efectively making it disappear. If you ever wish to know this reference count use the following code:
```
>>> import sys
>>> name = "IEEE"
>>> sys.getrefcount(name)
2
```
Please note that, as the documentation says, the reference count returned is generally one higher than you might expect, because it includes the (temporary) reference as an argument to getrefcount().  

#### Sections
<p style="text-align:left;">
    [<< Interpreter](wiki/Interpreter)
    <span style="float:right;">
        [Data Types >>](wiki/Data-Types)
    </span>
</p>