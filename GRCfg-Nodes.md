# Nodes of abstracted CFG

The only pseudo node is the exit node with `Inst` as `nullptr`

## Design

Todo: Design needs refactoring to gracefully handle different types of nodes like calls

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