Got it, Rohini 🙌 — let’s go step by step into **Decorators in Rails** and specifically `delegate_all` (from the **Draper gem**, which is the most common way to use decorators in Rails).

---

# 🔹 1. What is a Decorator?

* A **Decorator** is an object that **wraps another object (usually a model)** to add **presentation-specific logic**.
* Keeps your **models focused on business logic** and your **views clean**.
* Instead of putting formatting logic inside models or views, you put it in decorators.

---

# 🔹 2. Why Use Decorators?

✅ Keeps models slim (business logic only).
✅ Keeps views slim (no messy formatting code).
✅ Presentation logic is reusable (e.g., multiple views can use it).

---

# 🔹 3. Draper Gem Basics

Install:

```ruby
gem "draper"
```

Generate decorator:

```bash
rails generate decorator User
```

This creates:

```ruby
# app/decorators/user_decorator.rb
class UserDecorator < Draper::Decorator
  delegate_all
end
```

---

# 🔹 4. `delegate_all`

* `delegate_all` means: **any method not defined in the decorator will automatically be delegated to the underlying model**.
* So you can call both **model methods** and **decorator methods** on the same object.

Example:

```ruby
class User < ApplicationRecord
  def full_name
    "#{firstname} #{lastname}"
  end
end

class UserDecorator < Draper::Decorator
  delegate_all

  def formatted_email
    "#{object.email} (#{object.firstname})"
  end
end
```

Usage:

```ruby
user = User.new(firstname: "Rohini", lastname: "K", email: "rohini@example.com")

decorated_user = UserDecorator.new(user)

decorated_user.full_name      # from model -> "Rohini K"
decorated_user.formatted_email # from decorator -> "rohini@example.com (Rohini)"
```

Without `delegate_all`, you’d have to manually say:

```ruby
delegate :full_name, :email, :firstname, to: :object
```

So `delegate_all` saves tons of boilerplate.

---

# 🔹 5. Real World Example

### Problem:

In a blog app, `Post` model has a `created_at` timestamp.

* You don’t want to put `time_ago_in_words` logic inside the model.
* You don’t want to repeat `<%= time_ago_in_words(post.created_at) %>` in every view.

---

### ✅ Solution with Decorator

```ruby
class PostDecorator < Draper::Decorator
  delegate_all

  def published_at
    h.time_ago_in_words(object.created_at) + " ago"
  end
end
```

Usage in controller:

```ruby
def show
  @post = Post.find(params[:id]).decorate
end
```

Usage in view:

```erb
<p>Published: <%= @post.published_at %></p>
```

Output:

```
Published: 3 days ago
```

---

# 🔹 6. Another Example: Conditional Display

Suppose you want to display `"Admin"` or `"Regular User"` in views, based on role.

```ruby
class UserDecorator < Draper::Decorator
  delegate_all

  def role_label
    object.admin? ? "Admin" : "Regular User"
  end
end
```

View:

```erb
<p><%= @user.decorate.role_label %></p>
```

---

# ✅ Summary

* **Decorator** = add presentation logic without polluting model/view.
* **`delegate_all`** = forwards all methods to the wrapped object (the model).
* Use decorators for things like:

  * Formatting dates (`published_at` → “3 days ago”)
  * Display helpers (`role_label`, `status_badge`)
  * Combining model data for views

---

👉 Do you want me to also explain **when to choose a decorator vs. a helper vs. a view partial** (since they can sometimes feel like they solve the same problem)?


Perfect, Rohini 🙌 — this is an *excellent* question because **helpers, partials, and decorators** all touch the **view/presentation layer**, but they serve slightly different purposes.

Let’s compare them clearly, with **when to use what + real-world examples**.

---

# 🔹 1. **Helpers**

* Ruby methods defined in `app/helpers/*`.
* Best for **small, reusable snippets of view logic**.
* Think: “one-liners to format or compute something in views.”

### Example: Format currency

```ruby
# app/helpers/application_helper.rb
module ApplicationHelper
  def format_price(price)
    number_to_currency(price, unit: "€")
  end
end
```

Usage in view:

```erb
<p>Price: <%= format_price(100) %></p>
```

➡️ **Best for**: simple formatting functions (`format_price`, `truncate_text`, `link_to_user`).

---

# 🔹 2. **Partials**

* Partial = a **reusable snippet of view markup** (`_file.html.erb`).
* Best for **reusing chunks of HTML** across views.

### Example: Reuse user card

```erb
<!-- app/views/users/_card.html.erb -->
<div class="user-card">
  <p><%= user.name %></p>
  <p><%= user.email %></p>
</div>
```

Usage:

```erb
<%= render "users/card", user: @user %>
```

➡️ **Best for**: repeating HTML patterns (user cards, forms, comment lists).

---

# 🔹 3. **Decorators (Draper)**

* An **object wrapper** around models.
* Best for **presentation-specific model logic** (formatting attributes, conditional labels).
* Keeps formatting logic **out of models**.

### Example: Format user role

