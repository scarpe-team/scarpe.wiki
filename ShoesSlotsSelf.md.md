# Shoes, Slots and Self

In Shoes, there is a single Shoes::App object and it's the "self" everywhere. For instance:

```
def printish(msg)
  $stderr.puts msg
  File.open("/tmp/shoesy_stuff.txt", "a") do |f|
    f.write(msg + "\n")
  end
end

Shoes.app do
  printish "Self top: #{self.inspect}" # It's an instance of Shoes::App, yes
  stack do
    printish "Self in stack: #{self.inspect}" # Yup, here too
  end
  button("Clickity") do
    alert("You clicked me!")
    printish "Self in button handler: #{self.inspect}" # And here too
  end
end
```

Here's what I see from Shoes3 in that logfile:

```
Self top: (Shoes::Types::App "Shoes")
Self in stack: (Shoes::Types::App "Shoes")
Self in button handler: (Shoes::Types::App "Shoes")
```

Note: as of this writing in June 2023, Scarpe does *not* do this. Scarpe has several selves. This is a problem with some examples, and an incompatibility.

You can find other types of objects. For instance, the object returned by "button" there inspects as "(Shoes::Types::Button)". And you need an object that knows which button it belongs to so it can be used to change button text, set up new click handlers and so on.

Based on both Shoes-Core and Shoes3, I'll say: when a new slot object is created, it "pushes" itself onto a stack of slots. And then newly-created widgets can be added to the current "uppermost" slot, such as the stack you're currently creating.
