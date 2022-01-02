# Before we start  

Python and Java are two of the most popular and robust programming languages. Java is generally faster and more efficient than Python because it is a compiled language. Python is an interpreted language, and has simpler, more literal (higher level) syntax than Java. It can perform the same function as Java in fewer lines of code.  

While Java programs are compiled directly, Python is interpreted which slows down Python programs during runtime.  
Variable's type is determined during runtime and this increases the workload of the interpreter.  

**The specifications of the PC that the tests were run on:**  
CPU: Intel® Core™ i7-11375H  
GPU: Nvidia GeForce RTX 3050 Ti  
RAM: 16GB  
OS: Fedora Linux 34 (Workstation Edition)


# Initial Tests  

These tests are run on the graphs G1, G2 and G3 which are in the data_test folder.  
All tests were run at once, immediately one after another.
Runtimes are:  

<p align="center">
<img src="https://github.com/eyalhagai12/Ex3_OOP/blob/master/images/initial/result.png">
</p>  

This is surprising since python's runtime should be worse than java's.  

# 1000 Nodes Test  

These tests are run on the graphs G1, G2, G3 and 1000Nodes.  
The latter is a custom graph and it was too big for GitHub.  
All tests were run at once, immediately one after another.  
Runtimes are:  

<p align="center">
<img src="https://github.com/eyalhagai12/Ex3_OOP/blob/master/images/1000/result.png">
</p> 

# 10,000 Nodes Test  

These tests are run on the graphs G1, G2, G3, 1000Nodes and 10000Nodes.  
The last two are custom graphs and were too big for GitHub.  
All tests were run at once, immediately one after another.  
Runtimes are:  

<p align="center">
<img src="https://github.com/eyalhagai12/Ex3_OOP/blob/master/images/10000/result.png">
</p> 