```ruby
class UserDecorator < Draper::Decorator
  delegate_all

  def role_label
    object.admin? ? "Admin" : "Regular User"
  end
end
```

Usage:

```erb
<p>Role: <%= @user.decorate.role_label %></p>
```

➡️ **Best for**: when you need **rich formatting logic** attached to a model.

---

# 🔹 4. When to Choose What?

| Use Case                                                                           | Best Choice   | Why                                                     |
| ---------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------- |
| Formatting a simple value (price, date, string)                                    | **Helper**    | Small, stateless, reusable across views                 |
| Repeated HTML markup (user cards, comment forms)                                   | **Partial**   | Keeps views DRY and maintainable                        |
| Presentation logic tied to a model (labels, computed attributes, formatted fields) | **Decorator** | Keeps models slim, views clean, adds “view-model” layer |

---

# 🔹 5. Real-World Scenario (User Profiles)

Imagine you’re building a profile page with:

* **Name & email formatting**
* **Role badge (Admin/User)**
* **Reusable card design**

### Using All Three Together

✅ **Helper**

```ruby
# app/helpers/application_helper.rb
def format_email(email)
  mail_to(email)
end
```

✅ **Decorator**

```ruby
class UserDecorator < Draper::Decorator
  delegate_all

  def role_badge
    object.admin? ? "<span class='badge admin'>Admin</span>".html_safe : "<span class='badge user'>User</span>".html_safe
  end
end
```

✅ **Partial**

```erb
<!-- app/views/users/_card.html.erb -->
<div class="user-card">
  <p><%= user.name %></p>
  <p><%= format_email(user.email) %></p>
  <%= user.decorate.role_badge %>
</div>
```

✅ Usage in view:

```erb
<%= render "users/card", user: @user %>
```

---

# ✅ Summary

* **Helpers** → Small, stateless utility methods.
* **Partials** → Reusable chunks of HTML templates.
* **Decorators** → Presentation logic tied to models.

💡 **Rule of Thumb**:

* If it’s **about HTML structure/layout** → Partial.
* If it’s **about simple formatting logic** → Helper.
* If it’s **model-specific presentation logic** → Decorator.

---

👉 Do you want me to make you a **cheat sheet (helpers vs partials vs decorators)** with examples on one page (like interview notes)?


Yes, Rohini — you can absolutely use a **Decorator pattern without any gem** in Rails 🎯.
The **Draper gem** just makes it convenient (with `delegate_all`, helpers access, etc.), but the concept is pure **Object-Oriented Ruby**.

---

# 🔹 How to Implement a Decorator Without a Gem

## 1. Create a Plain Ruby Class

Let’s say we have a `User` model:

```ruby
class User < ApplicationRecord
  def full_name
    "#{firstname} #{lastname}"
  end
end
```

Now we want to add **presentation logic** (like showing role labels, formatted email) without polluting the model.

We build a **Decorator manually**:

```ruby
class UserDecorator
  def initialize(user)
    @user = user
  end

  # Presentation-specific logic
  def role_label
    @user.admin? ? "Admin" : "Regular User"
  end

  def formatted_email
    "#{@user.email} (#{@user.firstname})"
  end

  # Pass through to model methods
  def method_missing(name, *args, &block)
    @user.send(name, *args, &block)
  end

  def respond_to_missing?(name, include_private = false)
    @user.respond_to?(name, include_private) || super
  end
end
```

---

## 2. Usage in Controller / View

```ruby
def show
  @user = User.find(params[:id])
  @decorated_user = UserDecorator.new(@user)
end
```

View (`show.html.erb`):

```erb
<p>Name: <%= @decorated_user.full_name %></p>
<p>Email: <%= @decorated_user.formatted_email %></p>
<p>Role: <%= @decorated_user.role_label %></p>
```

---

## 3. Why This Works

* `UserDecorator` **wraps the model instance**.
* Any method not defined in decorator goes to model via `method_missing`.
* You can add as much **view/presentation logic** as you want without touching the model.

This is basically what **Draper’s `delegate_all`** does behind the scenes 🚀.

---

## 4. Real-World Example: Post Dates

```ruby
class PostDecorator
  def initialize(post)
    @post = post
  end

  def published_at
    ActionController::Base.helpers.time_ago_in_words(@post.created_at) + " ago"
  end

  def method_missing(name, *args, &block)
    @post.send(name, *args, &block)
  end

  def respond_to_missing?(name, include_private = false)
    @post.respond_to?(name, include_private) || super
  end
end
```

Usage in view:

```erb
<p>Published: <%= PostDecorator.new(@post).published_at %></p>
```

---

# ✅ Summary

* Yes, you can build **decorators manually** in Rails.
* Use a plain Ruby class with `method_missing` to forward calls to the model.
* Draper adds **convenience** (like `delegate_all`, helper access, collection decorators), but not required.

---

👉 Do you want me to show you how to extend this to **collections** (like decorating `@users` in an index view) without Draper? That’s where it usually gets tricky.
