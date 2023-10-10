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

Flow seems to inherit from the Shoes app class. So do Stack, Mask and Shoes::Widget.

Pretty much everything under Shoes.app is executed in the context of Shoes::App. So methods like "flow" and "stack" alter the slot data structures, but don't change self.

In the Shoes3 code, there's a macro RUBY_M that is used to add API calls to Shoes::App and Shoes::Canvas. So that will show us (most?) top-level Shoes API calls:

```c
types/spinner.c
18:    RUBY_M("+spinner", spinner, -1);

types/radio.c
18:    RUBY_M("+radio", radio, -1);

types/slider.c
18:    RUBY_M("+slider", slider, -1);

types/edit_line.c
20:    RUBY_M("+edit_line", edit_line, -1);

types/list_box.c
20:    RUBY_M("+list_box", list_box, -1);

types/download.c
32:    RUBY_M("+download", download, -1);

types/button.c
16:    RUBY_M("+button", button, -1);

types/menu.c
23:    RUBY_M("+menu", menu, -1);

types/check.c
18:    RUBY_M("+check", check, -1);

types/video.c
40:    RUBY_M("+video_c", video, -1);

types/switch.c
20:    RUBY_M("+switch", switch, -1);

types/systray.c
16:    RUBY_M("+systray", systray, -1);

types/edit_box.c
20:    RUBY_M("+edit_box", edit_box, -1);

types/timerbase.c
24:    RUBY_M("+animate", animate, -1);
25:    RUBY_M("+every", every, -1);
26:    RUBY_M("+timer", timer, -1);

types/text_link.c
25:    RUBY_M(".link", link, -1);

types/menuitem.c
19:    RUBY_M("+menuitem", menuitem, -1);

types/plot.c
82:    RUBY_M("+plot", plot, -1);
83:    RUBY_M("+chart_series", chart_series, -1);

types/image.c
102:    RUBY_M("+image", image, -1);
103:    RUBY_M(".imagesize", imagesize, 1);
105:    RUBY_M(".nostroke", nostroke, 0);
106:    RUBY_M(".stroke", stroke, -1);
107:    RUBY_M(".strokewidth", strokewidth, 1);
108:    RUBY_M(".dash", dash, 1);
109:    RUBY_M(".cap", cap, 1);
110:    RUBY_M(".nofill", nofill, 0);
111:    RUBY_M(".fill", fill, -1);
112:    RUBY_M("+arc", arc, -1);
113:    RUBY_M("+rect", rect, -1);
114:    RUBY_M("+oval", oval, -1);
115:    RUBY_M("+line", line, -1);
116:    RUBY_M("+arrow", arrow, -1);
117:    RUBY_M("+star", star, -1);
118:    RUBY_M(".blur", blur, -1);
119:    RUBY_M(".glow", glow, -1);
120:    RUBY_M(".shadow", shadow, -1);
121:    RUBY_M(".move_to", move_to, 2);
122:    RUBY_M(".line_to", line_to, 2);
123:    RUBY_M(".curve_to", curve_to, 6);
124:    RUBY_M(".arc_to", arc_to, 6);
125:    RUBY_M(".transform", transform, 1);
126:    RUBY_M(".translate", translate, 2);
127:    RUBY_M(".rotate", rotate, 1);
128:    RUBY_M(".scale", scale, -1);
129:    RUBY_M(".skew", skew, -1);

types/progress.c
17:    RUBY_M("+progress", progress, -1);

types/event.c
24:    RUBY_M("+shoesevent", shoesevent, -1);

types/text.c
51:    RUBY_M(".code", code, -1);
52:    RUBY_M(".del", del, -1);
53:    RUBY_M(".em", em, -1);
54:    RUBY_M(".ins", ins, -1);
55:    RUBY_M(".span", span, -1);
56:    RUBY_M(".strong", strong, -1);
57:    RUBY_M(".sub", sub, -1);
58:    RUBY_M(".sup", sup, -1);

types/menubar.c
24:    RUBY_M("+menubar", menubar, -1);

types/text_view.c
29:    RUBY_M("+text_view", text_view, -1);

types/textblock.c
82:    RUBY_M("+para", para, -1);
83:    RUBY_M("+banner", banner, -1);
84:    RUBY_M("+title", title, -1);
85:    RUBY_M("+subtitle", subtitle, -1);
86:    RUBY_M("+tagline", tagline, -1);
87:    RUBY_M("+caption", caption, -1);
88:    RUBY_M("+inscription", inscription, -1);

types/shape.c
39:    RUBY_M("+shape", shape, -1);

types/pattern.c
35:    RUBY_M("+background", background, -1);
36:    RUBY_M("+border", border, -1);

types/svg.c
71:    RUBY_M("+svg", svg, -1);
79:    RUBY_M("+svghandle", svghandle, -1);
```

