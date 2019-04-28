# The LLVM IR instructions which are already abstracted 

## Assignment

These types of statement can be categorized on the basis of distinct Left and Right hand side expressions.  

`LHS = RHS`  

These statement are abstracted to `Expression *LHS, *RHS`.

## Calls

Calls are further divided into direct, indirect, virtual and intrinsic calls.   
Todo: Handle indirect calls

`CallType callType` can be either of direct / indirect / virtual / intrinsic   
`Function* Func` is a pointer to the function being called.    
`Expression* Callee` is a pointer to the Expression which is calling the function eg `s` in `s -> area()`


