# Color Type

When calling rgb() or aquamarine() or Color.parse or whatever, Shoes would return a Color object (Color.gradient actually returned a Pattern, not a Color.) Here are methods the Color object supported:

```
<=>
==
eql?

# To get channels/components
red
green
blue
alpha

black?
white?
dark? # is R+G+B less than 0x55 times 3?
light? # is R+G+B more than 0xAA times 3?
opaque?
transparent?

inspect
invert # set each color channel to 255 minus its current value
to_s
to_pattern
```
