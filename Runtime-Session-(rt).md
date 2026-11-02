The runtime session family `rt` holds state that belongs to the current host session only: an idle heartbeat, a quiescence token and a report of why the move running now is slower than its F. Everything in it lives in RAM, is off or empty after every reset (including `^X`), and is never written to EEPROM. It is JSON only: there is no `$rt...` text form. Firmware without it answers `{rt:null}` with status 100 (unrecognized name), which is how a host checks for it.

## Commands

Command | Effect
--------|-------
`{rt:null}` | Read the family: `{"r":{"rt":{"hb":0,"qt":null,"up":1234,"flk":0,"flm":0,"flp":null,"flf":null}},...}`. `hb` heartbeat interval in seconds (0 = off), `qt` the quiescence token or null, `up` seconds since the board started, `flk`..`flf` the [feed-limit report](#feed-limit-report).
`{rt:{hb:N}}` | Heartbeat every N seconds while idle, N = 1 to 60. `{rt:{hb:0}}` turns it off.
`{rt:{qt:"<32 hex digits>"}}` | Install a quiescence token (below).
`{rt:{qt:null}}` | Read the token alone.
`{rt:{flk:null,flm:null,flp:null,flf:null}}` | Read the feed-limit report alone (any subset of the four).

Rules, all checked before anything changes:

* `rt` stands alone on its line: `{rt:{hb:1},sv:1}` is refused with status 106. A `tid` may accompany it.
* A token write stands alone too: `{rt:{hb:1,qt:"..."}}` is refused (106).
* No key may appear twice, inside `rt` or at the top level (106).
* A refused leaf (out-of-range `hb`, malformed token, unknown key) is the reply's status and changes nothing.
* The flat forms (`{rthb:1}`), text mode (`$rthb=1`), a `txt` container and status report lists cannot reach `rt` (status 100).
* Writes are refused while the machine is in ALARM; reads still work.

## Heartbeat

With `hb` set, the board sends one line every `hb` seconds while it is idle:

    {"hb":{"stat":3,"hold":0,"up":1234,"qt":null}}

* `stat` and `hold` are the [machine and hold states](Status-Reports#status-report-values); `up` is seconds since start (it wraps with the tick counter after about 48 days); `qt` is the token, quoted, or null.
* A heartbeat is not a response: it carries no `r` and no footer, so it never counts as an acknowledgement in line mode or character counting.
* Idle means no motion, cycle, hold, dwell, queued or prepared move, flush or job kill pending, the board in JSON mode, and the USB link quiet both ways: no byte received or sent since the last check (realtime characters included), no unread or partial input, nothing waiting to go out. Any activity restarts the interval, so there are no beats during a job.
* A beat is sent only if the whole line can go out at once: nothing else queued for output, and output not paused by XOFF or by CTS (RTS/CTS flow control). A skipped beat is not made up.
* Silence does not prove that the board reset or disconnected; it means the link is stale. Count any reply, status report or heartbeat as a sign of life.

## Quiescence token

A host installs a random token of its choosing (32 hex digits) and reads it back after a reconnect:

* **Same token:** no tracked state-changing input reached the board since it was installed.
* **No token:** the board reset, or something changed state.
* **A different token:** another host installed one.

The token is accepted only when nothing is moving, held, flushing, queued or prepared, and no older data line is waiting (status 106 otherwise). It is cleared at reset and before any of these take effect:

* any G-code line (raw, `{gc:...}` or in `txt`), including G10, G92 and G28.x;
* any setting or action write, in JSON or text mode, including `home`, jog and `$defa`;
* GETs that act: `{clear:null}`, `{clr:null}`, `{me:null}`, `{md:null}`, `{alarm:null}`, `{panic:null}`, `{shutd:null}`, also when they are part of a status report or group;
* an accepted queue flush (`%`), a job kill (`^D`), and any motion starting or resuming.

Reads, `ENQ`, `!` and `~` leave it. It is not authentication, and an equal token does not prove that nothing changed physically (someone could move an axis by hand). A host that finds it missing or different should treat the machine position as unknown.

## Feed-limit report

Four read-only leaves describe the move that is stepping now (not the one being planned or prepared), and why its planned speed is below the F it asked for:

Leaf | Meaning
-----|--------
`flk` | Kind: 0 no move running (idle, held, dwelling, running a queued command), 1 feed move (G1, G2, G3), 2 rapid (G0).
`flm` | Constraint tags of the move's plan, a bit mask (below). 0 when no move is running.
`flp` | Planned cruise speed as a percent of F, rounded. Only for G94 feed moves of the linear axes (X, Y, Z); null for rapids, G93 inverse time, moves with a rotary axis, and when no move is running. It can read above 100 when the plan reaches F within rounding.
`flf` | The move's F in mm/min. Null for rapids, G93 and when no move is running.

Tag bits in `flm`:

Bit | Name | Meaning
----|------|--------
1 | axis cap | An axis's feedrate maximum (`$xfr` etc.) makes the move slower than its F.
2 | corner | The move's entry speed is limited by the corner with the move before it.
4 | exact stop | G61 exact stop: the move starts and ends at rest.
8 | short | The move is too short to reach its cruise speed between its entry and exit.
16 | single segment | The move is so short it runs as one segment.
32 | | Reserved.

* All four leaves of one reply describe the same move: the report is taken once per line.
* A tag means the constraint took part in planning the move, not that it limits every instant of it. An absent tag is not proof that the constraint was absent: in particular a move queued just as the move before it finished may get no corner tag.
* `flp` compares the planned cruise with F; it is not the instantaneous speed. Use `vel` in a [status report](Status-Reports) for the speed now.
* Writing a leaf is refused.
