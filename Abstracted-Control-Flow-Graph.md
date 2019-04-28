# GRCfg: The abstracted control flow graph over LLVM IR
***
There is one CFG per function which is saved in an abstraction of type `FunctionToCFG` which is just a map from `llvm::Function*` to `CFG`.  


## Design

* One LLVM IR instruction per CFG Node
* Every node has a field `abstractedInto`, if the instruction is not yet abstracted then it is set as `ir`

Todo: Design needs refactoring to gracefully handle different types of nodes like calls

`CFG` has a `StartNode` and a `EndNode`, these are unique entry/exit point in the `CFG`.   

CFG Node contains the following fields:

* Inst   
```
Type: Pointer to llvm::Instruction  
Desc: Points to the LLVM IR instruction it is abstracting
```
* LHS
```
Type: Pointer to Expression
Desc: Points to the LHS of assignment instructions  
```
* RHS
```
Type: Pointer to Expression  
Desc: Points to the RHS of assignment instructions  
```
* abstractedInto
```
Type: InstType (ir / update / call)  
Desc: Type in which LLVM IR instruction is abstracted (ir / update / call)  
```
* loc (Todo: Yet to be implemented)
```
Type: integer  
Desc: Line number in source file  
```
* callType
```
Type: CallType (direct / intrinsic / virtual / indirect)  
Desc: Type of the call if the instruction is of call type  
```
* Func
```
Type: Pointer to llvm::Function    
Desc: Points to the function called by the call instruction    
```
* Func
```
Type: Pointer to llvm::Function    
Desc: Points to the function called by the call instruction    
```
* Callee
```
Type: Pointer to Expression  
Desc: Points to expression which statically called the function
```
* Succ, Pred
```
Type: NodeList  
Desc: List of nodes which are successors and predecessors.
```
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

* Node::getSucc()
```
Returns successors
```

* Node::getPred()
```
Returns predecessors
```

### Iterate CFG from entry node

```
FunctionToCFG GRCfg  = getAnalysis<LLVMIRPlusPlusPass>().getCFG();
Function* F; 
CFG* = GRCfg[F];
NodeList WorkList;
Node* StartNode = CFG -> getStartNode();
WorkList.push_back(StartNode);
while(!WorkList.empty()){
  Node* temp = WorkList.back();
  // do sommething on temp
  WorkList.pop();
  for(Node* succ : temp - getSucc()){
    WorkList.push_back(succ);
  }
}
```

