*Note: This page is largely pending on inclusion of Characters.lua, which is
currently experimental.*

# Missions and NPC interaction

Non-player characters can be defined and stored easily using the Character
class. Character provides an object which represents a simple character sheet,
along with a set of methods with which to operate on it.

## Persistent characters

Missions have always used characters, to a certain degree. Bulletin board
missions always display a face and a name, and that name will often be recorded
on the current mission list. Traditionally, though, there has been no mechanism
by which a character can be stored, and retrieved by a later mission, perhaps
one that is not related at all.

NPCs defined using the **Character** class retain their name, gender, physical
appearance and so forth. They can be used during the course of a mission
script, and when they are no longer required they can be saved into a pool of
reusable characters.

Stored in the character's object are several values. By default, the character
has four personality attributes, and four skills attributes. More can be added
to any character at any time by a script.

Characters do not have to be persistent; they can be created and discarded for
single missions very easily. If stored as persistent characters, then they
immediately become available for other missions to use.

### Creating characters

Characters are created using the class constructor, **Character.new()**. This
returns a character object, complete with a name, gender, face, inherited
default values and inherited methods. Defaults can be specified by passing a
table of values as a parameter.

### Selecting characters that already exist

Of course, the whole point of persistent characters is that they are reusable.
All reusable characters are stored in a global array, named
**PersistentCharacters**. The **Character** class provides two methods for
searching for characters for use, as well as plenty of information to help a
mission script decide between the various characters that might be on offer.
The most useful of these is **available**, which is a simple boolean flag
indicating that the character is not currently being used by another mission.

The simplest method for finding characters is **Character.FindAvailable()**.
This method returns an iterator function, suitable for use in a Lua **for**
loop. It returns each character in PersistentCharacters where **available**
has been set to **true**. In this example, we look through all the available
charcters, and find the first one whose navigation skill is above 50;
otherwise, we create a new character with the desired attribute.

    local SelectedPerson
    for PotentialPerson in Character.FindAvailable() do
        if PotentialPerson.navigation > 50 then
            SelectedPerson = PotentialPerson
            break
        end
    end
    SelectedPerson = SelectedPerson or Character.New({navigation=51})

The other method is much more versatile. **Character.Find()** returns an
iterator function, in the same way the **Character.FindAvailable()** does. By
default it returns all persistent characters. What makes it so much more
powerful, though, is that it can take a Lua function as a parameter.  That
function must take a **Character** object as an argument, and must return a
boolean value. It will be used by **Character.Find()** as the basis for
selection of characters. Using this method, the above example could be written
like this:

    local Selector = function (character)
        return character.available and (character.navigation > 50)
    end

    local SelectedPerson
    for PotentianPerson in Character.Find(Selector) do
        SelectedPerson = PotentialPerson
        break
    end
    SelectedPerson = SelectedPerson or Character.New({navigation=51})

Of course, Selector could be arbitrarily complex, and can be re-used as often
as necessary.

## Using a Character object

These attributes are numeric, and are designed to be used in a similar way to
the atrtibutes on a table-top role-playing game character sheet.
