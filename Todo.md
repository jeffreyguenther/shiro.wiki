# A JuNK drawer of possible things to do
* Language Implementation
    * Subjunctive node with node definitions as subjuncts

            subjunctive node Options[ Option1 ] begin
                node Option1 begin
                // standard port lines
                end
                node Option2 begin
                // standard port lines
                end 
            end
    * Subjuncts with nested subjuncts
    * Simple nested nodes
    * `import` statements
* Change the update mechanism to only update the parts of the parametric system that needs updating
* Visual Programming Environment

    A Grasshopper-esque graphical programming environment

* Transactions
    
    Issue snippets of graph code which specify the changes to the graph. This should take advantage of the declarative nature of the code.
* REPL - commandline and UI component will use a common set of methods.

    It would be cool if this can be in a UI component, so it can be used in future GUI applications. The REPL will also be used to support transactions. [https://github.com/bobbylight/RSyntaxTextArea](RSyntaxTextArea) might be a lightweight library to use. See http://fifesoft.com/rsyntaxtextarea/doc/CustomSyntaxHighlighting.html. NetBeans is also an option, but is more involved. If we go with the NetBeans platform for the Shiro graphical editor, we'll need to go the NetBeans approach. For now, I think RSyntaxTextArea is a simpler solution. 

* Event system

    Allow GUI applications to respond to events in the runtime environment

* Tests

   We eventually need a unit test for as much of the code as makes sense