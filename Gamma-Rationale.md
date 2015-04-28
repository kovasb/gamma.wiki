
* GL programming is very expensive 
  * Complex tradeoffs * Slow Iteration + Startup Cost
  * Complex tradeoffs
    * Perf/quality tradeoffs are very complex
    * Correctness is highly subjective, application and context specific
      * Difficult to predict results without implementing design
    * Constantly evolving with algorithms, hardware, application categories
  * Slow iteration 
    * Getting to solution requires experiments, iteration 
    * Tight coupling everywhere
      * Changes tend to cascade 
      * Hard to develop, test functionality in isolation
      * Hard to abstract, factor functionality
  * Startup Cost
    * Steep learning curve
      * High degree of both essential and incidental complexity
      * Lack of simple, clear, portable examples
    * Lack of off-the-shelf building blocks
      * Lots of frameworks, few libraries

* Root cause: lack of composition and polymorphism in GLSL  
  * Severe language restrictions:
    * inputs and outputs limited to built-in types: primitives, vectors of primitives, matrices
    * polymorphism limited to built in types 
    * shader is a proceedure operating against global variables 
    * no userland notion of modules, namespaces, imports
  * Consequences:
    * Cannot pass functions or function-equivalents (objects with methods, function pointers) into shaders
    * Cannot pass composite data structures, let alone abstract data types
    * Cannot in general split functionality between shaders/modules
    * Cannot define operations in terms of interfaces 
    * Cannot separate shader invocation from shader implementation details

* Goals: Make GLSL simple and let people build whatever abstractions they need
  * Let people insert abstractions that decouple the system 
    * without opinion about what the abstractions should be 
      * contrast with dataflow, "shader graphs" 
  * Value add: Faster iteration, lower startup cost
    * Remove coupling, incidental complexity
    * Enable ecosystem of a la carte libraries
    * Make devs more productive, powerful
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
  * Well-known in Haskell, ML. Early implementation for GLSL by Conal Elliot
  * Use a host language (Clojure) to construct AST of domain language (GLSL)
    * AST is a referentially expression
      * No interaction between separate parts of the tree
      * No bindings, declarations, definitions
  * Compiler transforms AST to executable GLSL string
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
    * Trivial to use any Clojure programming patterns 
    * Easy to reason about metaprogramming: pass AST frags as if they were values
    * No macros necessary, ordinary defn's suffice 
    * Other libs can programmatically reason about shader
  * Disadvantages 
    * Debugging is harder 
    * Hard to get 100% coverage of GLSL
    * Certain optimizations/hacks may be out of reach 