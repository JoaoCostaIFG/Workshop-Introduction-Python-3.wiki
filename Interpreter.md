Python is an interpreted language (unlike C and C++ which are compiled). Another term would be a *scripting language*. While this does bring longer execution times than other languages (being 10 to 100 times slower than C), it allows for a faster development and has a wide array of modules from machine learning to statistics and asynchronous code (such as chat bots).

## REPL
The REPL (Read Evaluate Print Loop) runs on a command line and can be called through "python". As the name suggests, it loops while awaiting for an input, interpreting it and printing its result. Unlike other python code, a print() may not be necessary for the interactive interpreter to output to standard out (the terminal in our case).

Warning: As python is a language where tabs have meaning, extra spaces or tabs before the input will result in an error.
```
Python 3.7.4 (tags/v3.7.4:e09359112e, Jul  8 2019, 19:29:22) [MSC v.1916 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello World")
Hello World
>>>
```
If you need multiple lines of code at once (for example an if statement) you simply enter a new line and continue writing (the prompt symbol will change from `>>>` to `...`).
```
>>> if 1 == 1:
...     print("True")
...
True
>>>
```
To exit the REPL type `quit()`. Certain OS specific keybinds also work, in windows Ctrl+Z and in Unix Ctrl+D.  

We highly encourage you to try the REPL, as it provides an easy and quick way to try new things without having to write and run the code from a file.

#### Sections
Previous: [Home](wiki/Home)  
Next: [Variables](wiki/Variables)