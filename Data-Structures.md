## Intro
Variables have already proven to be extremely useful in many situations but sometimes they are not enough. We'll now talk about Python's standard data structures and show how/why they can be useful in many situations.

In Python, we have 4 standard data structures:  
1. [Lists](#lists)  
1. [Tuples](#tuples)  
1. [Sets](#sets)  
1. [Dictionaries](#dictionaries)  


## Lists

Lists are the most commonly used data structure in Python. A List is an ordered, mutable sequence of elements. Each element inside a list is called an item.  
- The items are indexed by an integer starting on 0.  
- In Python, the items are also be indexed by a negative integer that starts in -1 on the last element of the list.  
- We use Lists with items of the same type.  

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

As you might as noticed, methods that only modify the list have return value **None**. This is a design principle for all mutable data structures in Python.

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


