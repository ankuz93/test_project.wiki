At the moment I have to detect a false sharing in the system Tbricks.

![](http://forexmagnates.com/wp-content/uploads/2013/04/tbricks.gif)  

_Tbricks - software for algorithmic  
trading on electronic exchanges_  
http://www.tbricks.com/

***

There are tools to detect false sharing in multithreaded applications.
The first candidate was chosen [PREDATOR](https://github.com/plasma-umass/Predator).  

[PREDATOR](https://github.com/plasma-umass/Predator) relies [clang](http://clang.llvm.org/) to perform instrumentation the source code at compilation. It traverses all functions one by one and searches for memory accesses to global and heap variables. For each memory access, [PREDATOR](https://github.com/plasma-umass/Predator) inserts a function call to invoke the runtime system with the memory access address and access type (read or write).

[User Manual](https://github.com/ankuz93/test_project/wiki/PREDATOR-user-manual)

The system Tbricks was instrumented by [PREDATOR](https://github.com/plasma-umass/Predator).
I have to create the load on the instrumented system now to find a false sharing.