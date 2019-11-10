# 1 - Hello!  

```py
name = input()
age = int(input)

print("Hello", name)
print("Next year you'll be", age + 1)
```

# 2 - Odd or Even?  

```py
num = int(input())

if (num % 2 == 0):
    print("Even")
else:
    print("Odd")
```

# 3 - Octal 

```py
num = int(input())
num2 = num

if (num == 0):
    res = "0"
else:
    res = ""
    while num > 0:
        res += str(int(num % 8))
        num = int(num / 8)

    res = res[::-1]

print("Result: 0o", res, sep="")
print("Confirmation:", oct(num2)) # Use this to confirm your results
```

# 4 - The string's classic 

```py
names = input().split()

name = ""
if len(names) == 1:
    name = names[0]
else:
    name = names[0]

    for i in range(1, len(names) - 1):
        if names[i].capitalize() == names[i]:
            name += " " + names[i][0] + "."

    name += " " + names[-1]

print(name)
```

# 5 - Case converter

```py
def convert_camel_case(string, sep):
    res = ""
    for char in string:
        if char.upper() == char:
            res += sep + char.lower()
        else:
            res += char
    return res

string = input()
print(convert_camel_case(string, "_"))
```

# 6 - Sort and comparison functions  

```py
# a)
num = int(input())

alist = []
for i in range(num):
    read = input().split()
    alist.append( (read[0], float(read[1])) )

print("a)", alist[-1])

# b)
def sorting_key(t):
    return t[1]

sorted_list = sorted(alist, key=sorting_key)

print("b)", sorted_list[-1])
```

# 7 - Anagrams

```py

```
