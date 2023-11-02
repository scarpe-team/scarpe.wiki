# Shoes-Spec

Shoes-Spec is intended to keep our Shoes functionality well-tested in Scarpe-Webview, Scarpe-Wasm and appropriate future display services as they're added. It can also be a checklist for adding functionality to Scarpe display libraries.

A Shoes-Spec test case consists of a single Shoes application and a chunk of test code, meant to validate properties of how that app code runs. Commonly a Shoes-Spec test case might press buttons, hover over elements and otherwise manipulate the interface and then make sure the corresponding Shoes data is handled correctly.

This is early days for Shoes-Spec. But we have a solid basic implementation of a very limited testing framework, and testing DSL, for both Scarpe-Webview and Scarpe-Wasm. The intention is to expand outward from there in many different directions.

Shoes-Spec is both a test suite and a [testing DSL](ShoesSpecDSL.md) for writing tests for Shoes applications.

## Where's the Code?

You can find the [Shoes-Spec code on GitHub in scarpe-team/shoes-spec](https://github.com/scarpe-team/shoes-spec/). You'll need to clone the repository and possibly change various Gemfiles to make sure you're testing the correct Scarpe, Lacci and Scarpe-Components implementations.

But Shoes-Spec doesn't, and shouldn't, implement a whole new testing language for each new display library. It defines a testing DSL which each display service implements. There's a much smaller amount of glue code in the "implementations" directory of Shoes-Spec to run the test cases for known Scarpe display services.

Eventually it should be possible to create a new display service with almost no new testing code in Shoes-Spec. Scarpe-Wasm in particular runs in a very different way than other Shoes implementations, and requires significantly different glue code. Scarpe-Webview should be more typical.

Once you have the Shoes-Spec code, go into an implementations subdirectory and run "bundle exec rake". This should run the test cases for the implementation you chose.