There's also a set of definitions that seem to be (only?) on Shoes::Canvas, similar but different:

```c
#define CANVAS_DEFS(f) \
  f(".close", close, 0); \
  f(".gutter", get_gutter_width, 0); \
  f(".push", push, 0); \
  f(".pop", pop, 0); \
  f(".reset", reset, 0); \
  f(".app", get_app, 0); \
  f("+after", after, -1); \
  f("+before", before, -1); \
  f("+append", append, -1); \
  f("+prepend", prepend, -1); \
  f("+flow", flow, -1); \
  f("+stack", stack, -1); \
  f("+mask", mask, -1); \
  f("+widget", widget, -1); \
  f(".start", start, -1); \
  f(".finish", finish, -1); \
  f(".hover", hover, -1); \
  f(".leave", leave, -1); \
  f(".click", click, -1); \
  f(".release", release, -1); \
  f(".motion", motion, -1); \
  f(".keydown", keydown, -1); \
  f(".keypress", keypress, -1); \
  f(".keyup", keyup, -1); \
  f(".event", event, -1); \
  f(".wheel", wheel, -1); \
  f("+clear", clear_contents, -1); \
  f(".visit", goto, 1); \
  f(".mouse", mouse, 0); \
  f(".cursor", get_cursor, 0); \
  f(".cursor=", set_cursor, 1); \
  f(".clipboard", get_clipboard, 0); \
  f(".clipboard=", set_clipboard, 1); \
  f(".owner", owner, 0); \
  f(".window", window, -1); \
  f(".dialog", dialog, -1); \
  f(".window_plain", window_plain, 0); \
  f(".dialog_plain", dialog_plain, 0); \
  f("._snapshot", snapshot, -1); \
```

There are also styles available on various drawables. Here's some Shoes3 code implementing the various styles per-drawable:

```ruby
  # complete list of styles
  BASIC_S = [:left, :top, :right, :bottom, :width, :height, :attach, :hidden,
             :displace_left, :displace_top, :margin, :margin_left, :margin_top,
             :margin_right, :margin_bottom]
  TEXT_S  = [:strikecolor, :undercolor, :font, :size, :family, :weight,
             :rise, :kerning, :emphasis, :strikethrough, :stretch, :underline,
             :variant]
  MOUSE_S = [:click, :motion, :release, :hover, :leave]
  KEY_S   = [:keydown, :keypress, :keyup]
  COLOR_S = [:stroke, :fill]

  { Background => [:angle, :radius, :curve, *BASIC_S],
    Border     => [:angle, :radius, :curve, :strokewidth, *BASIC_S],
    Canvas     => [:scroll, :start, :finish, *(KEY_S | MOUSE_S | BASIC_S)],
    Check      => [:click, :checked, *BASIC_S],
    Radio      => [:click, :checked, :group, *BASIC_S],
    EditLine   => [:change, :secret, :text, *BASIC_S],
    EditBox    => [:change, :text, *BASIC_S],
    Effect     => [:radius, :distance, :inner, *(COLOR_S | BASIC_S)],
    Image      => MOUSE_S | BASIC_S,
    ListBox    => [:change, :items, :choose, *BASIC_S],
    # Pattern    => [:angle, :radius, *BASIC_S],
    Progress   => BASIC_S,
    Shape      => COLOR_S | MOUSE_S | BASIC_S,
    TextBlock  => [:justify, :align, :leading, *(COLOR_S | MOUSE_S | TEXT_S | BASIC_S)],
    Text       => COLOR_S | MOUSE_S | TEXT_S | BASIC_S }
```

And then there are Shoes symbols, which are marked as broken and finicky. Not 100% sure what they do. But it's another list that seem to act like method calls and/or keywords sometimes.

