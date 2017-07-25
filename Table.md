get table component.

## Usage

```ruby
t = IO.table
t << ['adf', '中是']
t << [12, 'afs']
puts t.to_s
```