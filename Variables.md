# Variables as Objects
In Python all variables point to objects. These objects have 3 components: id, value and type.  
For example, when we execute this line ```python name = "IEEE"```, internally python creates a new object with a unique id,  value of "IEEE" and type of Type:String. The variable ´´´python name´´´ will be pointing to that object.  
As all variables point to an object, their type can be reassigned. By atrributing our name variable to a number ```python name = 420```, python will create a new object with a new ID, value of 420 and type of Type:Integer.

# Garbage Collection
The explanation for the reassigned objects being deleted is that every object has a reference count, the number of times it is referenced. This number is always positive and once it reaches zero, the garbage collector is called to free the memory used by that object, efectively making it disappear. If you ever wish to know this reference count use the following code:
```
>>> import sys
>>> name = "IEEE"
>>> sys.getrefcount(name)
2
```
Please note that, as the documentation says, the reference count returned is generally one higher than you might expect, because it includes the (temporary) reference as an argument to getrefcount().