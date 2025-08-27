## **Eigenclasses (Singleton Classes)**

A **Singleton class** in Ruby is a special hidden class that belongs to a specific object instance. It allows you to define methods that are unique to that particular object, rather than being shared by all instances of the class.

### Key Concepts

Every object in Ruby has its own singleton class (also called eigenclass or metaclass). When you define methods on a specific object, those methods go into that object's singleton class.

### Simple Example

```ruby
# Regular class
class Person
  def initialize(name)
    @name = name
  end
  
  def greet
    "Hello, I'm #{@name}"
  end
end

# Create two instances
john = Person.new("John")
jane = Person.new("Jane")

# Add a method to john's singleton class only
def john.special_greeting
  "I'm special John!"
end

# Now john has an extra method that jane doesn't have
puts john.greet           # "Hello, I'm John"
puts john.special_greeting # "I'm special John!"

puts jane.greet           # "Hello, I'm Jane"
# puts jane.special_greeting # This would cause an error!
```

### Alternative Syntax

You can also define singleton methods using these approaches:

```ruby
person = Person.new("Bob")

# Method 1: Direct definition (shown above)
def person.method_one
  "Method one"
end

# Method 2: Using singleton class syntax
class << person
  def method_two
    "Method two"
  end
  
  def method_three
    "Method three"
  end
end

# Method 3: Using define_singleton_method
person.define_singleton_method(:method_four) do
  "Method four"
end

puts person.method_one    # "Method one"
puts person.method_two    # "Method two"
puts person.method_three  # "Method three"
puts person.method_four   # "Method four"
```

### Class Methods Are Singleton Methods

Interestingly, class methods in Ruby are actually singleton methods on the class object:

```ruby
class MyClass
  # This is a singleton method on the MyClass object
  def self.class_method
    "I'm a class method"
  end
end

# These are equivalent:
class << MyClass
  def another_class_method
    "Another class method"
  end
end

puts MyClass.class_method         # "I'm a class method"
puts MyClass.another_class_method # "Another class method"
```

### Practical Use Case

Singleton methods are useful when you need to customize behavior for specific instances:

```ruby
class DatabaseConnection
  def initialize(host)
    @host = host
  end
end

production_db = DatabaseConnection.new("prod.example.com")
test_db = DatabaseConnection.new("test.example.com")

# Add special logging only to production database
def production_db.connect
  puts "IMPORTANT: Connecting to production!"
  # connection logic here
end

def test_db.connect
  puts "Connecting to test environment"
  # connection logic here
end
```

This way, each database connection can have its own specialized behavior without affecting other instances or the base class.

## **Include vs Extend**

**Include** and **Extend** are both ways to add module functionality to classes in Ruby, but they work differently in terms of where the methods become available.

### Key Differences

- **`include`**: Adds module methods as **instance methods**
- **`extend`**: Adds module methods as **class methods**

### Simple Example

```ruby
module Greetings
  def say_hello
    "Hello from #{self}"
  end
  
  def say_goodbye
    "Goodbye from #{self}"
  end
end

class Person
  include Greetings  # Methods become instance methods
end

class Robot
  extend Greetings   # Methods become class methods
end
```

### Using Include (Instance Methods)

```ruby
# With include, methods are available on instances
person = Person.new
puts person.say_hello    # "Hello from #<Person:0x...>"
puts person.say_goodbye  # "Goodbye from #<Person:0x...>"

# But NOT on the class itself
# Person.say_hello  # This would cause an error!
```

### Using Extend (Class Methods)

```ruby
# With extend, methods are available on the class itself
puts Robot.say_hello    # "Hello from Robot"
puts Robot.say_goodbye  # "Goodbye from Robot"

# But NOT on instances
robot = Robot.new
# robot.say_hello  # This would cause an error!
```

### More Practical Example

```ruby
module Debuggable
  def debug_info
    "Debug: #{self.class} - #{self}"
  end
  
  def log_method_call(method_name)
    puts "Calling #{method_name} on #{self}"
  end
end

# Include: instance-level debugging
class User
  include Debuggable
  
  def initialize(name)
    @name = name
  end
  
  def login
    log_method_call(:login)
    puts "#{@name} logged in"
  end
end

# Extend: class-level debugging  
class DatabaseConnection
  extend Debuggable
  
  def self.connect
    log_method_call(:connect)
    puts "Connected to database"
  end
end

# Usage
user = User.new("Alice")
puts user.debug_info        # "Debug: User - #<User:0x...>"
user.login                  # "Calling login on #<User:0x...>"
                           # "Alice logged in"

puts DatabaseConnection.debug_info  # "Debug: Class - DatabaseConnection"
DatabaseConnection.connect          # "Calling connect on DatabaseConnection"
                                   # "Connected to database"
```

### Using Both Include and Extend

You can use both in the same class:

```ruby
module Utilities
  def format_text(text)
    text.upcase
  end
end

class Document
  include Utilities  # Instance method
  extend Utilities   # Class method
  
  def initialize(content)
    @content = content
  end
end

# Now available as both instance and class methods
doc = Document.new("hello")
puts doc.format_text("world")        # "WORLD" (instance method)
puts Document.format_text("class")   # "CLASS" (class method)
```

### Extend on Specific Objects

You can also extend individual objects:

