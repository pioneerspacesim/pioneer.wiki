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

NPCs defined using the Character class retain their name, gender, physical
appearance and so forth.  They can be used during the course of a mission
script, and when they are no longer required they can be saved into a pool of
reusable characters.

Stored in the character's object are several values. By default, the character
has four personality attributes, and four skills attributes.  More can be added
to any character at any time by a script.

These attributes are numeric, and are designed to be used in a similar way to
the atrtibutes on a table-top role-playing game character sheet.
