# Shoes API Research

The Shoes API has changed a bit from early versions of Shoes to the most recent "official" version, Shoes4. That's ignoring the many different [Shoes implementations](ShoesImplementations.md), not all of which 100% agree on what constants, etc, are available.

## Shoes-Core

The most accessible source of Shoes API information is [Shoes-Core](https://github.com/shoes/shoes4/tree/main/shoes-core/lib/shoes), the display-independent Shoes DSL in Shoes4.

Among other things, it's a fantastic listing of the actual individual API methods. Here they are, by category, extracted from the Shoes DSL source files there:

```
animate category
    animate
    every
    timer

art category
    arrow
    arc
    line
    oval
    rect
    star
    shape
    mask

element category
    border
    background
    edit_line
    edit_box
    progress
    check
    radio
    list_box
    flow
    stack
    button

interaction category
    mouse
    motion
    resize
    hover
    leave
    keypress
    keyrelease
    append
    visit
    scroll_top
    scroll_top=
    clipboard
    clipboard=
    download
    gutter

media category
    image
    video
    sound

setup category # This is deprecated in recent Shoes, but was once how to install gems
    setup

style category
    style
    fill
    stroke
    cap
    rotate
    strokewidth
    transform
    translate
    nostroke
    nofill

text category
    banner
    title
    subtitle
    tagline
    caption
    para
    inscription

    code
    del
    em
    ins
    sub
    sup
    strong

    fg
    bg
    link
    span

builtin category (available everywhere, not just Shoes::App)
    alert
    confirm / confirm?
    info
    debug
    warn
    error
    ask_open_file
    ask_save_file
    ask_open_folder
    ask_save_folder
    ask
    ask_color
    font
```

Shoes-Core has an [InternalApp object](https://github.com/shoes/shoes4/blob/main/shoes-core/lib/shoes/internal_app.rb) which does a lot of the Scarpe::App-style tracking of important things like width, window title, etc. The App object is pretty much purely for the DSL interface.

## Shoes3

Shoes3 starts from the original 2007 _why code, so there's lots of fun stuff, including some API methods I don't recognise from more recent Shoes -- "markup", "imagesize" and "skew" don't seem to make it into Shoes4 Shoes-Core for instance. Though maybe those were only in the Canvas API? I don't have a great feel for exactly what methods were available where in Shoes yet, especially old Shoes.

There are various current things in Shoes3 that are also not in Shoes4. Elements like "plot", "svg" and "chart_series", for instance.

Markup seems to have been dropped by the Shoes3 time, but skew seems to still exist on canvas, and images, and possibly other things.

Shoes seems to define a lot under Shoes::Types, which is a module originally just named "Shoes" and then the constant is immediately removed and it gets re-bound to Shoes::Types. But there's also a Shoes class... which seems to include the Shoes (which is also Shoes::Types) module, and inherit from Shoes::Canvas? It's a weird setup. It's all done in Ruby's C API, the same one used by native extensions.

Flow seems to inherit from the Shoes app class. So do Stack, Mask and Widget.

Pretty much everything under Shoes.app is executed in the context of Shoes::App. So methods like "flow" and "stack" alter the slot data structures, but don't change self.