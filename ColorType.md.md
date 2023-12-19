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
dark?
light?
opaque?
transparent?

inspect
invert
to_s
to_pattern
```
