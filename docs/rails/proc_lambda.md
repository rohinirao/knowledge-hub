Great focus, Rohini 👍 — mastering **Proc** and **Lambda** will help you really understand Ruby’s flexibility with code-as-data.
Let’s go **step by step** — from basics, quirks, to **real-world use cases in Rails**.

---

# 🔹 1. What are Proc & Lambda?

* Both are **callable objects** (they store blocks of code).
* Both can be passed around, stored in variables, and executed later.
* Think of them as **functions you can treat like data**.

```ruby
# Proc
my_proc = Proc.new { |name| "Hello, #{name}" }
puts my_proc.call("Rohini")  # "Hello, Rohini"

# Lambda
my_lambda = ->(name) { "Hi, #{name}" }
puts my_lambda.call("Rohini")  # "Hi, Rohini"
```

---

# 🔹 2. Key Differences Between Proc & Lambda

### ⚡ Argument handling

```ruby
p = Proc.new { |x, y| "x=#{x}, y=#{y}" }
l = ->(x, y) { "x=#{x}, y=#{y}" }

puts p.call(10)       # "x=10, y="   (no error, missing arg becomes nil)
puts l.call(10)       # ArgumentError: wrong number of arguments (given 1, expected 2)
```

✅ **Lambda = strict**, **Proc = lenient**.

---

### ⚡ Return behavior

```ruby
def proc_example
  p = Proc.new { return "From Proc" }
  p.call
  "After Proc"
end

def lambda_example
  l = -> { return "From Lambda" }
  l.call
  "After Lambda"
end

puts proc_example    # "From Proc" (exits entire method early)
puts lambda_example  # "After Lambda" (returns only from lambda)
```

✅ **Proc returns from the enclosing method**.
✅ **Lambda returns from itself (like normal methods)**.

---

# 🔹 3. Real-World Scenarios

### ✅ Scenario 1: Passing business rules (strategy pattern)

```ruby
# Multiple discount strategies
ten_percent = ->(price) { price * 0.9 }
flat_50     = ->(price) { price - 50 }

def checkout(price, discount)
  discount.call(price)
end

puts checkout(500, ten_percent)  # 450.0
puts checkout(500, flat_50)      # 450
```

➡️ In Rails, you can keep different pricing, tax, or discount strategies as lambdas.

---

### ✅ Scenario 2: Reusable validation logic

```ruby
valid_email = ->(email) { email =~ /\A[^@\s]+@[^@\s]+\z/ }

puts valid_email.call("rohini@example.com")  # truthy
puts valid_email.call("not-an-email")        # nil
```

➡️ Could be plugged into custom Rails validators.

---

### ✅ Scenario 3: Dynamic scopes in ActiveRecord

```ruby
# app/models/user.rb
class User < ApplicationRecord
  scope :active, -> { where(active: true) }
  scope :created_after, ->(date) { where("created_at > ?", date) }
end

User.active.created_after(Date.yesterday)
```

Here, Rails uses **lambdas** for scopes because they are strict with arguments and don’t accidentally capture unwanted state.

---

### ✅ Scenario 4: Callbacks in Rails

```ruby
before_save ->(record) { record.updated_at = Time.now }
```

➡️ Rails internally uses lambdas/procs for defining callbacks.

---

### ✅ Scenario 5: Custom Iteration Logic

```ruby
def process_items(items, processor)
  items.map { |item| processor.call(item) }
end

upcase_proc = Proc.new { |s| s.upcase }
reverse_lambda = ->(s) { s.reverse }

puts process_items(["a", "b"], upcase_proc)     # ["A", "B"]
puts process_items(["abc", "def"], reverse_lambda) # ["cba", "fed"]
```

---

# 🔹 4. Advanced Tricks

### Converting between block ↔ Proc

```ruby
def perform_twice
  yield
  yield
end

perform_twice { puts "Hello" }
# "Hello"
# "Hello"

# Convert Proc into block using &
say_hi = Proc.new { puts "Hi Rohini!" }
perform_twice(&say_hi)
```

---

### Storing multiple behaviors

```ruby
handlers = {
  json: -> { puts "Render as JSON" },
  html: -> { puts "Render as HTML" }
}

format = :json
handlers[format].call   # "Render as JSON"
```

➡️ Useful in Rails controllers/services to dynamically choose rendering logic.

---

# 🔹 5. Rules of Thumb

* Use **Lambda** when:
  ✅ You want strict argument checking.
  ✅ You need return to behave like normal functions.
  ✅ Scopes, callbacks, short reusable logic.

* Use **Proc** when:
  ✅ Argument count is flexible.
  ✅ You want to “escape” from the enclosing method.
  ✅ For simple reusable code snippets.

---

👉 Would you like me to also show you **how Rails internally uses lambdas/procs** (like in `validates`, `before_save`, and scopes), so you can see them in *real Rails code* instead of just plain Ruby examples?

Perfect question, Rohini 🙌
That `&` operator is a **magic bridge** between **Procs** and **blocks**. Let’s break it down carefully.

---

# 🔹 The Example

```ruby
def perform_twice
  yield
  yield
end

say_hi = Proc.new { puts "Hi Rohini!" }
perform_twice(&say_hi)
```

---

# 🔹 Step 1: Understanding `perform_twice`

```ruby
def perform_twice
  yield
  yield
end
```

