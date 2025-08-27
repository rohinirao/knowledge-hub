## <strong> Core Ruby & OOP </strong> 

1. **Q:** In Ruby, what is everything derived from?<br> **A:** Everything is an object, and all classes inherit from BasicObject.

2. **Q:** Difference between Class and Module?<br>
    **A:** A class can be instantiated and can inherit from one superclass; a module cannot
    be instantiated and is used for mixins/namespacing.
3. **Q:** What’s the difference between include and extend?<br>
    **A:** include adds module methods as instance methods; extend adds them as
    class methods.
4. **Q:** How does prepend differ from include?<br>
    **A:** prepend inserts the module before the class in the method lookup chain, so its
    methods override the class’s.
5. **Q:** How do you define class-level variables and methods?<br>
    **A:** Class variable: @@var; Class method: def self.method_name.
6. **Q:** Difference between private, protected, and public?<br>
    **A:** public – callable from anywhere; protected – callable only by instances of
    the same class hierarchy; private – callable only within the defining object without
    an explicit receiver.
7. **Q:** Can constants be changed in Ruby?<br>
    **A:** Yes, but Ruby will give a warning; constants are not strictly immutable.
8. **Q:** How can you freeze an object?<br>
    **A:** Use obj.freeze; prevents modification of the object (but not necessarily its
    contents if mutable).
9. **Q:** What’s the difference between a shallow and deep copy in Ruby?<br>
    **A:** dup/clone perform shallow copies; deep copies require manual duplication of
    nested objects.
10. **Q:** How do singleton methods work?<br>
    **A:** Methods defined only for a single object’s eigenclass, e.g.,
    obj = "Hi"
   def obj.shout; upcase; end

##  <strong> Blocks, Procs, and Lambdas </strong> 

11. **Q:** Difference between block, proc, and lambda?<br>
    **A:** Block – anonymous chunk of code; Proc – object form of block, loose argument
    checking; Lambda – strict argument checking, different return behavior.
12. **Q:** How to check if a method received a block?<br>
    **A:** block_given?
13. **Q:** How do you convert a block to a proc?<br>
    **A:** Using &block.
14. **Q:** What’s the return behavior difference between Proc and Lambda?
    **A:** lambda returns to the calling method; proc returns from the enclosing scope.
15. **Q:** How to pass a method as a block?<br>
    **A:** &method(:method_name).

# <strong>  Metaprogramming </strong> 

16. **Q:** What does method_missing do?<br>
    **A:** Catches calls to undefined methods; often used for dynamic behavior.
17. **Q:** Why should respond_to_missing?<br> be used with method_missing?<br>
    **A:** To ensure respond_to? works correctly for dynamically handled methods.
18. **Q:** How do you dynamically define methods?<br>
    **A:** define_method(:name) { ... }.
19. **Q:** What’s send vs public_send?<br>
    **A:** send calls methods regardless of visibility; public_send only calls public
    methods.


20. **Q:** What’s an open class in Ruby?<br>
    **A:** The ability to reopen and modify existing classes at runtime.
21. **Q:** What’s the difference between class_eval and instance_eval?<br>
    **A:** class_eval evaluates code in class context (adds instance methods);
    instance_eval changes self to a specific object (adds singleton methods).
22. **Q:** How do you list all methods of an object?<br>
    **A:** obj.methods (or public_methods, etc.).

##  <strong> Memory & Performance </strong> 

23. **Q:** Difference between Symbols and Strings?<br>
    **A:** Symbols are immutable and reused; Strings are mutable and allocated anew
    unless frozen.
24. **Q:** How to reduce memory usage when creating many identical strings?<br>
    **A:** Use symbols or frozen strings ("abc".freeze).
25. **Q:** What’s Ruby’s garbage collector?<br>
    **A:** A mark-and-sweep GC with generational support (in MRI).
26. **Q:** How to measure memory allocation in Ruby?<br>
    **A:** Use ObjectSpace or gems like memory_profiler.
27. **Q:** How to implement lazy iteration?<br>
    **A:** Use Enumerator::Lazy.

##  <strong> Enumerables & Iteration </strong> 

28. **Q:** How to make a class Enumerable?<br>
    **A:** Include Enumerable and define each.
29. **Q:** Difference between map and each?<br>
    **A:** map returns a new array; each returns the original object.


30. **Q:** What’s the difference between select and reject?<br>
    **A:** select keeps truthy matches; reject removes truthy matches.
31. **Q:** What are bang methods?<br>
    **A:** Methods that mutate in place (map!, sort!) and often return nil if no change.
