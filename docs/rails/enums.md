Let’s break this down into:

1. **What Enumerable is**
2. **Key methods & differences**
3. **When to use each (real-world suitability)**

---

# 🔹 1. What is Enumerable?

* **Enumerable** is a Ruby module that gives you tons of iteration helpers (`map`, `select`, `reduce`, etc.).
* Any class that defines an `#each` method can include `Enumerable`.

Example:

```ruby
[1, 2, 3].each { |n| puts n }  # Arrays support Enumerable
(1..5).map { |n| n * 2 }       # Ranges too
```

---

# 🔹 2. Key Enumerable Methods & Their Differences

I’ll show **simple code + what makes each different**.

---

### ✅ `each`

* Iterates over elements, returns the original collection.
* **Use when you just want side effects (logging, printing, saving).**

```ruby
[1, 2, 3].each { |n| puts n }
# prints 1, 2, 3
# => [1, 2, 3]
```

---

### ✅ `map` (aka `collect`)

* Transforms each element and returns a **new array**.
* **Use for transformations.**

```ruby
[1, 2, 3].map { |n| n * 2 }
# => [2, 4, 6]
```

---

### ✅ `select` (aka `find_all`)

* Filters elements that match condition.
* **Use for picking out subsets.**

```ruby
[1, 2, 3, 4, 5].select(&:even?)
# => [2, 4]
```

---

### ✅ `reject`

* Opposite of `select`.
* **Use when you want to drop unwanted items.**

```ruby
[1, 2, 3, 4, 5].reject(&:even?)
# => [1, 3, 5]
```

---

### ✅ `reduce` (aka `inject`)

* Combines all elements into a single value.
* **Use for aggregations (sum, product, concatenation, etc.).**

```ruby
[1, 2, 3, 4].reduce(0) { |sum, n| sum + n }
# => 10
```

Shortcut:

```ruby
[1, 2, 3, 4].reduce(:+)
# => 10
```

---

### ✅ `find` (aka `detect`)

* Returns **first matching element**, stops early.
* **Use when you need just one.**

```ruby
[10, 20, 30].find { |n| n > 15 }
# => 20
```

---

### ✅ `any?` / `all?` / `none?`

* Return booleans.
* **Use for validations or condition checks.**

```ruby
[1, 2, 3].any?(&:even?)   # => true
[1, 2, 3].all?(&:even?)   # => false
[1, 3, 5].none?(&:even?)  # => true
```

---

### ✅ `group_by`

* Groups elements into a hash by a key.
* **Use for categorization.**

```ruby
["apple", "banana", "pear"].group_by { |fruit| fruit.length }
# => {5=>["apple", "pear"], 6=>["banana"]}
```

---

### ✅ `partition`

* Splits collection into two arrays: `[matches, non-matches]`.
* **Use when you want both selected and rejected groups.**

```ruby
[1, 2, 3, 4, 5].partition(&:even?)
# => [[2, 4], [1, 3, 5]]
```

---

### ✅ `sort` / `sort_by`

* Sorts collection.
* **Use for ordering.**

```ruby
[3, 1, 2].sort
# => [1, 2, 3]

["pear", "apple", "banana"].sort_by(&:length)
# => ["pear", "apple", "banana"]
```

---

# 🔹 3. When to Use Which (Real-World Suitability)

| Method      | Best Use Case                                               |
| ----------- | ----------------------------------------------------------- |
| `each`      | Side effects (logging, saving to DB, printing).             |
| `map`       | Transforming data (e.g., extract emails from users).        |
| `select`    | Filter subset (e.g., active users).                         |
| `reject`    | Remove unwanted data (e.g., invalid records).               |
| `reduce`    | Aggregate into one (e.g., sum, average, hash merge).        |
| `find`      | Get the first match (e.g., find first admin user).          |
| `any?`      | Check if *any* match (e.g., any expired subscriptions?).    |
| `all?`      | Validate all items (e.g., all users verified?).             |
| `none?`     | Opposite of any (e.g., none banned?).                       |
| `group_by`  | Categorization (e.g., group orders by status).              |
| `partition` | Split data (e.g., passed vs failed students).               |
| `sort_by`   | Sorting with a property (e.g., order users by signup date). |

---

# 🔹 4. Rails-Specific Examples

### Extracting emails

```ruby
User.all.map(&:email)
```

### Active users only

```ruby
User.all.select(&:active?)
```

### Finding admin

```ruby
User.find(&:admin?)
```

### Group posts by author

```ruby
Post.all.group_by(&:author_id)
```

### Partition users by subscription status

```ruby
subscribed, unsubscribed = User.all.partition(&:subscribed?)
```

---

✅ **Rule of thumb**:

* If you want to **do something** → `each`.
* If you want to **transform** → `map`.
* If you want to **filter** → `select` / `reject` / `partition`.
* If you want to **check** → `any?` / `all?` / `none?`.
* If you want to **reduce to one value** → `reduce`.
* If you want to **group/sort** → `group_by` / `sort_by`.
