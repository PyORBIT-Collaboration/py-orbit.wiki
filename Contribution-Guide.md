# &#x1F534; This is a draft of contribution guide all suggestions/corrections  are welcome. 
## Introduction
Py-ORBIT  is an open source code for simulating particle accelerators. More information can be found at [Py-ORBIT website}(https://pyorbit-collaboration.github.io/). The code is organized in several repositories to allow flexibility of development for different institutions. All repositories are placed in one GitHub organization - [PyORBIT-Collaboration](../../). 

## Project structure
The main parts of Py-ORBIT are:
1. [Core](../../py-orbit) contains C++ and Python code that provides core functionality. This part is required for running Py-ORBIT code. 
2. Extensions provide additional functionality that is not required to run simulations. Usually extensions deal with less typical physics processes (e.g. [laser stripping](../../laser-stripping)) or interface Py-ORBIT to other accelerator codes (e.g. [PTC](../../PTC)).
3. Site specific repositories hold code (usually Python scripts) that are specific to particular accelerator installations. 
4. [Examples](../../examples) repository collects different example of Py-ORBIT usage, they can be machine specific or generalized. 
## Contributing to Core
You should contribute to the core if your modification is applicable to general simulation of particle accelerator. 
Examples of possible candidates could be:
+ Modification that deals with simulation of a generic node (RF gap, bending magnet etc).
+ Any bug fix to existing code.
+ Performance improvements.
+ Simulation of specific particle distribution that is of general interest.

Since the core is the most essential part of the code, all contributions has to pass hopefully rigorous checking and testing before merging your code upstream. The only way to to merge your code is creating a pull request. Your pull request has to pass all tests - this is done automatically by continuous integration service. You **cannot push** your changes to *master*.
## Extensions 


[PS](#site-specific-code)
q
q
q
q
q
q












## Site specific code