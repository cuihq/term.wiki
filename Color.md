String colors.

## Basic color

black, red, green, yellow, blue, magenta, cyan, light_gray, default_color, dark_gray,
light_red, light_green, light_yellow, light_blue, light_magenta, light_cyan, white

```ruby
"hello world".red.yellow_background
"hello world".color(:default_color).background_color(:light_magenta)
```

## 256 color

```ruby
"hello world".color(23).background_color(125)
```

## RGB color

```ruby
"hello world".color("#ff00ff").backround_color("#00ff00")
```