# Expressions 

## Design

Expressions are the basic block of the update/assignment node, it can be of type LHSExpression or RHSExpression.  

Representation of Expression:    

` type (&) base (. / ->) offset`   

Every Expression has following fields:  
* base
```
Type: llvm::Instruction*  
Desc: Points to the corresponding store in LLVM IR
```

* optional
```
Type: llvm::Value* 
Desc: Address of the optional offset
```

* type
```
Type: llvm::Type*   
Desc: Type of the expression
```

* symbol
```
Type: SymbolTypes (simple, pointer, arrow, dot, constant, address)  
Desc: 
   * Symbol Type  Variable pattern
   * simple       x
   * pointer      *x
   * arrow        x -> f
   * dot          x.f
   * constant     0x3546
   * address      &x
```

* functionArg
```
Type: llvm::Value*   
Desc: When the variable is not defined in the given function, it might be a function argument or a global variable. 
It is stored in functionArg
```

