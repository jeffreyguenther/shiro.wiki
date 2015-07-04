# The Language at a Glance

Before diving into the formal description of the language, I want to provide
you with an example to give you a taste of Shiro. Shiro is designed to allow you
to easily start to express a solution. As your solution becomes more complicated,
it provides you with tools to structure your work so it is easier to understand.

Let's start with the simplest statement in Shiro.

```
3
```

This is the literal representing the integer 3. Shiro has literals for doubles,
integers, booleans, and strings.

```
3   // positive literal integer
-4  // negative literal integer
3.3434   // positive literal double
-4.33  // negative literal double
"Hello World!" // literal string
true  // literal boolean value
false // literal boolean value
```

Each of these literals is a multi-function that returns itself. You can create
create a variable, or a _named port_ by declaring the multi-function with
a name.

```
a Double(100.0)
```

This statement creates a port named 'a' of type `Double`. With literals
and named ports, you can write expressions.

```
a Double(11.0)
a + 7
```

Expressions can be written using infix notation or in explicit dataflow form.

```
a Double(11.0)
sum Add(a, 7)
```

These expressions are equivalent with the one different that declaring the `Add`
multi-function requires me to give it a name. I chose `sum`. Being able to
write expressions in infix notation is helpful when you want to use an expression
to modify the value of an argument.

```
a Double(11.0)
result Power(a + 1, 2)
```

Expressions follow the standard BEDMAS rules with the exception that there is no
exponent expression. 2^3 is not a valid expression in Shiro. You must
explicitly declare the `Power` multi-function.

With literals, expressions, and named ports, you can define complete graphs that
will execute. While it is easy to declare a graph this way, you will quickly
discover you want to organize your code in better ways. Nodes provide you with a
way to modularize your code. Nodes allow you to encapsulate subgraphs in named
containers. For example, a box is defined.

```
  node Box begin
    input length Double
    input width Double
    input height Double
  end
```

In this statement a node `Box` is defined. It declares three ports each
marked as an input. `input` is an access modifier. There are three access
modifiers in Shiro: `input` which allows the port to be read from and
set, `output` which allows the port only to be read from, and a port
declaration without any modifier making it private and only accessible within
the node.

```
  node Box begin
    input length Double
    input width Double
    input height Double
    output volume Double( length * width * height)
  end
```

`Box` is only a node definition. To use it we must create an instance. To
create an instance, we use the **production operator**
\texttt{-\textgreater}, which similar to the `new` keyword in Java. This
statement creates an instance of `Box` called `b` and it's inputs
are assigned values.

```
  Box -> b 
  b.length(100.0) 
  b.width(20.0) 
  b.height(7.0)
```

To assign values to each of `b`'s input ports, the ports are accessed
using dot notation. We refer to this sequence of dots and port identifiers as a
**path**. Paths are resolved by the interpreter to the correct port during
execution. Keep this point in mind. It plays an important role in how Shiro is
evaluated, which we will examine in more detail in \ref{sec:instantiate_graph}.

It is also possible instantiate and initialize ports in one line. Values can be
set using named arguments or as a list of arguments. When a list of arguments is
provided values are assigned to the input ports in the order declared.

```
  Box -> b(width: 20.0, length: 100.0, height: 7.0) // notice width is provided before length
  Box -> b(100.0, 20.0, 7.0)
  // these lines are equivalent
```

Let's finish our example by using what we have learned:

```
  node Box begin
    input length Double
    input width Double
    input height Double
    output volume Double( length * width * height)
  end
  
  Box -> b(width: 20.0, length: 100.0, height: 7.0)
  cost Double(b.volume * 12.0)
```

We create an instance of `Box` and use it's volume to calculate the cost
for the box. 

Now, imagine a scenario where you want to calculate the cost of digging a
swimming pool and the excavation company charges you by the volume of dirt they
dig. You want to calculate the cost of pools of three different depths. You are
certain of the pools length and width as you are limited by the space in your
backyard.

```
node Box begin
    input length Double(20.0)
    input width Double(36.5)
    input height Double
    output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end

aList List(3.0, 10.0, 15.0)
result Map(aList, Box, @height, @volume)

costs Map(result, Cost, @volume, @cost)
```

We modify our `Box` definition by setting values for `length` and
`width` when we declare them. As long as we declared our ports with
values (called **default values**), we can use the node definition as a
reference.

