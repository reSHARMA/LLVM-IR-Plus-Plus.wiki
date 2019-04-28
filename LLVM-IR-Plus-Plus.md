# LLVM IR Plus Plus

It is an LLVM out-of-tree pass for abstracting the LLVM IR to a bit higher level such that the classic data flow equations can be directly applied.  
LLVM IR is lower than the subset of three address code used in academia and clang CFG is comparatively high. Instead of lowering the clang CFG we abstracted the higher level information from LLVM IR.  
This is a hacky effort to fulfill the need of Clang IR. Though it is not perfect but works well for quick demonstration of various dataflow analysis that uses bit vector framework.  

We created a CFG with abstracted information and provided various routines for it's easy manipulation. Later we implemented a demand-driven flow-sensitive inter-procedural analysis as a demo.

