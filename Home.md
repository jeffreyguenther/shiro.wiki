Shiro is a declarative, dataflow language designed to express alternatives in a parametric system.

## Implementing custom multi-functions
1. Implement the multi-function by extending `SFuncBase` or by implementing `SFunc`
2. Register you multi-function with the runtime.
  
  ``` java
  ShiroRuntime rt = new ShiroRuntime();
  rt.getLibrary().registerFunction("MyType" MyType::new)
  ```
3. Run code!