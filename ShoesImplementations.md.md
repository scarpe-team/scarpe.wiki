There are many different Shoes implementations that various groups have written over the years. Scarpe is ours.

You can find some of them listed in [our README](https://github.com/scarpe-team/scarpe), such as _why's original Shoes, plus later versions like Shoes3 and Shoes4 with very similar -- but slightly different -- APIs.

## Implementations

See README for many of them.

* AshBB's [Green Shoes](https://github.com/ashbb/green_shoes/) [(docs)](http://ashbb.github.io/green_shoes/Red_Shoes_and_Green_Shoes.html)

There's a fun old pattern of naming experimental Shoes versions by colour:

* [Red Shoes](https://github.com/shoes/shoes) (Original Codebase)
* [White Shoes](https://github.com/pjfitzgibbons/blue_shoes/tree/feature/white_shoes_gui) (RSpec test Suite)
* [Blue Shoes](https://github.com/hacketyhack/blue_shoes) (Shoes on QT)
* [Green Shoes](https://github.com/ashbb/green_shoes) (Pure Ruby Shoes using GTK/Cairo)
* [Orange Shoes](https://github.com/ashbb/orange_shoes) (Apps “Compile” to HTML5 Canvas JS)

## App Portability

Most small apps will basically run on whatever Shoes implementation you want. Shoes apps tend to be simple, small, and not too picky about exactly where each pixel goes. That's perfect for using a portable UI language.

Some Shoes apps use less-common features, or features whose API changed from (e.g.) Shoes Classic to Shoes4. Those apps will only be compatible with some Shoes implementations and not others.

Portability is a deep topic. Not only the Shoes implementation matters, but also whether the app uses gems, local-machine libraries, command-line utilities or OS-specific or Ruby-specific features that may not be available on all platforms. There have been Shoes implementations on many OSes, several different Rubies, and for many years. There's also a difference between ***running*** a Shoes app ("hey, it works for me!") and ***packaging*** a Shoes app ("yeah, but we need to make sure everybody who runs the final version has a copy of caffeinate they can run!")

## App Styling

If your Shoes app cares a lot about exactly where each part shows up on screen, that will probably change the portability story too. Green Shoes, for instance, needs explicit widths, and its automatic widths don't necessarily match Classic Shoes. Scarpe uses HTML formatting for Webview, which changes a lot of rules about what shows up where. We're working on it -- but even if we get to match other Shoes versions pretty closely, that kind of thing varies between ***other*** implementations too, not just Scarpe.

