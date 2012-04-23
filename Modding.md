Alpha 22 has initial support for modding. When you run the game you'll notice that you now get a "mods" folder in your userdir (ie My Docs/Pioneer/mods, ~/.pioneer/mods, etc). If you drop a zip file in here, at game start its contents will be transparently attached to the data/ dir and loaded by the game as part of its normal operation. If a file in a zipfile has the same path/name as a stock file, the zipfile version will be used.

This can be used for _any_ file under data/ - ships, models, systems, music, fonts, textures, whatever. If anyone is building add-ons for Pioneer, this is how you should package them.

Some simple examples:

* [graveyard.zip](http://eatenbyagrue.org/f/pioneer/graveyard.zip) - adds a custom system "Graveyard" (up and to the right of Sol) and a script that does something when you jump there. Example of bundling mutiple files in a mod.
* [redsol.zip](http://eatenbyagrue.org/f/pioneer/redsol.zip) - replaces the system def for Sol with one that has a red star. Example of replacing a core file.

This is really just the bare-bones support for a more comprehensive modding system in the future. If you're thinking about modding Pioneer, please try this out and be sure to report your experiences!