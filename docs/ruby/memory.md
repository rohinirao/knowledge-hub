Object Allocation Tracking in Ruby helps you understand where and how objects are being created in your application. This is crucial for memory optimization and debugging memory leaks.

## What is Object Allocation Tracking?

Object Allocation Tracking monitors:
- **Where** objects are created (file and line number)
- **What type** of objects are created
- **How many** objects are created
- **When** they're created during execution

## Simple Example: Basic Tracking

Let's start with a simple example to see object allocation in action:

```ruby
# Enable allocation tracking
require 'objspace'

# Track allocations for a specific block
ObjectSpace.trace_object_allocations_start

# Some code that creates objects
def create_objects
  name = "John Doe"           # String object
  numbers = [1, 2, 3, 4, 5]   # Array object + 5 Integer objects
  person = { name: name, age: 30 }  # Hash object + Symbol objects
  
  numbers.map { |n| n * 2 }   # New array + new integers
end

result = create_objects

ObjectSpace.trace_object_allocations_stop

# Check where objects were allocated
ObjectSpace.each_object(String) do |obj|
  file = ObjectSpace.allocation_sourcefile(obj)
  line = ObjectSpace.allocation_sourceline(obj)
  
  if file && file.include?(__FILE__)
    puts "String '#{obj}' allocated at #{file}:#{line}"
  end
end
```

## Practical Example: Memory Leak Detection

Here's a more realistic scenario where you might have a memory leak:

```ruby
require 'objspace'

class UserProcessor
  def initialize
    @users = []
  end
  
  # This method has a potential memory leak
  def process_users_badly
    1000.times do |i|
      user_data = fetch_user_data(i)
      processed = expensive_processing(user_data)
      
      # Memory leak: we keep adding to @users without cleanup
      @users << processed
      
      # We also create temporary objects that pile up
      temp_cache = {}
      temp_cache["user_#{i}"] = processed.dup
    end
  end
  
  def process_users_well
    1000.times do |i|
      user_data = fetch_user_data(i)
      processed = expensive_processing(user_data)
      
      # Process immediately without storing
      save_to_database(processed)
      
      # Clear references to help GC
      user_data = nil
      processed = nil
    end
  end
  
  private
  
  def fetch_user_data(id)
    { id: id, name: "User #{id}", email: "user#{id}@example.com" }
  end
  
  def expensive_processing(data)
    # Simulate some processing that creates objects
    data.merge(
      processed_at: Time.now,
      metadata: { processed: true, version: "1.0" }
    )
  end
  
  def save_to_database(data)
    # Simulate database save
    puts "Saving user #{data[:id]}"
  end
end

# Let's track allocations for both methods
def track_allocations(label)
  puts "\n=== #{label} ==="
  
  # Clear previous allocations and start fresh
  GC.start
  ObjectSpace.trace_object_allocations_clear
  ObjectSpace.trace_object_allocations_start
  
  initial_objects = ObjectSpace.each_object.count
  
  yield  # Run the code block
  
  ObjectSpace.trace_object_allocations_stop
  
  final_objects = ObjectSpace.each_object.count
  puts "Objects before: #{initial_objects}"
  puts "Objects after: #{final_objects}"
  puts "Net objects created: #{final_objects - initial_objects}"
  
  # Show allocation summary
  allocations = {}
  ObjectSpace.each_object do |obj|
    file = ObjectSpace.allocation_sourcefile(obj)
    line = ObjectSpace.allocation_sourceline(obj)
    
    if file && file.include?(__FILE__)
      key = "#{File.basename(file)}:#{line}"
      allocations[key] ||= { count: 0, class: obj.class }
      allocations[key][:count] += 1
    end
  end
  
  puts "\nTop allocations:"
  allocations.sort_by { |k, v| -v[:count] }.first(5).each do |location, info|
    puts "  #{location}: #{info[:count]} #{info[:class]} objects"
  end
end

# Compare the two approaches
processor = UserProcessor.new

track_allocations("Bad Method (Memory Leak)") do
  processor.process_users_badly
end

processor = UserProcessor.new  # Fresh instance

track_allocations("Good Method (Memory Efficient)") do
  processor.process_users_well
end
```

## Rails-Specific Example

In Rails applications, you often want to track allocations in controllers or specific operations:

```ruby
# In a Rails controller or service
class ReportsController < ApplicationController
  def generate_report
    if Rails.env.development?
      track_memory_usage do
        @report_data = expensive_report_generation
      end
    else
      @report_data = expensive_report_generation
    end
    
    render json: @report_data
  end
  
  private
  
  def expensive_report_generation
    # This might create many objects
    users = User.includes(:orders, :profile).limit(1000)
    
    users.map do |user|
      {
        id: user.id,
        name: user.name,
        total_orders: user.orders.sum(:amount),
        recent_orders: user.orders.recent.map(&:to_hash),
        profile_data: user.profile&.attributes
      }
    end
  end
  
  def track_memory_usage
    require 'objspace'
    
    ObjectSpace.trace_object_allocations_start
    
    before_objects = ObjectSpace.each_object.count
    before_memory = `ps -o rss= -p #{Process.pid}`.to_i
    
    start_time = Time.now
    
    result = yield
    
    end_time = Time.now
    
    ObjectSpace.trace_object_allocations_stop
    
    after_objects = ObjectSpace.each_object.count
    after_memory = `ps -o rss= -p #{Process.pid}`.to_i
    
    Rails.logger.info "=== Memory Usage Report ==="
    Rails.logger.info "Execution time: #{(end_time - start_time).round(2)}s"
    Rails.logger.info "Objects created: #{after_objects - before_objects}"
    Rails.logger.info "Memory used: #{after_memory - before_memory} KB"
    
    # Log top allocation locations
    allocations = Hash.new(0)
    ObjectSpace.each_object do |obj|
      file = ObjectSpace.allocation_sourcefile(obj)
      line = ObjectSpace.allocation_sourceline(obj)
      
      if file && !file.include?('gems')
        location = "#{File.basename(file)}:#{line}"
        allocations[location] += 1
      end
    end
    
    Rails.logger.info "Top allocation sources:"
    allocations.sort_by { |k, v| -v }.first(5).each do |location, count|
      Rails.logger.info "  #{location}: #{count} objects"
    end
    
    result
  end
end
```

## Using the `allocation_tracer` Gem

For more advanced tracking, you can use the `allocation_tracer` gem:

```ruby
# Gemfile
gem 'allocation_tracer'

# Usage example
require 'allocation_tracer'

result = AllocationTracer.trace do
  # Your code here
  1000.times do |i|
    "string #{i}".upcase
  end
end

# Analyze results
puts "Allocations by class:"
result[:allocations].each do |key, count|
  path, line, klass = key
  puts "#{File.basename(path)}:#{line} #{klass}: #{count} objects"
end
```

## Simple Memory Profiler

Here's a simple class you can use to profile any code block:

```ruby
class SimpleProfiler
  def self.profile(label = "Code Block")
    require 'objspace'
    
    # Setup
    GC.start  # Clean up before measuring
    ObjectSpace.trace_object_allocations_clear
    ObjectSpace.trace_object_allocations_start
    
    before = {
      objects: ObjectSpace.each_object.count,
      time: Time.now
    }
    
    # Execute the code
    result = yield
    
    # Measure after
    ObjectSpace.trace_object_allocations_stop
    
    after = {
      objects: ObjectSpace.each_object.count,
      time: Time.now
    }
    
    # Report
    puts "\n=== #{label} Profile ==="
    puts "Execution time: #{(after[:time] - before[:time]).round(3)}s"
    puts "Objects created: #{after[:objects] - before[:objects]}"
    
    # Show where most objects were allocated
    locations = Hash.new(0)
    ObjectSpace.each_object do |obj|
      file = ObjectSpace.allocation_sourcefile(obj)
      line = ObjectSpace.allocation_sourceline(obj)
      
      if file && !file.include?('gems') && file.include?(File.basename($0, '.rb'))
        locations["#{File.basename(file)}:#{line}"] += 1
      end
    end
    
    unless locations.empty?
      puts "Top allocation sources:"
      locations.sort_by { |k, v| -v }.first(3).each do |location, count|
        puts "  #{location}: #{count} objects"
      end
    end
    
    puts "=" * (label.length + 16)
    
    result
  end
end

# Usage
SimpleProfiler.profile("String Operations") do
  1000.times { |i| "Hello #{i}".upcase }
end

SimpleProfiler.profile("Array Operations") do
  (1..1000).to_a.map { |x| x * 2 }
end
```

## Key Takeaways

1. **Object tracking helps identify memory hotspots** - Find where your app creates the most objects
2. **Enable it only when needed** - Tracking has overhead, so use it for debugging/profiling
3. **Focus on your code** - Filter out gem allocations to focus on your application code  
4. **Combine with GC analysis** - Understanding both allocation and garbage collection gives the full picture
5. **Use in development/staging** - Avoid running allocation tracking in production due to performance impact

Object Allocation Tracking is especially useful when you notice memory usage growing over time or when you want to optimize performance-critical code paths.