```ruby
module Special
  def special_power
    "I have special powers!"
  end
end

regular_string = "hello"
magic_string = "abracadabra"

# Extend only the magic_string object
magic_string.extend(Special)

puts magic_string.special_power  # "I have special powers!"
# regular_string.special_power   # This would cause an error!
```

**Memory Aid**

- **Include** → **Instance** (both start with "I")
- **Extend** → **cLass** (think "Extend to the cLass level")

This distinction is crucial for understanding how Ruby's module system works and choosing the right approach for your specific needs.

## **Super Keyword**

The **`super`** keyword in Ruby is used to call the parent class's method with the same name from within a child class method. It's a powerful way to extend or modify inherited behavior.

**Basic Concept**

When you override a method in a child class, `super` lets you call the original method from the parent class and then add your own functionality.

### Simple Example

```ruby
class Animal
  def initialize(name)
    @name = name
    puts "Creating an animal named #{@name}"
  end
  
  def speak
    puts "#{@name} makes a sound"
  end
end

class Dog < Animal
  def initialize(name, breed)
    super(name)  # Calls Animal's initialize with name
    @breed = breed
    puts "This is a #{@breed}"
  end
  
  def speak
    super  # Calls Animal's speak method
    puts "#{@name} barks: Woof! Woof!"
  end
end

# Usage
dog = Dog.new("Buddy", "Golden Retriever")
# Output:
# Creating an animal named Buddy
# This is a Golden Retriever

dog.speak
# Output:
# Buddy makes a sound
# Buddy barks: Woof! Woof!
```

### Different Ways to Use Super

### 1. `super` with no arguments
Automatically passes all current method arguments to the parent method:

```ruby
class Vehicle
  def start_engine(fuel_type, temperature)
    puts "Starting engine with #{fuel_type} at #{temperature}°C"
  end
end

class Car < Vehicle
  def start_engine(fuel_type, temperature)
    puts "Checking car systems..."
    super  # Passes fuel_type and temperature automatically
    puts "Car is ready to drive!"
  end
end

car = Car.new
car.start_engine("gasoline", 20)
# Output:
# Checking car systems...
# Starting engine with gasoline at 20°C
# Car is ready to drive!
```

### 2. `super()` with empty parentheses
Calls the parent method with NO arguments:

```ruby
class Parent
  def greet(message = "Hello")
    puts "Parent says: #{message}"
  end
end

class Child < Parent
  def greet(message)
    puts "Child preparing to greet..."
    super()  # Calls parent's greet with no arguments (uses default)
    puts "Child finished greeting"
  end
end

child = Child.new
child.greet("Hi there")
# Output:
# Child preparing to greet...
# Parent says: Hello
# Child finished greeting
```

### 3. `super(specific_args)` with specific arguments
Calls the parent method with only the arguments you specify:

```ruby
class Calculator
  def calculate(a, b, operation = :add)
    case operation
    when :add then a + b
    when :subtract then a - b
    end
  end
end

class AdvancedCalculator < Calculator
  def calculate(a, b, operation = :add)
    puts "Advanced calculation starting..."
    result = super(a, b, operation)  # Pass specific arguments
    puts "Result: #{result}"
    result
  end
end

calc = AdvancedCalculator.new
calc.calculate(10, 5, :subtract)
# Output:
# Advanced calculation starting...
# Result: 5
```

### Practical Example: Employee Management

```ruby
class Employee
  def initialize(name, salary)
    @name = name
    @salary = salary
  end
  
  def work
    puts "#{@name} is working"
  end
  
  def monthly_pay
    @salary
  end
  
  def details
    "Employee: #{@name}, Salary: $#{@salary}"
  end
end

class Manager < Employee
  def initialize(name, salary, team_size)
    super(name, salary)  # Call parent's initialize
    @team_size = team_size
  end
  
  def work
    super  # Call parent's work method
    puts "#{@name} is also managing #{@team_size} people"
  end
  
  def monthly_pay
    base_pay = super  # Get the base salary
    bonus = base_pay * 0.2  # 20% bonus for managers
    base_pay + bonus
  end
  
  def details
    base_details = super  # Get parent's details
    "#{base_details}, Team Size: #{@team_size}, Role: Manager"
  end
end

# Usage
manager = Manager.new("Alice", 5000, 8)

manager.work
# Output:
# Alice is working
# Alice is also managing 8 people

puts "Monthly pay: $#{manager.monthly_pay}"
# Output: Monthly pay: $6000.0

puts manager.details
# Output: Employee: Alice, Salary: $5000, Team Size: 8, Role: Manager
```

### Super with Modules

`super` also works with modules:

```ruby
module Loggable
  def save
    puts "Logging: Save operation started"
  end
end

class Document
  include Loggable
  
  def save
    puts "Saving document to file..."
    super  # Calls the module's save method
    puts "Document saved successfully"
  end
end

doc = Document.new
doc.save
# Output:
# Saving document to file...
# Logging: Save operation started
# Document saved successfully
```

### Key Points to Remember

1. **`super`** - Passes all current method arguments
2. **`super()`** - Passes no arguments
3. **`super(args)`** - Passes only the specified arguments
4. `super` calls the method with the same name in the parent class
5. You can use the return value from `super` in your calculations
6. `super` works with both class inheritance and module inclusion

The `super` keyword is essential for building on existing functionality rather than completely replacing it, making your code more maintainable and following the DRY (Don't Repeat Yourself) principle.
