###1  Compiling the llvm compiler

1. Create and change directory to *llvm-clang-src*  
`   mkdir llvm-clang-src`  
`   cd llvm-clang-src`

2. Download sources of [llvm](http://llvm.org/) and [clang](http://clang.llvm.org/)  
`   wget http://llvm.org/releases/3.2/llvm-3.2.src.tar.gz`  
`   wget http://llvm.org/releases/3.2/clang-3.2.src.tar.gz`  

5. Unpackage downloaded archives  
`   tar zxvf llvm-3.2.src.tar.gz`  
`   tar zxvf clang-3.2.src.tar.gz -C llvm-3.2.src/tools/clang`  

8. Change directory to *llvm-3.2.src* and modify [clang](http://clang.llvm.org/) with [PREDATOR](https://github.com/plasma-umass/Predator) patch  
`   cd llvm-3.2.src`  
`   patch -Np1 < ../../falsesharing/project/compiler/instrumenter.llvm-3.2.patch`  

10. Create and change directory to *llvm-3.2-build*  
`   mkdir -p llvm-3.2-build`  
`   cd llvm-3.2-build`  

12. Preparation to build the compiler  
`../llvm-clang-src/llvm-3.2.src/configure --prefix=/home/tianc/git/llvm-3.2-build/ --sysconfdir=/etc  
--libdir=/home/tianc/git/llvm-3.2-build/lib/llvm --enable-optimized --enable-shared --enable-targets=all  
--disable-assertions --disabl-edebug-runtime --disable-expensive-checks`  

13. Building compiler  
`   make -j8 & make install`  

###2  Compiling the runtime system (library)
1. `cd runtime`
2. `make`

###3  Compiling a program
`$(CLANG DIR)/bin/clang -Wl,$(RUNTIME DIR)/runtime/libdefault64.so -finstrumenter -g test.c
-lpthread -o test`

`$(CLANG DIR)` and `$(RUNTIME DIR)` should be replaced by real directory name.