Shiro is a declarative, dataflow language designed to express parametric system and to represent alternatives in a parametric system.

# Language Syntax
Port declaration:

    port <portName> <multifunction>

Example:

    port x Value()
 
## Language Features
* Multiple update ports per node
* Nested nodes

# Architecture
* Symbol is an interface for marking marking symbol objects
* Scope is an interface to handle all things path resolution
* Container is an interface to handle nesting and activation of symbols 

### Helpful Reminders
* The dependency graph is used only to determine evaluation order. Path resolution is used to determine the values of expressions and ports.

## Interpreter
Shiro's interpreter requires three passes:

1. Parse / lex the code
2. Generate and store node definitions
3. Generate parametric graph

## Graph Evaluation

Once the graph of ports is created, it is evaluated. The graph is topologically sorted to create a list of nodes. Then each port in the list is evaluated.

[A Messy List of Todos]