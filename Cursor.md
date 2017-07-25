## Move cursor

Function | Usage
---|---
home | ```IO.home```
up  | ```IO.up``` or ```IO.up(3)```
down | ```IO.down``` or ```IO.down(3)```
forward | ```IO.forward``` or ```IO.forward(3)```
backward | ```IO.backward``` or ```IO.backward(3)```
next line | ```IO.next_line``` or ```IO.next_line(3)```
prev line | ```IO.prev_line``` or ```IO.prev_line(3)```
to | ```IO.to x: 12, y: 13```

## Get Postion

query cursor position

Usage:

```ruby
IO.pos # { x: 12, y:13 }
```

## Clear

clear screen or line

Function | explain | Usage
---|---|---
clear screan | clear screen | ```IO.clear```
clear forward | clear line from current cursor position to end of line | ```IO.clear_forward```
clear backward | clear line from beginning to current cursor position | ```IO.clear_backward```
clear line | clear whole line | ```IO.clear_line```
clear_up | erase the screen from the current line up to the top of the screen | ```IO.clear_up```
clear_down | erase the screen from the current line down to the top of the screen | ```IO.clear_down```

## Show or hide cursor

Function | explain | Usage
---|---|---
hide | make cursor invisible | IO.hide
show | make cursor visible | IO.show

## Save or restore curson

Function | explain | Usage
---|---|---
save | save current cursor position & attrs | IO.save
restore | restore saved cursor position & attrs | IO.restore