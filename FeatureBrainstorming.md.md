Some features are going to require a ton of infrastructure and build-up. Many of them we don't support at all yet. Some of them we won't ever support. Here's where we can dump design notes, research, early work toward them, etc. as we build in different directions.

A lot of these are based on Shoes3, but not all of them.

## Packaging

* [Packaging](Packaging.md) apps to run with their own Ruby and gems - including for multiple platforms
* [Multi-File Apps](MultiFile.md) - we'd like to be able to include local images and fonts, multiple source files, etc.
* [Splash App](SplashApp.md) - Shoes3 showed a little interface window to run apps, package apps, etc.

## New Scarpe-Specific Features

* [Scarpe-Party](ScarpeParty.md) - the ability to run Scarpe apps from a remote app registry

## Drawables and Styles

Shoes3 had a bunch of drawables we don't support. A lot seem to have been added well after the "Nobody Knows Shoes" days.

* [Shape and Mask Support](ShapesAndMasks.md) - this is challenging, especially for Webview
* [Images as Slots](ImagesAsSlots.md) - old Shoes let you use an image like a flow or stack and put in a bunch of drawables
* [Backgrounds, Borders, Fills, Patterns](BordersAndFills.md) - Shoes had a Pattern type that we only partly support
* [Color Type](ColorType.md) - Shoes3 had a color type and Scarpe doesn't
* [Free-Standing Alerts](FreeStandingAlerts.md) - old Shoes let you start an alert outside any Shoes.app block, or when none even exist
* Menubar drawable to support OS menubars
* SVG drawable - was this even a good idea?
* Graph/plot drawable
* [Dynamic default values](DynamicDrawableDefaults.md) - there are some oddities in when Shoes3 would update visually based on defaults
* [Default values per-drawable for specific slots](DynamicDefaultsPerDrawablePerSlot.md) - it looks like Shoes3 used to allow pretty intricate default values; do we want the same?
* [Shoes3 had a lot of styles on a lot of drawables](OldShoes3Styles.md) - we support some of them, but not all

## Testing

We're currently doing a lot with Shoes-Spec, but testing can be a huge, diverse topic.

* [Shoes-Spec Convenience](ShoesSpecConvenience.md)

## Bigger Persistent Apps

Old Shoes3 used to have a shared error console across multiple apps. You could use Shoes URLs to switch a window between Shoes apps. You could open multiple app windows from different Shoes apps and they could generally see each other and interact.

* [Display Server](DisplayServer.md) - we want to support a persistent Shoes display server, shared across multiple apps and app runs
* [Get Hackety-Hack Working](HacketyTrack.md) - this is a huge audacious goal, frankly. We're far away.

## Extra Built-In Features

Shoes3 had various interesting features included by default, like how we have Bloops.

* [HTML Parsing](HTMLParsing.md) - HTML parsing with hpricot used to be built in
* SQLite3 used to be built in
* ftsearch
* [chipmunk](https://rubygems.org/gems/chipmunk) - [see notes](https://github.com/ashbb/shoes_hack_note/blob/master/md/hack029.md). A 2D physics engine ([video](https://www.youtube.com/watch?v=6stHi1u-pRg))
