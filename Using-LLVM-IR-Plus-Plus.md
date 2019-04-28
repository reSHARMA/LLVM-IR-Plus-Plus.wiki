# How to use LLVM IR Plus Plus in your analysis.

* In your pass class override `getAnalysisUsage` by adding `LLVMIRPlusPlus` as a requirement.  
```
class YourPass: public ModulePass{
    ...
    void getAnalysisUsage(AnalysisUsage &AU) const override {
         AU.addRequired<LLVMIRPlusPlusPass>();
    }
};
```
* Include `LLVMIR++.h`
```
#include "LLVMIR++.h"
````
* Getting a map from `Function*` to `GRCfg`
```
FunctionToCFG GRCfg  = getAnalysis<LLVMIRPlusPlusPass>().getCFG();
```