32. **Q:** How to chain infinite sequences?<br>
    **A:** Use Enumerator or lazy enumerators.

##  <strong> Equality & Comparison </strong> 

33. **Q:** Difference between ==, eql?, and equal??<br>
    **A:** == – value equality; eql? – value and type; equal? – object identity.
34. **Q:** How to define custom equality?<br>
    **A:** Override == and eql?, and also hash for hash-based collections.
35. **Q:** What’s the <=> operator?<br>
    **A:** Spaceship operator for comparison; returns -1, 0, 1; used by Comparable.
36. **Q:** How to sort custom objects?<br>
    **A:** Implement <=> or provide a block to sort_by.

# <strong> Error Handling </strong>

37. **Q:** Difference between raise and fail?<br>
    **A:** Functionally the same, but fail is preferred for exceptions inside rescue
    clauses.
38. **Q:** How to define a custom exception?<br>
    **A:** Subclass StandardError.
39. **Q:** When does ensure run?<br>
    **A:** Always, regardless of exceptions.


40. **Q:** What’s the difference between rescuing Exception vs StandardError?<br>
    **A:** Exception catches all errors, including system exit signals; StandardError
    catches typical application errors.

##  <strong> Modern Ruby Features </strong> 

41. **Q:** What is pattern matching in Ruby?<br>
    **A:** Structured data matching with case/in.
42. **Q:** What are numbered block parameters?<br>
    **A:** _1, _2, etc., available when a block has no explicit parameters.
43. **Q:** What is an endless method definition?<br>
    **A:** def double(x) = x * 2.
44. **Q:** What are Ractors?<br>
    **A:** Ruby’s actor-model concurrency for parallel execution.
45. **Q:** What’s the Fiber scheduler?<br>
    **A:** An async I/O framework hook for cooperative concurrency.

## <strong>  Miscellaneous </strong> 

46. **Q:** How to introspect a class’s ancestors?<br>
    **A:** ClassName.ancestors.
47. **Q:** How to check method lookup path?<br>
    **A:** obj.singleton_class.ancestors or obj.class.ancestors.
48. **Q:** What’s the default value of an uninitialized instance variable?<br>
    **A:** nil.
49. **Q:** How does autoload work?<br>
    **A:** Loads a constant from a file only when it’s first referenced.
50. **Q:** How does require differ from load?<br>
    **A:** require loads once and caches; load reloads every time.


## <strong> Ruby Fundamentals & Syntax </strong> 

51. **Q:** What is the difference between load, require, and require_relative?<br>
    **A:** load runs a file every time; require runs it once and caches;
    require_relative loads relative to the current file’s directory.
52. **Q:** How do you alias a method in Ruby?<br>
    **A:** Using alias or alias_method.
53. **Q:** What does undef do in Ruby?<br>
    **A:** Removes a method definition from a class/module.
54.**Q:** How can you reopen a core class to add functionality?<br>
  **A:** By simply re-defining it:
    
  class String; def shout; upcase + "!"; end; end
55. **Q:** What’s the difference between %w and %W?<br>
  **A:** %w creates an array of strings without interpolation; %W allows interpolation.
56. **Q:** What is %i and %I in Ruby?<br>
  **A:** %i creates an array of symbols without interpolation; %I allows interpolation.
57. **Q:** What’s the difference between ?a and "a"?<br>
  **A:** ?a returns a single-character string in Ruby 2+, previously it returned the
  character’s ASCII code in Ruby 1.8.
58. **Q:** How do you create a heredoc string?<br>
  **A:**
  str = <<~TEXT
  This is a
  multi-line string
  TEXT
59. **Q:** What’s the difference between single and double quotes in Ruby?<br>
  **A:** Double quotes support string interpolation and escape sequences; single quotes
don’t.
60. **Q:** How do you convert a string to a symbol and vice versa?<br>
    **A:** "abc".to_sym and :abc.to_s.

#  <strong> Variables & Scope </strong> 

61. **Q:** What are Ruby variable types by prefix?<br>
    **A:** $ – global, @ – instance, @@ – class, no prefix – local.
62. **Q:** What is a constant lookup path in Ruby?<br>
    **A:** Ruby searches in the current scope, then enclosing modules/classes, then
    top-level Object.
63. **Q:** What is lexical scope in Ruby?<br>
    **A:** Variables are resolved based on where code is defined, not where it’s called.
64. **Q:** What does self refer to in different contexts?<br>
    **A:** In an instance method – the instance; in a class method – the class; in the
    top-level – main.
