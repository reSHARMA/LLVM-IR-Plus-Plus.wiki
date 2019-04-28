## Dependencies
* LLVM and Clang (debug build for viewing the analysis logs)

## Building

```sh
$ git clone https://github.com/reSHARMA/LLVM-IR-Plus-Plus.git
$ cd LLVM-IR-Plus-Plus
$ CC="path to your clang"
$ OPT="path to llvm opt"
$ mkdir build && cd build
$ cmake ..
$ make 
```

## Running with opt

```sh
$ $CC -O0 -Xclang -disable-O0-optnone -g -S -emit-llvm -o test.bc test.cpp
$ $OPT -instnamer -p -load build/*/*LLVMIRPlusPlus* -llvmir++  -debug-only=llvmir++ test.bc > /dev/null
```
