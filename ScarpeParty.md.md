## Scarpe Party

To quote [an old GitHub issue](https://github.com/scarpe-team/scarpe/issues/275) by Schwad...

Would be great to have remote shoes apps immediately available by user name and app name

Gists don't quite work because they aren't named: e.g. https://gist.github.com/Schwad/6e618072c0fdb6914e53f55f06676546

I'm just thinking how neat it would be to tell someone about scarpe and they could use it like

```
gem install scarpe
scarpe schwad party_time
```

and be done

## How to Implement?

We'd need some kind of an app registry, preferably not one where we have to keep a server live. But if we want it to be easy like the above (e.g. "scarpe schwad party_time") we'd need a way to locate the app registry based on *very* little info. It might be something like checking a GitHub repo or some other well-known spot. But a full URL seems too verbose, so it's going to be hard to avoid a third-party service of some kind.

Presumably that app registry contains additional information, including at least one full URL, and may require downloading an archive (e.g. a Shy file or similar .tar.gz-like archive.)