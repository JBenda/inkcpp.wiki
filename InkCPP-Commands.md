Commands (or instructions) tell the inkcpp interpreter what to do. Many of the commands in inkcpp are analogous to commands in the Ink JSON format, but there are a few special additions to maintain ink functionality in the binary format. All the currently supported commands are enumerated in [command.h](https://github.com/brwarner/inkcpp/blob/master/shared/private/command.h). 

Commands are encoded in binary. The size of each command varies depending on its arguments, but each begins with two bytes:
* The Command Type: An unsigned char which indicates which command this is. Again, see [command.h](https://github.com/brwarner/inkcpp/blob/master/shared/private/command.h).
* The Command Flag: An unsigned char which may contain multiple flags modifying the behaviour of the command. Most commands don't have flags, and this is just zero. See CommandFlag in [command.h](https://github.com/brwarner/inkcpp/blob/master/shared/private/command.h).

In this document,
* **uint** means a 4-byte unsigned integer. **int** means a 4-byte signed integer
* **float** means an IEEE-754 encoded 4-byte floating point number
* **byte** means a signed 1-byte number. **ubyte** means an unsigned 1-byte number.

# Value Commands

Value commands out data. If the runner is in evaluation mode (see START_EVAL), then the value is pushed onto the evaluation stack. Otherwise, it's pushed into the output stream.

## STR

``STR uint offset``

Pushes the string at the given offset in the file's string table (0 being the start of the string table).

## INT

``INT int value``

Pushes the given integer value.

## FLOAT

``FLOAT float value``

Pushes the given floating point number.

## DIVERT_VAL

``DIVERT_VAL uint offset``

Pushes an offset in the instruction data which could be used later to divert to that instruction. This command only works if the runner is in evaluation mode. 

## NEWLINE

``NEWLINE``

Pushes a newline marker.

## GLUE

``GLUE``

Pushes the glue marker.

## VOID

``VOID``

Pushes the void marker. Only works in evaluation mode. Used only when a function is returning nothing.

**Implementation Node:** Right now I just push a zero since the caller never checks the return value of a void function.

# Divert Commands

These commands change the current position of the instruction pointer.

## DIVERT

``DIVERT uint destination``

Immediately changes the instruction pointer to the given destination offset in the instruction data.

If the destination is the byte immediately following the last command in the instruction data, this DIVERT acts the same as a DONE command.

**Flags**
* DIVERT_HAS_CONDITION: This divert is conditional. Only execute if the top of the evaluation stack is true. Otherwise, ignore.
* DIVERT_IS_FALLTHROUGH: This is a fallthrough divert. TODO

## DIVERT_TO_VARIABLE

``DIVERT_TO_VARIABLE uint variableHash``

Read the value of the variable with the given hash and jump to that offset in the instruction data.

**Flags**
* DIVERT_HAS_CONDITION: This divert is conditional. Only execute if the top of the evaluation stack is true. Otherwise, ignore.

## TUNNEL

``TUNNEL uint destination``

Diverts to the given destination similarly to DIVERT, except push an execution frame onto the stack to remember where we tunneled from. See TUNNEL_RETURN.

## TUNNEL_RETURN

``TUNNEL_RETURN``

Jumps back to where the tunnel was originally started from.

## FUNCTION/FUNCTION_RETURN

Same as TUNNEL and TUNNEL_RETURN except output is handled a bit differently.

TODO: Document this? I think it wasn't even documented in the Ink runtime but I had to reverse engineer what was going on.

## DONE

``DONE``

TODO

## END

``END``

Clears the current instruction pointer, signalling the end of the Ink file. 

# Variable Definitions

These commands deal with variables.

## DEFINE_TEMP

``DEFINE_TEMP uint variableNameHash``

Defines a new temporary variable on the stack with the given hash. Its initial value is popped off the top of the stack.

## SET_VARIABLE

``SET_VARIABLE uint variableNameHash``

Pops the top value off the stack and assigns it to the variable of the given hash. Whether the variable is local or global is determined automatically by checking the stack.

**Flags**
* ASSIGNMENT_IS_REDEFINE: Is this assignment a redefinition? I'm not sure why this is important yet but maybe it pertains to a feature I haven't implemented yet? Right now I just ignore it.

# Evaluation Stack

These commands push, pop, or otherwise deal with the evaluation stack.

## START_EVAL

``START_EVAL``

Puts the runtime in evaluation mode. Pushed values will now go to the evaluation stack.

## END_EVAL

``END_EVAL``

Takes the runtime out of evaluation mode. Pushed values now go to the output stream.

## OUTPUT

``OUTPUT``

Pops the top value off the evaluation stack and pushes it into the output stream.

CONTINUE HERE