# Why We Eventually Need a Display Server

Right now, Scarpe is missing some pretty major Shoes features that are all relevant to having a display server...

## Multiple Shoes Apps

Shoes treats multiple windows as multiple apps. But it also shares a lot of state between them. Instance variables are per-app, but mostly Shoes seems to run all its apps in a single global server space. There are some down-sides to that, but also it lets Shoes keep a single shared error console (remember the error-viewer app that's built in?)

It also makes some interesting things like Shoes app URLs more powerful. If the different Shoes apps that are running all share a single set of resources, you can have the apps interact. That's harder (though possible) if they're not in a shared process. Shoes Classic assumed apps could talk to each other.

## Managing Webview

Webview makes multiple apps or windows in a single process really hard - it doesn't support opening multiple windows. But if you take the Webview part out of the Shoes app process, you could have a single display server process that opens child processes, one per window, and the different Shoes apps could tell them what to display.

You could have every Shoes app spawn a process for every window and do it that way, so that the process *is* the display server. But cleanup is going to be pretty ugly if you do that. Remember that GUI apps routinely sit around minimised for a really long time. So guidelines like "I haven't gotten a message from the Shoes app in a whole day so I should shut down" don't work very well. It means if you keep your laptop lid closed for a day, all your running Shoes apps die.

## Display Service Independence

Right now it's hard to keep Scarpe-Webview apps "clean". It's just too easy to reach around in between the display side and the Lacci side. But if you put more of the display logic into a separate process, it's a lot easier to be certain you're not touching something you shouldn't.

## Testing

Shoes apps that talk to a socket could be really easy to test, especially if the socket protocol is simple enough. Opening sockets is pretty fast. Opening Webview is not.

Instead of testing apps with real Webview, we could test Webview with recorded messages over a socket, and test apps by recording the messages they send on the socket.

We'd need integration tests. But right now nearly all apps need to run Webview, which can take up to 10 seconds to start up. Ew. Wasm is, sadly, even worse. Though it's not as clear that Wasm can use a display server in the same way.

## Packaging

Individual Shoes apps could be really easy to package in many cases *if* they don't have too many dependencies. But if you have to deal with PortAudio and Webview, you already have a noticeable number of dependencies, that take a noticeable amount of room.

A display server could be *one* piece of software, not even necessarily in Ruby, with annoying dependencies, which could be downloaded from a known location (e.g. GitHub) and installed.

This doesn't fix all of packaging. For instance, if you want your Shoes app to run a program, you need to include that program somehow. But it might be a really good start, and a way to make individual Shoes apps a lot smaller than they would be if they packaged a massive number of dependencies.

You could even package Ruby with the display server since you know you need to install it once per machine. It's a really good place to put large dependencies that you know every Shoes app will use.