Next, create a list of input values called `aList`. We use `Map`
to compute the new list. `Map` is a multi-function provided by the
standard library that takes four arguments. The first argument is the list to
process. The second is the reference to the node to use in the computation.
`Box` is a \texttt{literal reference} and tells map to create an instance
of `Box` for each element in the list. The next two arguments are
**literal selectors** and tell `Map` which input of `Map` to
assign the list value. Here the list element is being assigned to
`height`. The value of `volume` is stored in the list after
evaluation. This approach allows the programmer to control which value of the
node is used as the output if the node has more than one output. The result of
running this program is `[2190.0, 7300.0, 10950.0]`.

So far in this section you have learned how to create a simple parametric
system. With the introduction of `Map`, you have seen how Shiro extends a
traditional parametric system to support lambdas, or closures, a feature common
in many programming languages such as Ruby, Javascript, and Java.

With this foundation, we can explore what makes Shiro different from other
parametric systems. All of the examples, we have worked through so far have had
one thing in common; they specify a single solution. Even though the programs
may have multiple outputs, or result in lists, they represent the result of a
single set of parameters and connections, a single state. Shiro allows you to
represent multiple sets of parameters and connections, or states in the same
program. In the next example, I will show you how.

Recall in our previous example how we said you could only use one footprint for
your pool. Let's lift this constraint and explore several different lengths and
widths for the pool. Instead, this time we'll constrain the depth of the pool to
10.0, deep enough for diving. We start with the definitions of `Box` and 
`Cost`:

```
node Box begin
  input length Double
  input width Double
  input height Double
  output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end
```

We will use `Box` to calculate the volume of the pool and `Cost`
to determine the cost of the excavation. Because the layout of the pool is what
we're exploring, let's a node to encapsulate the layout of a pool. 

```
node Layout begin
  input width Double
  output length Double
end

node Box begin
  input length Double
  input width Double
  input height Double
  output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end
```

Next, we'll need a way to represent the pool layouts we want to explore. We
could represent the layouts with a list as we did with the pool depths earlier;
however, this time we want our program to represent the calculations for a
single pool, not a collection of pools. To do this we need to add a node with
`options`, also referred to as a **subjunctive node**, where the
options are called **subjuncts**.

```
node Layout begin
  input width Double
  output length Double
end

node Pool[basin] begin
  option Layout -> singleLane(width: 10.0, length: 30.0)
  option Layout -> basin(width: 20.0, length: 20.0)
  option Layout -> olympic(width: 25.0, length: 30.0)
end
 
node Box begin
  input length Double
  input width Double
  input height Double
  output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end
```

We define the node `Pool` to represent the pool in our program. What is
a pool? It's a layout. When we define options, we are saying to the interpreter, 
``I have an object called `Pool' and it can have one three states, each a different
layout.'' This allows us to write our program with respect to a single pool and
still make it easy to determine which layout we want calculate.

```
node Layout begin
  input width Double
  output length Double
end

node Pool[basin] begin
  option Layout -> singleLane(width: 10.0, length: 30.0)
  option Layout -> basin(width: 20.0, length: 20.0)
  option Layout -> olympic(width: 25.0, length: 30.0)
end
 
node Box begin
  input length Double
  input width Double
  input height Double
  output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end
```

We instantiate a `Layout` node for each pool configuration. Instantiating
a node inside of a node creates a **nested node**. `Pool[basin]`
defines the default option for `Pool`. Defining a default option informs
the interpreter which option to choose if none is specified in a state
declaration.

```
node Layout begin
  input width Double
  output length Double
end

node Pool[basin] begin
  option Layout -> singleLane(width: 10.0, length: 30.0)
  option Layout -> basin(width: 20.0, length: 20.0)
  option Layout -> olympic(width: 25.0, length: 30.0)
end
 
node Box begin
  input length Double
  input width Double
  input height Double
  output volume Double( length * width * height)
end

node Cost begin
  input volume Double
  output cost Double(volume * 12.0)
end

graph poolCosts begin
  Pool -> pool
  Box -> b(length: pool.active.length, width: pool.active.width, height: 10.0)
  Cost -> c(b.volume)
end

state singleLane begin
  graph poolCosts
  pool[singleLane]
end

state basin begin
  graph poolCosts
  pool[basin]
end

state olympic begin
  graph poolCosts
  pool[olympic]
end
```

In previous examples, we have been using the default graph, the graph the
interpreter uses when there is no graph statement wrapping the commands to build
a graph. In this example, we use an explicit graph statement
`graph poolCosts begin ... end` to make it easier to refer to the graph
in the state statements. 

We define three states, one for each pool layout. We tell each state which graph
to use (You could have many graphs defined in the file.) and set the active
option `pool[&lt; name &gt;]`. When the state is evaluated,
the paths `pool.active.length` and `pool.active.width` are
resolved to the active option. Altogether, we have a program to
compute the cost of a single pool layout and the three possible pool designs.
