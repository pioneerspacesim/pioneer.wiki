Alpha 22 has initial support for modding. This is done by allowing core game data to be added to or overwritten by data in your userdir (that is, `My Docs/Pioneer`, `~/.pioneer`, etc).

You have two options for adding files:
* Put them in `userdir/data`. Any files in this dir will be visible to the game as part of its normal data/ dir.
* Put them in a zip file in `userdir/mods`. The zip file contents will be visible to the game as part of its normal `data/` dir.

If a file in your userdir (data or mod) conflicts with one in the core datadir, your copy will be used. You can use this fact to replace core files.

This mechanism can be used for _any_ file under `data/` - ships, models, systems, music, fonts, textures, whatever.

Some simple examples:

* [graveyard.zip](http://eatenbyagrue.org/f/pioneer/graveyard.zip) - adds a custom system "Graveyard" (up and to the right of Sol) and a script that does something when you jump there. Example of bundling mutiple files in a mod.
* [redsol.zip](http://eatenbyagrue.org/f/pioneer/redsol.zip) - replaces the system def for Sol with one that has a red star. Example of replacing a core file.