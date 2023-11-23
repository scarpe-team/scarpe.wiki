# Packaging Scarpe Apps to Run with Vendored Ruby

One meaning of the word "packaging" is to include the Ruby interpreter and gems that Shoes is going to use into a single file that you can copy around, run in place or install. Basically, to let Shoes be used on a machine with no Ruby in place, or to use it where there's Ruby but not necessarily the right version or the right gems for your app.

Packaging is going to be enormous. It was very hard for Shoes. It's going to be hard for us. It's also going to have massive overlap with multi-platform issues.

## Packaging Ruby on Multiple Platforms

Ruby is already hard to package. We don't want to require a full software-dev-style Ruby install on every machine that can run Scarpe. So we'll want something like [Traveling Ruby](https://github.com/phusion/traveling-ruby) to install a packaged end-user Ruby instead. It could be [some other way of packaging Ruby executables](https://www.ruby-toolbox.com/categories/packaging_to_executables) but that field is pretty dead as I write this (Oct 2023).

Yousaf Nabi has been maintaining an alternate fork of Traveling Ruby for projects he's doing, which is probably our best bet: [old release issue](https://github.com/phusion/traveling-ruby/pull/133), [more recent release issue](https://github.com/phusion/traveling-ruby/pull/134), [his fork of traveling_ruby](https://github.com/YOU54F/traveling-ruby).

However, traveling_ruby doesn't support Windows native gems, and native gems are really important to Shoes. For native gems and very recent Ruby, Yousaf recommends [a fork](https://github.com/Largo/ocran) of [OCRA, a Windows Ruby installer](https://github.com/larsch/ocra)

## Multiplatform Testing

Testing this stuff is going to be very hard. We'll need to test with a (probably virtual) machine of the appropriate type that doesn't have Scarpe installed and simulate the Ruby-and-Scarpe installation, run the Shoes-Spec tests, etc. Going to be a fair bit of effort.

## Old Shoes

There's an [old Shoes walkthrough](https://github.com/shoes/shoes-deprecated/wiki/A-Developer%27s-Tour-Through-Shoes) that talks more about how Shoes3 did this stuff.

## Workarounds

Compatibility and packaging are hard. One great thing about [Scarpe-Wasm](https://github.com/scarpe-team/scarpe-wasm) is that it's cross-platform by nature. But it's also much harder to use it for the kind of "duct tape" debugging and UI apps that Scarpe is so good at, since it can't easily run a command-line program on your local computer.

## binject

Old Shoes included [binject as a dependency](https://github.com/shoes/shoes-deprecated/tree/develop/req).

## Older Notes and Design

[Our original Scarpe issue for packaging](https://github.com/scarpe-team/scarpe/issues/20)
