get process bar.

## Usage

```ruby
101.times do |i|
  print i.process_bar
  sleep 0.01
  IO.clear_backward.up if i != 100
end
```