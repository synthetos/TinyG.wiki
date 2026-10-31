_updated 6/8/13 - ash_

**NOTE: This page describes feedholds supported in release 0.95 / build 377.08 and later which is currently in the edge branch**

_See [Single Character Controls in edge-0.97 build 449](#single-character-controls-in-edge-097-build-449) below for the current behavior of `!`, `~`, `%` and the other characters the serial input traps._

Character | Command | AKA | Description
----------|---------|-----|-------------
! | Feedhold | Pause | Stop movement immediately. Maintains positional accuracy
~ | Cycle Start | Resume | Resume movement from stopping point
% | Queue Flush | | Empty planner buffer. Used for jogging and other cycles

To pause motion send a feedhold character ('!') character during motion. Movement will decelerate to a stop while maintaining positional accuracy. To resume motion send a cycle start tilde character ('~').

If you wish to not perform the remainder of the move after the feedhold send a queue flush character ('%') after the feedhold character. Motion will start with the next Gcode command entered. A cycle start is not necessary after a queue flush.

## Jogging Using Feedhold and Queue Flush
To jog using feedhold and queue flush do the following:
* Start the jog by issuing a move in the jogging direction at the velocity you want for the jog
* Send a ! when the user wants the jog to stop
* Send a % to flush the remainder of the move. These can be sent together in a single transmission: "!%"

Nudge moves to fine-tune the jog can be performed by issuing short Gcode moves such as G91 G1 F100 X0.001

Remember to set the system back to absolute mode by issuing a G90.

## Single Character Controls in edge-0.97 build 449
_Changed in edge-0.97 build 449: `%` and `~` are recognized only at the start of a line, and a `%` discards only the input that arrived before it._

The USB serial receive interrupt traps the characters below as soon as they arrive. They are not put in the input buffer, they are not queued behind other input, and they do not generate a response line.

Character | Name | Recognized | Effect
----------|------|------------|-------
`!` | Feedhold | Anywhere in the input, including inside a line, a Gcode comment or a JSON string | Requests a feedhold. Honored only while the machine is moving and not already in a feedhold; otherwise ignored.
`~` | Cycle start (end hold) | Only at the start of a line (spaces and tabs before it are allowed) | Resumes from a feedhold. Ignored if no feedhold is in effect. If a queue flush is also pending, the flush is done first.
`%` | Queue flush | Only at the start of a line | Honored only while a feedhold is in effect (an alarm also enters a feedhold). Once motion has stopped the planner queue is flushed, the position is set to where the machine actually stopped, the feedhold is ended, and all host input that arrived **before** the `%` is discarded. Input sent after the `%` is kept and runs normally. A `%` received when no feedhold is in effect is ignored and discarded.
^x (0x18) | Reset | Anywhere | Immediate hardware reset through the watchdog timer, the same as pressing RESET. Position, machine state and all queued input are lost; the board restarts and prints its startup messages.
ENQ, ^e (0x05) | Enquiry | Anywhere | Answered with `{"ack":true}` from the main loop.
XON (0x11), XOFF (0x13) | Flow control | Anywhere, only when XON/XOFF flow control is enabled (`$ex=1`) | Resume or pause TinyG's serial transmitter.

Notes:
* A `%` or `~` that is not at the start of a line (for example inside a comment, or after other characters) is passed through as ordinary text.
* A `!` is always trapped, even inside a comment or a `(msg...)` message. Do not use `!` in Gcode comments.
* Sending `!%` together still works: the trapped `!` does not count as the start of a line, so the `%` that follows it is recognized.
* An M0, M60 (or M1 with `$os=1`) program stop also leaves the machine in a feedhold when it is reached; send `~` to continue, or `%` to discard the rest of the queue.
* `{qf:1}` (or `$qf=1`) requests the same queue flush as `%`, but discards all buffered host input. Like other settings it is rejected while the machine is alarmed.