* This method **expects a block**.
* When you call `yield`, Ruby looks for a block passed to the method.

Example without `Proc`:

```ruby
perform_twice { puts "Hello!" }
# Hello!
# Hello!
```

---

# 🔹 Step 2: A Proc is NOT a Block (directly)

```ruby
say_hi = Proc.new { puts "Hi Rohini!" }
```

Here, `say_hi` is an **object** (an instance of `Proc`).
But `perform_twice` doesn’t take a `Proc` — it takes a **block**.

---

# 🔹 Step 3: Using `&` to Convert Proc → Block

```ruby
perform_twice(&say_hi)
```

* The `&` tells Ruby:
  👉 “Take this Proc object and turn it into a block for the method.”

So Ruby internally does:

* Take `say_hi` (a Proc).
* Extract its code `{ puts "Hi Rohini!" }`.
* Pass it to `perform_twice` as if you had written:

```ruby
perform_twice { puts "Hi Rohini!" }
```

---

# 🔹 Step 4: Why does it work?

Because in Ruby:

* **Proc = object that *contains* a block of code**.
* **Block = anonymous chunk of code that methods can receive**.
* The `&` operator is the **adapter**:

  * When used in a method **definition** (`def foo(&block)`), it turns a block → Proc.
  * When used in a **call** (`foo(&my_proc)`), it turns a Proc → block.

---

# 🔹 Step 5: Seeing Both Conversions

### Block → Proc

```ruby
def capture_block(&block)
  block.call
end

capture_block { puts "Captured!" }
# "Captured!"
```

Here, `&block` converts the given block into a `Proc`.

---

### Proc → Block

```ruby
say_hi = Proc.new { puts "Hi again!" }

def perform_once
  yield
end

perform_once(&say_hi)  # Proc gets converted back into a block
```

---

# 🔹 Real-World Rails Use Case

Rails heavily uses this `&` trick. For example:

```ruby
def run_task(&block)
  block.call("Started task")
end

logger = Proc.new { |msg| puts "LOG: #{msg}" }

run_task(&logger)
# LOG: Started task
```

➡️ This is exactly how Rails lets you **pass Procs/lambdas as callbacks, scopes, and validations**.

---

✅ In short:

* `&` **unwraps a Proc into a block** (when calling).
* `&` **wraps a block into a Proc** (when defining).

---

Would you like me to show you **how Rails uses `&` specifically in `scope` and `before_action`** so you can connect this directly to Rails code you’ll see in projects?

Perfect 🙌 — let’s dive into **how Rails uses `&` with procs/lambdas in real code**.
This will show you the connection between what we just discussed and actual Rails behavior.

---

# 🔹 1. Rails **Scopes** (`scope :name, -> { ... }`)

Example:

```ruby
class User < ApplicationRecord
  scope :active, -> { where(active: true) }
end

User.active
```

### What happens internally?

* `scope` is just a method defined in `ActiveRecord::Base`.
* It looks like this (simplified):

```ruby
def scope(name, body)
  define_singleton_method(name, &body)
end
```

👉 Here’s the magic: `&body` converts the `lambda` into a **block** that `define_singleton_method` can use.

So this:

```ruby
scope :active, -> { where(active: true) }
```

is equivalent to:

```ruby
def self.active
  where(active: true)
end
```

➡️ That’s why you can call `User.active` like a method.

---

# 🔹 2. Rails **Callbacks** (`before_save`, `after_create`, etc.)

Example:

```ruby
class User < ApplicationRecord
  before_save -> { self.updated_at = Time.now }
end
```

### What happens internally?

* `before_save` is defined in `ActiveRecord::Callbacks`.
* It stores callbacks as **Procs/Lambdas**.
* Later, when saving, Rails calls them with `instance_exec(&callback)`.

Simplified:

```ruby
def before_save(proc = nil, &block)
  set_callback(:save, :before, proc || block)
end
```

So you can write:

```ruby
before_save -> { puts "Saving #{self.name}" }
```

or

```ruby
before_save { puts "Saving #{self.name}" }
```

Both work, because Rails uses `&` to **normalize everything into a block/Proc**.

---

# 🔹 3. Rails **before\_action / after\_action** in Controllers

Example:

```ruby
class PostsController < ApplicationController
  before_action -> { authenticate(:user) }
end
```

Internally:

```ruby
def before_action(proc = nil, &block)
  set_callback(:process_action, :before, proc || block)
end
```

➡️ Again, the `&` lets Rails accept **either a block or a Proc/lambda**.

---

# 🔹 4. Custom Example (to see it clearly)

```ruby
class ApplicationController
  def self.before_action(proc = nil, &block)
    @before_action = proc || block
  end

  def process
    self.instance_eval(&self.class.instance_variable_get(:@before_action))
    puts "Processing main action"
  end
end

class UsersController < ApplicationController
  before_action -> { puts "Check authentication" }
end

UsersController.new.process
# Output:
# "Check authentication"
# "Processing main action"
```

---

# ✅ Key Takeaway

* In **Rails DSLs** (`scope`, `before_save`, `before_action` etc.):

  * You can pass either a block **or** a lambda/proc.
  * Internally, Rails uses the `&` operator to **convert between them**.
  * This gives developers flexibility.

---

👉 Now, would you like me to show you a **mini Rails-like DSL** (just a few lines of Ruby) that implements `scope` and `before_action` from scratch so you can see the `&` magic in action?
