# GRCfg: The abstracted control flow graph over LLVM IR
***
There is one CFG per function which is saved in an abstraction of type `FunctionToCFG` which is just a map from `llvm::Function*` to `CFG`.  


## Design

* One LLVM IR instruction per CFG Node
* Every node has a field `abstractedInto`, if the instruction is not yet abstracted then it is set as `ir`

`CFG` has a `StartNode` and a `EndNode`, these are unique entry/exit point in the `CFG`.   


*** 

## How to use?

### Public member functions

* CFG::getStartNode()
```
Returns start node (entry node) of CFG
```

* CFG::getEndNode()
```
Returns end node (exit node) of CFG
```

### Get CGF's exit node

```
FunctionToCFG GRCfg  = getAnalysis<LLVMIRPlusPlusPass>().getCFG();
Function* F; 
CFG* = GRCfg[F];
Node* ExitNode = CFG -> getEndNode();
```

