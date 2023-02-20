The union library provides the Ruby analog of a C union. You can define a Union with many members, but only one member can contain a value at any given time.

```ruby
require 'union'

Union.new('Human', :name, :age, :height)
h = Union::Human.new

# Only one attribute of the union may be set
h.name = 'Daniel' # => #<struct Union::Human name="Daniel", age=nil>
h.age  = 38       # => #<struct Union::Human name=nil, age=38>
```
This is largely an academic library, as one of the main selling points for a C union is memory efficiency, i.e. storing different data types in the same memory location, is lost here. All you get is the behavior.
