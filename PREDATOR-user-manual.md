###1  Compiling the llvm compiler

1. `mkdir llvm-clang-src`
2. `cd llvm-clang-src`
3. `wget http://llvm.org/releases/3.2/llvm-3.2.src.tar.gz`
4. `wget http://llvm.org/releases/3.2/clang-3.2.src.tar.gz`
5. `tar zxvf llvm-3.2.src.tar.gz`
6. `tar zxvf clang-3.2.src.tar.gz`
7. `mv clang-3.2.src llvm-3.2.src/tools/clang`
8. `cd llvm-3.2.src`
9. `patch -Np1 < ../../falsesharing/project/compiler/instrumenter.llvm-3.2.patch`
10. `mkdir -p llvm-3.2-build`
11. `mkdir -p llvm-3.2-build`
12. `../llvm-clang-src/llvm-3.2.src/configure --prefix=/home/tianc/git/llvm-3.2-build/ --sysconfdir=/etc --libdir=/home/tianc/git/llvm-
3.2-build/lib/llvm --enable-optimized --enable-shared --enable-targets=all --disable-assertions --disabledebug-
runtime --disable-expensive-checks`
13. `make -j8 & make install`

###2  Compiling the runtime system (library)
1. `cd runtime`
2. `make`

###3  Compiling a program
`$(CLANG DIR)/bin/clang -Wl,$(RUNTIME DIR)/runtime/libdefault64.so -finstrumenter -g test.c
-lpthread -o test`

`$(CLANG DIR)` and `$(RUNTIME DIR)` should be replaced by real directory name.