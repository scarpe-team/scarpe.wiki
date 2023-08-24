Welcome to the Scarpe wiki!

Scarpe is a reimplementation of [Shoes](http://shoesrb.com/) using Webview and a modular backend. Shoes is a friendly little Ruby-based API. It's designed to make UI apps, full of windows and lists and text, in the same way that Ruby on Rails is designed to make web applications that run on a server and use a browser.

* [Scarpe/Shoes Incompatibilities](ScarpeIncompatibilities.md)
* [Shoes Implementations](ShoesImplementations.md)
* [Web Archaeology](WebArchaeology.md) - various online sources of Shoes-related information

## Contributing

"Where do I start? What's a good first issue?" Glad you asked!

Some eternal good first issues:

* [Write tests!](WritingTests.md)
* [Write applications!](WritingScarpeApplications.md)
* [Get examples to work!](GettingExamplesToWork.md)
* [Write documentation!](WritingDocumentation.md)
* [Fix bugs!](https://github.com/scarpe-team/scarpe/issues) - for this you can jump right in or check the [good first issue tag](https://github.com/scarpe-team/scarpe/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

Eventually you can get into all kinds of interesting things. [Make progress](https://github.com/scarpe-team/scarpe/issues/166) on getting [Hackety-Hack](https://github.com/hacketyhack/hacketyhack) running? Write a [new display service](DisplayServiceLibraries.md)? Get a new platform working? [Make progress in a major direction?](ScarpeRoadmap.md) Up to you.

## Scarpe and Lacci

Scarpe is a project to reimplement Shoes, and also a Webview-based display service. Lacci is the name of the display-independent Shoes DSL that was created as part of all this.

"Scarpe" means "shoes" in Italian, while "lacci" means "laces" or "shoelaces."

Right now the Scarpe Webview display service doesn't really have a separate name. It's just the default display service in Scarpe -- really two of them, since it's one that runs Webview in-process (local Webview) and one that spawns a worker process that runs Webview (relay Webview).

## Scarpe Design Notes

[Video walkthrough of the Scarpe code, June 2023](https://drive.google.com/file/d/1RQ4pnGF7Q39SX1fDdcPpuwExv2eDWXbd/view?pli=1)

* [Display Service Separation](DisplayServiceSeparation.md)
* [Shoes and Display Events](ScarpeEvents.md) - includes some sync/async discussion
* [Event Loops](EventLoops.md)
* [Timeouts and handlers](TimeoutsAndHandlers) - the restrictions of a cooperative evented approach

## Philosophy

Why Shoes? Why Scarpe? Why _why?

* [Scarpe Philosophy](ScarpePhilosophy.md)
* [What's Useful to Work On?](ScarpeRoadmap.md)

## Working on Scarpe

* [Using YARD for Documentation](YARDDocs.md)
* [Building Multi-Part Scarpe Apps](SegmentedApps.md)

## Shoes API (not necessarily Scarpe)

This includes older Shoes API research, things that are true in some Shoes implementations but not others, and of course also things that are broadly true including in Scarpe.

* [The Shoes API](ShoesAPI.md) as we understand it
* [Shoes, Slots and Self](ShoesSlotsSelf.md)
* [Shoes API Research](ShoesAPIResearch.md)
* Shoes Classic contained [Bloopsaphone](BloopsaphoneAndSound.md) and various other not-visual-UX APIs

## Display Service Notes

* [Possible Libraries/Platforms](DisplayServiceLibraries.md)
* For underlying libraries: [Layout and Vector APIs](LayoutAndVectorAPIs.md)

## Other and Miscellaneous

* [Hack Days July 2023](HackDays-July-2023.md)
