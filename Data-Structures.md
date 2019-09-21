## Intro
Variables have already proven to be extremely useful in many situations but sometimes they are not enough. We'll now talk about Python's standard data structures and show how/why they can be useful in many situations.

In Python, we have 4 standard data structures:  
1. [Lists](#lists)  
1. [Tuples](#tuples)  
1. [Sets](#sets)  
1. [Dictionaries](#dictionaries)  


## Lists

**Lists** are one of/the most commonly used data structure in Python. A **List** is an **ordered**, **mutable** sequence of elements. Each element inside a **List** is called an **item**.  
- The **items** are indexed by an integer starting on 0.  
- In Python, the **items** are also be indexed by a negative integer that starts in -1 on the last item of the **List**.  
- **Lists** usually contain only **items** of the same type (this type can be **List** so we can have nested **Lists**).  
- You can cast iterable objects to the **List** type using: `alist = list(iterable)`

<p align="center">
   <img src="http://www.nltk.org/images/string-slicing.png" alt="list indexing (Bird, Steven, Edward Loper and Ewan Klein (2009), Natural Language Processing with Python. O’Reilly Media Inc.)" width="auto" height="200px"/>
</p>

#### Example

```python
# Create a list with the items 1, 2
alist = [1, 2]
print("Our list:", alist)

# Appends an element to the end of the list
alist.append(5)
print("Our list:", alist)

# Appends all the elements in an iterable to 'alist'
anotherlist = [3, 4]
alist.extend(anotherlist)
print("Our list:", alist)

# Inserts an item, x, at a given position, i, in a list (list.insert(i,x))
alist.insert(1, 9)
print("Our List:", alist)

# Removes the first item from the list with value x (list.remove(x))
alist.remove(9)
print("Our List:", alist)

# Remove and return an item from a list at a given position, i
# If no argument is given, remove and return the last element from the list
alist.pop(1)
print("Our List:", alist)

# Return the index of the first item with value x in the list
# Can take an option start and/or end index (list.index(x[, start[, end]]))
print("Index:", alist.index(1))

# Count the number of times an item, x, appears in the list
print("Number of occurrences", alist.count(1))

# Reverses the items of the list, in place
alist.reverse()
print("Our list:", alist)

# blist is a pointer to alist
blist = alist
# blist is a shallow copy of alist (doesn't 'shallow copy' recursively)
blist = alist.copy()

# remove all items from a list (equivalent to del alist[:] (see next section))
print("Our list:", blist)
blist.clear()
print("Our list:", blist)
```

As you might as noticed, **Strings** and **Lists** have many common properties, like indexing and slicing operations. The are both examples of sequence data types.  
Methods that only modify the **List** have return value **None**. This is a design principle for all **mutable** data structures in **Python**.  

#### The del statement

- We can use the **del** statement to remove an item from a list given its index.  
- The **del** statement differs from the **pop()** method because it doesn't return a value.  
- The **del** statement can also be used to remove **slices** of items from a list (including clearing the whole list).  

```python
alist = [1, 2, 3, 4, 5, 6, 7, 8]
print("Our list:", alist)

del alist[1]
print("Our list:", alist)

del alist[0:3]
print("Our list:", alist)

del alist[:]
print("Our list:", alist)
```


## Tuples

**Tuples** are another of **Python's** standard sequence data types. They are an **ordered**, **immutable** data structure.  
- The indexing starts at 0.  
- **Tuples** can, and usually, contain elements of any type and of different types (heterogeneous elements).  
- **Tuples** can be nested.  
- If a **Tuple** contains an **mutable** object, we can still change the objects value which in turn 'change' the **Tuple**.  
- It is not possible to assign to any of the individual items of a tuple. The assignment is made during the declaration of the **Tuple**.  
- You can cast iterable objects to the **Tuple** type using: `atuple = tuple(iterable)`

#### Example

```python
# The paratheses are not mandatory in most situations but we recommend their use either way
atuple = (1, 2, 'hey', 4.2, 0)

# Print the whole tuple
print("Our tuple:", atuple)

# Elements are indexed
print("1st element of out tuple", atuple[0])

# Nested tuples
btuple = ("a", atuple, 96, atuple)
print("Our nested tuple:", btuple)

# Since tuples are immutable, this next commented line results in an error
# atuple[1] = 3

# But they can contain mutable objects
alist = [1, 2, 3]
ctuple = (alist, 4, 5)
print("Our ctuple:", ctuple)

ctuple[0][0] = 3
print("Our ctuple:", ctuple)
```

#### Special Tuples

Sometimes, we may find ourselves in need of creating a **Tuple** with 1 or 0 elements. To do this, we need to use a slightly more confusing syntax.

```python
# Create an empty tuple
emptytuple = ()

# Create a tuple with only 1 element
singletuple = (1, )  # Notice the trailing comma

print("Our tuples:", emptytuple, singletuple)

print("emptytuple's len:", len(emptytuple))
print("singletuple:", len(singletuple))
```

#### Sequence Unpacking

We can use **Tuples** to pack/unpack sequences. Sequence unpacking requires us to give the same number of variables on the left side of the equal sign as elements inside the **Tuple**.

```python
# Tuple packing
atuple = (1, "hey", 123412.32)
print("Our tuple", atuple)

# Sequence unpacking (paretheses are also optional here)
(x, y, z) = atuple
print("Our varibles:", x, y, z)
```


## Sets

**Sets** are **unordered** collections of elements with **no duplicates**. Basic uses include membership testing and eliminating duplicate entries.  
Mathematical operations like union, intersection, difference, and symmetric difference.  
- **Sets'** elements aren't indexed and we can't rely on them being in any specific order.  
- To create a **Set**, we can use curly braces or the `set()` function. We should note that we can't do: `emptyset = {}` in order to create an empty set, as this would create an empty **[Dictionary](#dictionaries)**. To create an empty **Set**, we use: `emptyset = set()`.  
- The `set()` function can also be used to cast an iterable to the **Set** type: `aset = set(iterable)`.  

