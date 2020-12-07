**WARNING:** InkCPP is still in early development so this format is still subject to change. 

All data encoded in the compiled .bin file is written as raw binary. That means if we're storing an integer, it'll be encoded as the 4-byte binary representation of the number. 

**WARNING:** I'm not currently doing anything with endianness yet. That's on the TODO. For now, you'll need to build and execute the ink binaries on platforms that have the same endianness.

In order, the binary file contains...

# Ink Version

A 4-byte integer encoding the version of the Ink language this file was written in. This is copied over from the `inkVersion` field in the JSON input.

**NOTE:** I should probably also put some kind of inkcpp compiler version in here too.

# String List

The string list is a series of null-terminated strings. These represent each unique string referenced in the JSON input file. If a string is used multiple times in the JSON file, it is only stored once in the string table. Commands printing or loading strings will reference their location in this string list (see Commands).

The final string in the table ends with two null bytes instead of one, signalling the end of the string list.

# Container Map

See the [[relevant section|Container-Metadata#Container Map]] of the [[Container Metadata|Container-Metadata]] document.

First, a 4-byte unsigned integer representing the number of containers in this file.

Then, a series of 4-byte unsigned integer pairs. There are twice as many of these pairs as there are containers.

The first integer in each pair is an offset in the instruction data. The second integer is a container index.

The first time a container index appears in the map represents where the container starts in the instruction data.

The second time a container index appears in the map represents where the container ends in the instruction data.

Again, check out the [[Container Metadata|Container-Metadata]] document to better understand this map and how it's used.

A four-byte unsigned 0 is signifies the end of the container map.

# Container Hash Map

This section maps the hashes of container names to their starting offsets in the instruction data. This is only really needed for jumping to a path from code using the runner's `move_to` method.

Note that not all containers will appear in the map, as only some containers in Ink are "named containers." Anonymous containers have no names.

The map is a series of pairs. The first element of each pair is a 4-byte unsigned integer which is the hash of the containers fully qualified name (parent.parent.parent.name). The second element is an 4-byte unsigned integer representing the offset in the instruction data where this container starts (meaning that jumping to this instruction is equivalent to starting the container).

A four-byte unsigned 0 is signifies the end of the container hash map.

# Instructions

A series of instructions. The first instruction represents the start of the ink file. 

The exact size of each instruction depends on the instruction itself. However, every instruction starts with the same two bytes.

The first byte is the command type. See [command.h](https://github.com/brwarner/inkcpp/blob/master/shared/private/command.h).

The second byte is a command flag which may modify the behaviour of the command. Most commands have no flags, so this is just 0. See ``CommandFlag`` in [command.h](https://github.com/brwarner/inkcpp/blob/master/shared/private/command.h) for the full list of flags. 

The command flag may contain multiple flags combined with a bitwise AND.

There is no EOF marker. The final command represents the end of the ink file.