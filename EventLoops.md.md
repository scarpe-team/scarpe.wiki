## Event Loops

Every GUI library needs to figure out how it's going to handle event loops - how control moves in the program most of the time. Scarpe is limited by being display-service agnostic, so it has to support a wide variety of event loops.

When Scarpe uses a Webview local display service, for instance, background threads are basically disallowed. Webview will stop all background threads when it starts up, and a background thread making most Webview requests will crash Webview. So: no background threads.

As long as Scarpe primarily uses local Webview, it would be fair to say that ***Scarpe*** also forbids using background threads, because that makes it so easy to crash Webview. If we wanted to make Scarpe compatible with background threads, we'd want to require display services to handle that, as the Webview-relay display service does (for relay, by running Webview in a separate worker process and communicating over a socket.)

The Scarpe::App widget initially receives control of the event loop, and sends a "run" event, which the Display service will normally receive and handle. [With events you can't tell if anybody will receive them](ScarpeEvents.md). But normally the Display service will ***never return*** from that event, at least until it's time to quit the app. If the Display service doesn't subscribe to that notification, or returns immediately from it, Scarpe::App will (currently) run its own event loop until the app receives a "destroy" call or event.

## Shoes Limitations

I haven't found any Shoes apps that expect to execute code ***after*** the Shoes.app block. So I suspect that never returns in some implementations, at least until the program is basically over. But in Shoes3 it seems to run code after the block, so I guess Shoes3 just starts going immediately? More testing would help here.

Shoes tends to use animate() and similar event-based methods of constant updating. I suspect that means that Shoes basically requires the Shoes.app block to finish reasonably promptly, and then it will handle events using its own event loop *after* that completes. Certainly you'd expect some Shoes implementations to work that way, given the wide variety of them, and how few Shoes apps seem to make modifications to objects directly in the main flow of that block.

Shoes3 definitely *does* allow creating a widget and then immediately modifying it during the execution of the Shoes.app block.
