# Ruby Basics

## Variables
```ruby
name = "Rohini"
age = 30
```

## Data Types
- String
- Integer
- Float
- Array
- Hash
- Symbol
- Boolean

## Conditionals
```ruby
if age > 18
  puts "Adult"
else
  puts "Minor"
end
```

## Loops
```ruby
5.times do |i|
  puts i
end

for i in 1..5
  puts i
end
```

## Methods
```ruby
def greet(name)
  "Hello, #{name}!"
end

puts greet("Rohini")
```

## Arrays & Hashes
```ruby
fruits = ["apple", "banana", "cherry"]
person = { name: "Rohini", age: 30 }
```

## Blocks, Procs & Lambdas
```ruby
[1, 2, 3].each { |n| puts n }

say_hello = -> { puts "Hello" }
say_hello.call
```

---
✅ This page covers the basics of Ruby syntax, useful for quick refresh before interviews.
