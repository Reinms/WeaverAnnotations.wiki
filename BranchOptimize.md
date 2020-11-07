### Usage
```cs
using WeaverAnnotations.Attributes;
[assembly: BranchOptimize]
```

### Effect
Runs the `MethodBody.OptimizeBranches()` and `MethodBody.OptimizeMacros()` functions from dnlib on all method bodies.
These switch instructions to their short forms whenever possible, which is helpful as a cleanup step after applying a patch that edits method bodies.