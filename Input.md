get keybord & mouse key

up, down, right, left, tab, enter, space, mouse, ...

## Usage:

```ruby
IO.input # {key: :A}
IO.input # {key: :enter}
IO.input # {key: :mouse, type: :left_pressed, pos: { x: 12, y: 12} }
```