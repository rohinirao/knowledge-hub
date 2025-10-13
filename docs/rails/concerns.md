Great topic, Rohini 🙌 — **Rails Concerns** are super important when your models/controllers start getting big and messy.

Let’s break it down with **theory → syntax → real-world example**.

---

# 🔹 1. What is a Concern?

* A **Concern** is just a **module** that you put inside `app/models/concerns/` or `app/controllers/concerns/`.
* It’s a way to **extract reusable code** (methods, callbacks, validations, scopes, etc.) so your models/controllers don’t become huge.
* It uses `ActiveSupport::Concern` which makes including modules cleaner (especially when mixing in class methods + instance methods).

---

# 🔹 2. Why Use Concerns?

✅ Keeps code **DRY** (Don’t Repeat Yourself).
✅ Makes models/controllers **smaller & more readable**.
✅ Encourages **reusability** across multiple models or controllers.

---

# 🔹 3. Syntax of a Concern

```ruby
# app/models/concerns/timestampable.rb
module Timestampable
  extend ActiveSupport::Concern

  included do
    before_save :update_last_modified
  end

  def update_last_modified
    self.updated_at = Time.current
  end
end
```

Usage in model:

```ruby
class Post < ApplicationRecord
  include Timestampable
end
```

---

# 🔹 4. Simple Real-World Example

### Problem:

Both `User` and `Admin` models need **soft delete functionality** (instead of deleting, mark as deleted).

Without a concern, you’d repeat code in both models.

---

### ✅ Concern: `SoftDeletable`

```ruby
# app/models/concerns/soft_deletable.rb
module SoftDeletable
  extend ActiveSupport::Concern

  included do
    scope :active, -> { where(deleted_at: nil) }
  end

  def soft_delete
    update(deleted_at: Time.current)
  end

  def deleted?
    deleted_at.present?
  end
end
```

---

### ✅ Usage in Models

```ruby
class User < ApplicationRecord
  include SoftDeletable
end

class Admin < ApplicationRecord
  include SoftDeletable
end
```

---

### ✅ Now in Rails Console

```ruby
user = User.first
user.soft_delete
user.deleted?   # => true

User.active     # => returns only not-deleted users
```

---

# 🔹 5. Controllers Also Use Concerns

Example: Suppose **ArticlesController** and **PostsController** both need authentication.

### Concern: `Authenticatable`

```ruby
# app/controllers/concerns/authenticatable.rb
module Authenticatable
  extend ActiveSupport::Concern

  included do
    before_action :require_login
  end

  private

  def require_login
    redirect_to login_path unless current_user
  end
end
```

Usage:

```ruby
class ArticlesController < ApplicationController
  include Authenticatable
end

class PostsController < ApplicationController
  include Authenticatable
end
```

---

# ✅ Summary

* **Concern = reusable module** (with ActiveSupport::Concern).
* Keeps models/controllers **clean & DRY**.
* Great for **shared logic** (scopes, validations, callbacks, before\_actions).

---

👉 Would you like me to show you **how concerns differ from service objects and decorators** (since sometimes people confuse them)?
