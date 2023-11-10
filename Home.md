Welcome to the Scarpe wiki!

Scarpe is a reimplementation of [Shoes](http://shoesrb.com/) using Webview and a modular backend. Shoes is a friendly little Ruby-based API. It's designed to make UI apps, full of windows and lists and text, in the same way that Ruby on Rails is designed to make web applications that run on a server and use a browser.

## Getting Started

<img width="225" alt="Nick at Brighton 2023" src="https://github.com/scarpe-team/scarpe/assets/82408/052d1eb6-5079-4a74-834e-e4af99fde444">

* Nick Schwaderer [gave a great introduction to Shoes and Scarpe](https://brightonruby.com/2023/scarpe-diem-nick-schwaderer/) at Brighton Ruby 2023
* There's a great starter [Shoes Manual](https://github.com/scarpe-team/scarpe/blob/main/docs/static/manual.md) in the Scarpe Git repo
* _why wrote a great book about Shoes called [Nobody Knows Shoes](https://github.com/whymirror/why-archive/blob/master/shoes/nobody-knows-shoes.pdf) (you'll need to download it and read it locally, GitHub won't display it)
* There are [Shoes and Scarpe API Docs](https://scarpe-team.github.io/scarpe/) generated from the Scarpe Git repo. The [Shoes module](https://scarpe-team.github.io/scarpe/Shoes.html) is a good place to start looking around.

## Contributing

"Where do I start? What's a good first issue?" Glad you asked!

Some eternal good first issues:

* [Write tests!](WritingTests.md)
* [Write applications!](WritingScarpeApplications.md)
* [Get examples to work!](GettingExamplesToWork.md)
* [Write documentation!](WritingDocumentation.md)
* [Fix bugs!](https://github.com/scarpe-team/scarpe/issues) - for this you can jump right in or check the [good first issue tag](https://github.com/scarpe-team/scarpe/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

Eventually you can get into all kinds of interesting things. [Make progress](https://github.com/scarpe-team/scarpe/issues/166) on getting [Hackety-Hack](https://github.com/hacketyhack/hacketyhack) running? Write a [new display service](DisplayServiceLibraries.md)? Get a new platform working? [Make progress in a major direction?](ScarpeRoadmap.md) Up to you.

## Major Pieces of Scarpe

[Video walkthrough of the Scarpe code, Sept 2023](https://drive.google.com/file/d/1eCVroUYroenhH1qrDILezarlzqffziom/view?pli=1)

There are lots of [pieces of Scarpe](ScarpeDesign.md), including Scarpe, Lacci and Scarpe-Components. What are those?

Scarpe is a project to reimplement Shoes, and also a Webview-based display service. Lacci is the name of the display-independent Shoes DSL that was created as part of all this. There's also Scarpe-Wasm, a Webassembly-based display service that relies on Lacci, but not on Scarpe-the-Webview-display-service. Frankly, we need a better name for Scarpe overall, or else for the Webview display service.

There are a lot of common, reusable components in Scarpe. For instance, there's no reason another display service couldn't use the same modular logger as in Scarpe-Webview, or the same simple printout logger from Scarpe-Wasm. Scarpe-Webview and Scarpe-Wasm share a lot of common pieces, such as the Ruby-based HTML-rendering DSL and the YAML-based segmented file format. These common reusable components are included in Scarpe-Components. That way a display service can include Scarpe-Components, choose which pieces to use and require the appropriate gems to make them work. Lacci and Scarpe-Components are kept intentionally very low in dependencies so that a display service can use just a few pieces from them without depending on gems with native extensions or library dependencies like Nokogiri or Bloops.

"Scarpe" means "shoes" in Italian, while "lacci" means "laces" or "shoelaces." "Scarpe-Components" is ancient Etruscan for "spiders" (no, not really.)

While most Scarpe-Components are fairly small and straightforward, [Calzini](Calzini.md) is a complex HTML renderer with more interesting pluggability.

## Philosophy

Why Shoes? Why Scarpe? Why _why?

* [Scarpe Philosophy](ScarpePhilosophy.md)
* [What's Useful to Work On?](ScarpeRoadmap.md)

## Testing in Scarpe

Local Scarpe-Webview has CatsCradle, a testing method based on using Fibers, so we get what *looks* like linear control flow, but actually it constantly stops to run the Webview event loop so that it can dispatch Javascript. This is much easier to use. It's also the basis of the Webview implementation of Shoes-Spec.

Scarpe-Wasm also has a local test implementation, but it's mostly testing the packaging code, not so much the actual GUI-app functionality.

We're working on [Shoes-Spec](ShoesSpec.md), a testing API suitable for any display service. It currently runs just a few tests in both Scarpe-Webview and Scarpe-Wasm.

Scarpe-Webview had an older evented testing library. People couldn't use it. It didn't work well. It wasn't very stable. It's gone now.

## Working on Scarpe

* [Using YARD for Documentation](YARDDocs.md)
* [Building Multi-Part Scarpe Apps](SegmentedApps.md)

## Shoes API (not necessarily Scarpe)

This includes older Shoes API research, things that are true in some Shoes implementations but not others, and of course also things that are broadly true including in Scarpe.

* [The Shoes API](ShoesAPI.md) as we understand it
* [Shoes, Slots and Self](ShoesSlotsSelf.md)
* [Shoes API Research](ShoesAPIResearch.md)
* Shoes Classic contained [Bloopsaphone](BloopsaphoneAndSound.md) and various other not-visual-UX APIs
* [Shoes Para and Text](ShoesParaAndText.md)

* A [video about how to read Shoes3 code](https://codefol.io/posts/A-Deep-Walk-Through-Shoes3-Code-Reading/)

## Display Service Notes

* [Possible Libraries/Platforms](DisplayServiceLibraries.md)
* For underlying libraries: [Layout and Vector APIs](LayoutAndVectorAPIs.md)
* We probably need a [Display Server](DisplayServerNotes.md) eventually - some notes on why and what that would mean

## Major "Not Yet" Features

Some features are going to require a ton of infrastructure and build-up. We're not supporting them yet, and probably won't for some time. Here's where we can dump design notes, research, early work toward them, etc. as we build in that direction.

* [Packaging](Packaging.md) - including for multiple platforms

## Other and Miscellaneous

* [Hack Days July 2023](HackDaysJuly2023)