```c
#define SYMBOL_DEFS(f) f(bind); f(gsub); f(keys); f(update); f(merge); \
  f(new); f(URI); f(now); f(debug); f(info); f(warn); f(error); f(run); \
  f(to_a); f(to_ary); f(to_f); f(to_i); f(to_int); f(to_s); f(to_str); \
  f(align); f(angle); f(angle1); f(angle2); f(arrow); f(autoplay); f(begin); \
  f(body); f(cancel); f(call); f(center); f(change); f(choose); f(click); \
  f(corner); f(curve); f(distance); f(displace_left); f(displace_top); \
  f(downcase); f(draw); f(emphasis); f(end); f(family); f(fill); f(finish); \
  f(font); f(fraction); f(fullscreen); f(group); f(headers); \
  f(hidden); f(host); f(hover); f(href); f(insert); f(inner); f(items); \
  f(justify); f(kerning); f(keydown); f(keypress); f(keyup); f(match); \
  f(method); f(motion); f(leading); f(leave); f(ok); f(outer); f(path); \
  f(points); f(port); f(redirect); f(release); f(request_uri); f(rise); \
  f(scheme); f(save); f(size); f(state); f(wheel); f(scroll); f(stretch); \
  f(strikecolor); f(strikethrough); f(stroke); f(start); f(attach); f(title); \
  f(top); f(right); f(bottom); f(left); f(up); f(down); f(height); \
  f(minheight); f(remove); f(resizable); f(strokewidth); f(cap); f(widget); \
  f(width); f(minwidth); f(marker); f(margin); f(margin_left); f(margin_right); \
  f(margin_top); f(margin_bottom); f(radius); f(secret); f(blur); f(glow); \
  f(shadow); f(arc); f(rect); f(oval); f(line); f(star); f(project); f(round); \
  f(square); f(undercolor); f(underline); f(variant); f(weight); f(wrap); \
  f(dash); f(nodot); f(onedot); f(donekey); f(volume); f(bg_color); \
  f(decorated); f(opacity); f(cache); f(event); f(btn_activate); \
  f(menus);  f(monitor); \
  f(arrow_cursor); f(watch_cursor); f(text_cursor); f(hand_cursor);
```

And Shoes3 has a bunch of methods defined on Kernel using rb_define_method(rb_mKernel):

```
    // from ruby.c
    // quit and exit aren't defined *here* by default, but there's a shoes_exit_setup that defines them.
    //rb_define_method(rb_mKernel, "quit", CASTHOOK(shoes_app_quit), 0);
    //rb_define_method(rb_mKernel, "exit", CASTHOOK(shoes_app_quit), 0);
    rb_define_method(rb_mKernel, "secret_exit_hook", CASTHOOK(shoes_exit_setup),0); //unused?

    rb_define_method(rb_mKernel, "debug", CASTHOOK(shoes_canvas_debug), 1);
    rb_define_method(rb_mKernel, "info", CASTHOOK(shoes_canvas_info), 1);
    rb_define_method(rb_mKernel, "warn", CASTHOOK(shoes_canvas_warn), 1);
    rb_define_method(rb_mKernel, "error", CASTHOOK(shoes_canvas_error), 1);

    cFlow       = rb_define_class_under(cTypes, "Flow", cShoes);
    cStack      = rb_define_class_under(cTypes, "Stack", cShoes);
    cMask       = rb_define_class_under(cTypes, "Mask", cShoes);
    cWidget     = rb_define_class_under(cTypes, "Widget", cShoes);

    rb_define_method(cApp, "method_missing", CASTHOOK(shoes_app_method_missing), -1);

    rb_define_method(rb_mKernel, "alert", CASTHOOK(shoes_dialog_alert), -1);
    rb_define_method(rb_mKernel, "ask", CASTHOOK(shoes_dialog_ask), -1);
    rb_define_method(rb_mKernel, "confirm", CASTHOOK(shoes_dialog_confirm), -1);
    rb_define_method(rb_mKernel, "ask_color", CASTHOOK(shoes_dialog_color), 1);
    rb_define_method(rb_mKernel, "ask_open_file", CASTHOOK(shoes_dialog_open), -1);
    rb_define_method(rb_mKernel, "ask_save_file", CASTHOOK(shoes_dialog_save), -1);
    rb_define_method(rb_mKernel, "ask_open_folder", CASTHOOK(shoes_dialog_open_folder), -1);
    rb_define_method(rb_mKernel, "ask_save_folder", CASTHOOK(shoes_dialog_save_folder), -1);
    rb_define_method(rb_mKernel, "font", CASTHOOK(shoes_font), 1);

    // From types/color.c
    rb_define_method(rb_mKernel, "rgb", CASTHOOK(shoes_color_rgb), -1);
    rb_define_method(rb_mKernel, "gray", CASTHOOK(shoes_color_gray), -1);
    rb_define_method(rb_mKernel, "rgb", CASTHOOK(shoes_color_rgb), -1);
    rb_define_method(rb_mKernel, "gray", CASTHOOK(shoes_color_gray), -1);
    rb_define_method(rb_mKernel, "gradient", CASTHOOK(shoes_color_gradient), -1);

    // from types/pattern.c
    rb_define_method(rb_mKernel, "pattern", CASTHOOK(shoes_pattern_method), 1);
```
