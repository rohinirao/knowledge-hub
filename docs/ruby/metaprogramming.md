# Metaprogramming and Dynamic Features

### What is Ruby Metaprogramming?
Metaprogramming is "code that writes code" - the ability for programs to treat code as data that can be generated, modified, or introspected at runtime. Ruby is particularly powerful for metaprogramming. 

<p> How These Concepts Fit In</p>
method_missing is Classic Metaprogramming:

1. It allows you to define behavior for methods that don't exist yet
2. You're essentially writing code that generates method behavior dynamically
3. It's runtime method creation based on the method name being called

<p> Method Lookup Chain Enables Metaprogramming:</p>

1. Understanding the lookup chain is crucial for effective metaprogramming
2. It lets you strategically place code at different levels (modules, classes, singleton methods)
3. You can intercept and modify method calls at various points in the chain

Other Ruby Metaprogramming Techniques
These concepts are part of a larger metaprogramming toolkit:

```
# Define methods dynamically
define_method(:dynamic_method) { "I was created at runtime!" }

# Modify classes at runtime  
String.class_eval do
  def reverse_words
    split.reverse.join(' ')
  end
end

# Hook into class/module creation
def self.included(base)
  base.extend(ClassMethods)
end

# Evaluate code from strings
eval("puts 'Hello from a string!'")
```

### Method Definition at Runtime
```
class User
  # Define methods dynamically
  [:name, :email, :age].each do |attr|
    define_method(attr) do
      instance_variable_get("@#{attr}")
    end
    
    define_method("#{attr}=") do |value|
      instance_variable_set("@#{attr}", value)
    end
  end
end

user = User.new
user.name = "John"
puts user.name # "John"

```

``` define_method is a Ruby method that creates a new instance method at runtime. ``` </br>
``` For  attr = :name , this creates a method called name ``` </br>
``` The method body uses instance_variable_get("@name") to retrieve the value. ``` </br>
``` instance_variable_get is a Ruby method that gets the value of an instance variable by name ```

The methods don't exist until the class is loaded and the each loop runs, creating them dynamically based on the array contents. 


### method_missing for Dynamic Behavior
```
class Configuration
  def initialize
    @settings = {}
  end
  
  def method_missing(method_name, *args)
    if method_name.to_s.end_with?('=')
      # Setter method
      key = method_name.to_s.chomp('=')
      @settings[key] = args.first
    else
      # Getter method
      @settings[method_name.to_s]
    end
  end
  
  def respond_to_missing?(method_name, include_private = false)
    true # We can handle any method
  end
end

config = Configuration.new
config.database_url = "postgres://localhost/myapp"
config.api_key = "secret123"
puts config.database_url # "postgres://localhost/myapp"
```

``` method_missing is called when Ruby can’t find a method. ```


### Method Lookup Chain
```
module Walkable
  def walk
    "I can walk"
  end
end

class Animal
  include Walkable
  
  def speak
    "Some sound"
  end
end

class Dog < Animal
  def speak
    "Woof!"
  end
end

dog = Dog.new
puts dog.ancestors # Method lookup chain
[Dog, Animal, Walkable, Object, Kernel, BasicObject]
```

<strong>The Lookup Order: For an Animal object, Ruby searches for methods in this order: </strong>

1. The object's singleton methods (if any)
2. The Animal class
3. The Walkable module (inserted by include)
4. Object class
5. Kernel module
6. BasicObject class