Gamma simplifies an essential aspect of graphics programming: shaders. It represents GLSL shader programs as composable Clojurescript data, giving you Clojurescript's power to define and manipulate them.

Graphics shaders are so complex and painful to program by hand that most significant graphics systems use some form of metaprogramming. Typically, they provide a more specific programming model, such as dataflow, that parameterizes the complexity of GLSL. This allows faster programming of a certain pattern or set of patterns, but falls short of providing the user with a substrate they can continue to abstract.

Gamma plays a different game. It simplifies GLSL itself, so that building abstractions on top becomes easy. Instead of imposing its own abstractions, Gamma enables using a powerful tool - Clojurescript - to build what you need. Furthermore, it provides the foundation for these user-land abstractions to interoperate, setting the stage for a la carte graphics libraries. Finally, it allows creating shaders in reponse to input, allowing the graphics pipeline to dictate its own variable names, data formats, and desired computations to GLSL, rather than than other way around.

* GL programming is very expensive 
  * Complex tradeoffs
    * Perf/quality tradeoffs are very complex and evolving
    * Correctness is highly subjective, application and context specific
    * Experimentation/iteration is essential, compounding the following....
  * Iteration very slow 
    * Programming model from the 1950's 
    * Tight coupling everywhere
      * Brittle monoliths the norm
      * Changes tend to cascade 
      * Hard to develop, test functionality in isolation
      * Hard to abstract, factor functionality
  * Startup Cost
    * Steep learning curve
      * Order-of-magnitude worse than typical library 
      * High level of both incidental and essential complexity
    * Lack of off-the-shelf building blocks
      * Lots of frameworks, few libraries

* Root cause: crippled composition and polymorphism in GLSL 
  * Inputs and outputs limited to built-in types
    * Cannot pass behavior (functions, objects)
    * Cannot pass composite datastructures
  * Inputs and outputs are global variables
  * Polymorphism based on concrete types
    * No interfaces, no inheritance 
  * No code sharing between shaders

* Goals: Make GLSL simple and let people build whatever abstractions they need
  * Let people insert abstractions that decouple the system 
    * without opinion about what the abstractions should be 
      * contrast with dataflow, "shader graphs" 
  * Win: Faster iteration, lower startup cost
    * Remove coupling, incidental complexity
    * Enable ecosystem of a la carte libraries
  * Don't innovate in language design! 
    * Don't want to design & implement binding, functions, etc
    * Get it for free and better from existing language (Clojure)
  * Get job done with Vanilla Clojure Programming (TM)
    * No macros, no s-expressions
    * Just data for core API 
  * Nongoals: 
    * Inventing a new language 
    * 3D graphics library 
    * Addressing WebGL/OpenGL APIs beyond GLSL

* Solution: Embedded DSL (EDSL)
  * Well-known in Haskell, ML. Early EDSL for shaders by Conal Elliot, proven for WebGL by Carlos Scheidegger
  * Use a host language (Clojure) to construct AST of domain language (GLSL)
    * AST is a referentially transparent expression
      * No interaction between separate parts of the tree
      * No bindings, declarations, definitions
  * Compiler transforms AST to executable GLSL program string
    * Transform expressions into statements
    * Common subexpression elimination
  * User code constructs the AST
    * Use functions, protocols, datastructures, whatever to build up AST
    * Clojure abstractions stripped away as they execute and return AST
      * Not transpiling Clojure into GLSL.   
  * Affordances 
    * Constructor functions for AST 
    * Pretty printing
    * Escape hatches (TODO)
  * Advantages 
    * Vanilla Clojure Programming (TM) 
    * Mitigates complexities of metaprogramming
    * Other libs can programmatically reason about shader
  * Disadvantages 
    * Unfamiliar: need to stop writing normal GLSL
    * Not an option from C/C++
    * Debugging is harder 
    * Hard to get 100% coverage of GLSL
    * Certain optimizations/hacks may be out of reach 


