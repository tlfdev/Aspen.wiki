# todo
All of the items here need to be completed at some point. This is by no means a fully inclusive list.


* clean up code: some of the code is some of the first I've written in a project this large, and is bound to be messy/not follow naming conventions. I would also like to revamp the design some.
* Extract config: configuration should be extracted out to an XML file and read in. This obviously doesn't make much sense for profiling defines, but it would be useful for mud name, idle time, etc.
* OLC: everything in the game should be editable. This is partially there, but obviously needs some help. This also includes properties.
* Extension: Find a way to allow for addition of commands, or editing of commands like score/who.
* Components: revamp components so that adding them is a lot easier; I like the system, but it could be documented better and perhaps a script could be setup to create the classes.
* scripts: This system hasn't been touched in at least a couple years and could be updated to reflect the current code. It still, for some odd reason manages to compile.
* Documentation: document document, nuf said.
* serialization: Switch to Tinyxml2. This is quite an undertaking as it requires we rethink serialization, but it's a pretty important task. It needs to happen sooner rather than later, as Tinyxml2 makes more sense, is smaller on memory and in general is faster.
* Scripting update: update to Lua 5.2.
* Editor update: perhaps add more commands, making it behave sort of like ed, with regex parsing (using libpcre).
* matching: add more matching code to match objects in inventory, room, etc. Perhaps also add helping functions to chain the two together.
* Warnings: start enabling warnings. Eventual code should compile with -Wextra and all extra warning flags listed with no warnings. (complete)
* Cleanup: somehow, the world object became the central point for all objects, whether or not they belong there. The world object should perhaps only hold pointers to managers.
* World properties: properties on world should be stored as they are on other objects. This allows for foo.bar, etc.
