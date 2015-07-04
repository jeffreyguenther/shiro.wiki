Shiro is a declarative, dataflow language designed to express alternatives in a parametric system.

## Writing Shiro

For an introduction to language, read [Language At A Glance](Language at a Glance)

For a complete list of the multi-functions available, visit the [docs](Components).

## Implementing custom multi-functions
1. Implement the multi-function by extending `SFuncBase` or by implementing `SFunc`
2. Register you multi-function with the runtime.
  
  ``` java
  ShiroRuntime rt = new ShiroRuntime();
  rt.getLibrary().registerFunction("MyType" MyType::new)
  ```
3. Run code!