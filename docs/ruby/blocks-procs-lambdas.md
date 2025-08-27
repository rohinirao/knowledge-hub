
### Blocks and Yield

```
def timer
  start_time = Time.now
  yield if block_given?
  end_time = Time.now
  puts "Execution time: #{end_time - start_time} seconds"
end

timer do
  sleep(1)
  puts "Task completed"
end

```

### Procs vs Lambdas

```
# Proc - lenient with arguments, returns from enclosing method
my_proc = Proc.new { |x, y| puts "x: #{x}, y: #{y}" }
my_proc.call(1) # x: 1, y: (no error, y is nil)

# Lambda - strict with arguments, returns from lambda itself
my_lambda = lambda { |x, y| puts "x: #{x}, y: #{y}" }
# my_lambda.call(1) # Would raise ArgumentError

# Return behavior difference
def test_proc
  my_proc = Proc.new { return "from proc" }
  my_proc.call
  "after proc" # This won't be reached
end

def test_lambda
  my_lambda = lambda { return "from lambda" }
  my_lambda.call
  "after lambda" # This will be reached
end

puts test_proc    # "from proc"
puts test_lambda  # "after lambda"

```

### Block as Argument

```
def each_with_index(array, &block)
  array.each_with_index do |item, index|
    block.call(item, index)
  end
end

each_with_index([10, 20, 30]) do |value, idx|
  puts "#{idx}: #{value}"
end

```


---

# 📝 Cheat Sheet

### 🔹 `yield`

* **What**: Executes an implicit block passed to a method.
* **Syntax**:

  ```ruby
  def my_method
    yield("data") if block_given?
  end
  my_method { |x| puts x }
  ```
* **Use cases**:

  * Simple hooks (logging, wrappers)
  * Iterators (`each`, `map`)
  * Rails helpers

---

### 🔹 Proc

* **What**: Object that stores a block of code.
* **Syntax**:

  ```ruby
  my_proc = Proc.new { |x| puts x }
  my_proc.call("hello")
  ```
* **Key traits**:

  * Loose with arguments (`Proc.new { |x| puts x }` → `call()` works, `x = nil`)
  * `return` exits the entire method it’s in
* **Use cases**:

  * Reusable validations/callbacks
  * Pass logic around like data

---

### 🔹 Lambda

* **What**: Function-like Proc with strict rules.
* **Syntax**:

  ```ruby
  my_lambda = ->(x) { puts x }
  my_lambda.call("hi")
  ```
* **Key traits**:

  * Strict with arguments (`->(x,y){}` requires 2 args)
  * `return` only exits the lambda, not the method
* **Use cases**:

  * Rails scopes
  * Functional-style programming
  * Safe reusable code

---

### ⚡ Quick Mnemonic

* **`yield`** → “Quick inline hook”
* **Proc** → “Sticky note recipe (reusable, but loose)”
* **Lambda** → “Strict recipe card (safe & structured)”

---

👉 If you’re in an **interview**, you can summarize like this in **one line**:

> *"`yield` is for simple inline blocks, Procs store reusable blocks (loose rules), and lambdas are stricter, function-like Procs — commonly used in Rails scopes."*

---
