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

## Pushing Sounds Fragile

You might reasonably say, wait, if a slot just pushes itself and first and pops itself after, can we add anything to it after its block is done? In Shoes3 yeah, definitely.

Here, look:

```
Shoes.app do
  para "Top"
  stack do
    title "In stack!"
    @f = flow do
      button "Clickity" do
        para "Wherity?"
        @f.para "Addity"
      end
      para "Hrm"
      puts "Flow: " + @f.inspect
    end
  end
end
```

In the button handler for "Clickity", notice that we add two paras. One goes after the Clickity-button in the flow and adds sidewise. But the other ("Wherity?") shows up at the bottom, after the stacks and flows. So just like we can save a button to mess with it later, we can save a reference to a slot (stack, flow, etc) to mess with it later. But that block still runs with "self" being your app. But your app remembers the current slot. To mess with a slot after its block is finished, you save a reference to it. Just like to mess with a button or para after you make it, save a reference to it.

This is a little confusing because:

* when you call "button" in the block of a slot, the button shows up in that slot
* calling "button" on the object returned by that slot will make the button show up in that slot
* but when you call "button" inside that block, you're calling it on your Shoes::App, not the slot's own object