65. **Q:** How do you make a constant private?<br>
    **A:** Use private_constant :CONST_NAME.

#  <strong> Methods & Parameters </strong> 

66. **Q:** What is method overloading in Ruby?<br>
    **A:** Ruby doesn’t support traditional overloading; you can use optional arguments or
    variable arguments (*args, **kwargs).
67. **Q:** How do keyword arguments work in Ruby 3?<br>
    **A:** They are fully separated from positional arguments.
68. **Q:** What’s the splat operator * used for in method definitions?<br>
    **A:** To gather multiple arguments into an array.
69. **Q:** What’s the double-splat ** operator?<br>
    **A:** Gathers keyword arguments into a hash.
70. **Q:** How do you define default arguments?<br>
    **A:** def greet(name = "Guest").


#  <strong> Metaprogramming & Reflection </strong> 

71. **Q:** What is binding in Ruby?<br>
    **A:** Captures the execution context (variables, self) for evaluation later.
72. **Q:** How to evaluate Ruby code dynamically?<br>
    **A:** Using eval (unsafe for untrusted input).
73. **Q:** What’s const_get and const_set?<br>
    **A:** Retrieve or set a constant by name dynamically.
74. **Q:** How do you check if a class includes a module?<br>
    **A:** ClassName.include?(ModuleName).
75. **Q:** What’s the difference between ancestors and included_modules?<br>
    **A:** ancestors includes the class itself; included_modules doesn’t.
76. **Q:** How to hook into object creation?<br>
    **A:** Override initialize or define self.new.
77. **Q:** What is method(:name) used for?<br>
    **A:** Returns a Method object for later invocation.
78. **Q:** How do refinements work in Ruby?<br>
    **A:** Temporary, scoped modifications to classes via using.
79. **Q:** How to hook into method calls for logging/debugging?<br>
    **A:** Use TracePoint or override methods.
80. **Q:** How do you make methods undefined?<br>
    **A:** Use remove_method or undef_method.

#  <strong> Concurrency & Threads </strong> 

81. **Q:** Does MRI Ruby run threads in parallel?<br>
    **A:** No, due to the GIL; concurrency is cooperative, but I/O can run in parallel.
82. **Q:** How to synchronize threads?<br>
    **A:** Use Mutex.
83. **Q:** What’s the difference between a Fiber and a Thread?<br>
    **A:** Fiber is cooperative, manually yielding; Thread is preemptive (subject to GIL in
    MRI).
84. **Q:** How to schedule periodic tasks in Ruby?<br>
    **A:** Use sleep in loops, or libraries like rufus-scheduler.
85. **Q:** How to pass data between threads?<br>
    **A:** Use Queue or thread-safe structures.

# <strong> File & IO </strong>

86. **Q:** How do you read a file into a string?<br>
    **A:** File.read("file.txt").
87. **Q:** How do you iterate over lines in a file?<br>
    **A:** 
    ``` 
      File.foreach("file.txt") { |line| ... }
    ```
88. **Q:** How to write to a file?<br>
    **A:** File.write("file.txt", "content").
89. **Q:** What’s the difference between IO.read and File.read?<br>
    **A:** File is a subclass of IO specialized for file handling.
90. **Q:** How do you check if a file exists?<br>
    **A:** File.exist?("path").

# <strong> Advanced & Edge Cases </strong> 

91. **Q:** What happens if you call super without arguments?<br>
    **A:** Passes all arguments received to the superclass method.
92. **Q:** What happens if you call super() with empty parentheses?<br>
    **A:** Calls the superclass method with no arguments.
93. **Q:** What’s the difference between dup and clone?<br>
    **A:** clone copies the frozen state and singleton methods; dup doesn’t.
94. **Q:** How do default hash values work?<br>
    **A:** 
    ``` 
    Hash.new("default") 
    ``` 
    shares the same object; better: 
    ``` Hash.new { |h, k|
        h[k] = "default" }.
    ```
95. **Q:** How do ranges work in Ruby?<br>
    **A:** .. is inclusive, ... is exclusive of the last element.
96. **Q:** How do you turn a range into an array?<br>
    **A:** (1..5).to_a.
97. **Q:** How does case equality work?<br>
    **A:** Uses the === operator, which classes/modules can override.
98. **Q:** How does === differ from ==?<br>
    **A:** === is used in case statements for pattern matching semantics.
99. **Q:** What does tap do in Ruby?<br>
    **A:** Yields the object to a block, then returns the object.
100. **Q:** What does then do in Ruby?<br>
    **A:** Similar to tap but returns the block’s result instead of the object.


