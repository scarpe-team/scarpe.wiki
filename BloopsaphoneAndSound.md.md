# Bloopsaphone and Sound

## Bloopsaphone

Bloops is a very simple chiptune synthesizer based on [PortAudio](http://www.portaudio.com/). You can use it to compose music, of course, but also to play notes for other purposes.

### Bloopsaphone API

Here's an old simple example:

```ruby
b = Bloops.new
b.tempo = 180

sound = b.sound Bloops::SQUARE
sound.volume = 0.4
sound.sustain = 0.3
sound.attack = 0.1
sound.decay = 0.3

b.tune sound, "32 + C E F# 8:A G E C - 8:A 8:F# 8:F# 8:F# 2:G"
b.play

# Added, or it justs falls off the end
sleep 0.5 while not b.stopped?
```

This declares a very simple 'instrument' using b.sound, based on a square wave. Then, using b.tune, it gives a set of notes starting with C, E and then F, which play a tune -- in this case, the opening notes of the theme from The Simpsons.

If you run this with exe/scarpe it runs fine, since Scarpe includes the Bloops gem and requires 'bloops' for you. You can also install the Bloops gem and add require "bloops" to the front and it'll run fine that way, too. You can put in require 'bloops' in Scarpe and it's fine too, in case you want it to run either way.

### The Bloopsaphone Gem

_why still has ownership of the old ["bloopsaphone" gem](https://rubygems.org/gems/bloopsaphone), which no longer works with any Ruby version recent enough for Scarpe. It's unlikely that there will ever be a new version with that name. But Scarpe has taken control of the name ["bloops"](https://rubygems.org/gems/bloops) and updated it for more recent Rubies. So many old Bloopsaphone projects can just be updated to use gem "bloops" rather than gem "bloopsaphone" and they'll work fine in current Ruby.

If you use Scarpe we'll make sure to keep Bloops running as part of it, even if that means messing with the gem name or require or whatever. Similarly, any other Shoes implementations in the future can do the same trick &mdash; just package up something Bloopsaphone-compatible into their Shoes version, whether it has one of the old gem names or not. It's probably good if they keep require "shoes" and require "bloops" working, but we're not the boss of them, so that's not Scarpe's call.