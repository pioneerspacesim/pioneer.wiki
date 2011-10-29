Pioneer is extensible, through the Lua scripting language. This document is intended to take the reader through the basics of coding up a mission for Pioneer, with a worked example. The assumption is made that the reader is already aware of basic programming concepts, and in particular has some knowledge of the Lua programming language.

If you are not familiar with Lua, the [lua-users wiki: Learning Lua](http://lua-users.org/wiki/LearningLua) page is a good place to start.

## Pioneer's Lua environment

Pioneer contains a full Lua interpreter. There are three instances of the interpreter; one for defining models, one for defining the galaxy, and one for writing mission scripts. This document is focused *exclusively* on the latter of the three.

When Pioneer is started, the universe is generated. After the universe is generated, Pioneer traverses the **data/libs** directory and all subdirectories, looking for files ending in the ```.lua``` extension. Each of these files are loaded into the interpreter and run. After these are run, Pioneer traverses the **data/modules** directory and does exactly the same thing. After this, the main menu is shown, and the player can begin a game.

The order in which the Lua scripts are loaded and run is not strictly defined, other than the fact that scripts in the data/libs directory will be executed before scripts in the data/modules directory.

Any globally defined functions or variables defined in those scripts will be available to any other scripts. We recommend that any functions or variables not explicitly intended for use by other scripts be declared with the ```local``` keyword, which will make them available only within the scope of the current file.

## Interacting with the game: Event-based programming

The Lua scripts are all executed at startup. If you were to add a single file named ```hello_world.lua``` to the **data/modules** directory containing the following:

	print("Hello, World!")

you would literally see the words, "*Hello, World!*" appear in Pioneer's output (if running in a terminal) shortly before the main menu appeared. You would also see it in the Lua console, if you were to open it.

All file-scoped imperative statements in all Lua files are executed at that time. The way to get Lua code to interact with the game itself, beyond that time, is to write functions and to connect them to event handlers. Many events are emitted by Pioneer during the course of play, all of which will cause any functions which are connected to them, to run. Most will provide those functions with arguments.

Here is a quick list of some of the more commonly used events:

- ```onGameStart``` is triggered when the player clicks on a new game button in the main menu, or when the player loads a game.
- ```onEnterSystem``` is triggered whenever any ship arrives in the current star system after a hyperspace journey.
- ```onLeaveSystem``` is triggered whenever any ship leaves the current star system by hyperspacing.
- ```onShipDestroyed``` is triggered whenever any ship is destroyed.
- ```onShipDocked``` is triggered whenever any ship docks at a starport.

There are many more. All are fully documented in the [Pioneer Codedoc](http://eatenbyagrue.org/f/pioneer/codedoc/). Of the five that I have listed, only ```onGameStart``` does not provide the function with any arguments. The other four provide a reference to the ship in question, and the latter two each also provide an additional argument (a reference to the attacker, and the starport, respectively).

### Writing a function for an event

An event handling function does not have to return anything. It will be passed any arguments specified in the documentation, which it can either deal with, or ignore. It has access to any variables that are declared in the same file scope, including named functions and tables.

The following function sends a message to the player's ship console, welcoming them to Pioneer:

	welcome = function ()
		UI.Message ('Welcome to Pioneer!')
	end

The next one expects a ship, and if that ship is the player, it greets them again:

	greetShip = function (ship)
		if ship:IsPlayer() then
			UI.Message ('Hope you had an enjoyable hyperjump.')
		end
	end

All that remains is to attach these functions to events. The first, I'm going to attach to the ```onGameStart``` event, the second, I'm going to attach to ```onEnterSystem```:

	EventQueue.onGameStart:Connect(welcome)
	EventQueue.onEnterSystem:Connect(greetShip)

EventQueue is a global table containing all of the events, which themselves have methods to connect and disconnect functions as handlers. ```Connect()``` sets the function up as an event handler, and ```Disconnect()``` is its (rarely required) counterpart.

It's actually common practice in Pioneer to name the function after the event:

	onGameStart = function ()
		UI.Message ('Welcome to Pioneer!')
	end

	EventQueue.onGameStart:Connect(onGameStart)

## Interacting with the player: BBS forms

The bulletin board system is currently the only place where real dialogue between a script and the player can take place. Bulletin can boards exist within any ```SpaceStation``` in the current system. They are created in a station the first time that a ship is either spawned, or lands, in that station. They continue to exist until the player leaves the system or quits the game. They are not saved in saved games, although a saved game contains information about which ones did exist.

When a bulletin board is created, the ```onCreateBB``` event is triggered, and passes the ```SpaceStation``` body in which that bulletin board was created. There is an exception to this: The event is not triggered after loading a game for those bulletin boards which, having existed at the time of saving, are re-created.
