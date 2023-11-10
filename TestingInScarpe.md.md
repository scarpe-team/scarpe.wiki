# Testing in Scarpe

Local Scarpe-Webview has CatsCradle, a testing method based on using Fibers, so we get what *looks* like linear control flow, but actually it constantly stops to run the Webview event loop so that it can dispatch Javascript. This is much easier to use. It's also the basis of the Webview implementation of Shoes-Spec.

Scarpe-Wasm also has a local test implementation, but it's mostly testing the packaging code, not so much the actual GUI-app functionality.

We're working on [Shoes-Spec](ShoesSpec.md), a testing API suitable for any display service. It currently runs just a few tests in both Scarpe-Webview and Scarpe-Wasm.

Scarpe-Webview had an older evented testing library. People couldn't use it. It didn't work well. It wasn't very stable. It's gone now.
