## Status Reports
Status reports provide a view of what's going on in the controller. They report "dynamic gcode model" state. In plain English, they tell you where you are (position), if the machine is moving, how fast, what it's doing, when a move is done, and other stuff as well. They can be returned on-demand, or can be automatically generated during movement so you can see move progress. They are delivered in JSON so the UI can use it, or can be delivered in plain text for a command-line user.  

On a status query, a running `G4` dwell reports `stat:5` (Run), including a dwell with no axis movement or following move. The planner can release the dwell's slot while its timer is still running, so `qr` may already show all planner slots free. `qr` reports free queue slots, not completion; check `stat` as well. A held dwell reports Hold, and an executed `M0` or enabled `M1` remains Stop even when later commands are queued. Queued spindle and coolant commands do not make earlier work complete. An `M2` or `M30` queued after a dwell takes effect after the dwell finishes.

The following variables can be reported in a status report

Request | Response | Description
---------|--------------|-------------
n | line_number | Gcode line number (N word)
vel | velocity | actual velocity - may be different than programmed feed rate
feed | feed_rate          | gcode programmed feed rate (F word)
stat | machine_state      | 0=initializing, 1=ready, 2=alarm, 3=stop, 4=end, 5=run, 6=hold, 7=probe, 9=homing, 10=jog, 11=interlock, 12=shutdown, 13=panic (see [Status Codes](TinyG-Status-Codes#status-report-enumerations))
unit | units_mode         | 0=inch, 1=mm
coor | coordinate_system  | 0=g53, 1=g54, 2=g55, 3=g56, 4=g57, 5=g58, 6=g59
momo | motion_mode        | 0=traverse, 1=straight feed, 2=cw arc, 3=ccw arc, 4=G80 cancel motion mode
plan | plane_select       | 0=XY plane, 1=XZ plane, 2=YZ plane
path | path_control_mode  | 0=G61 exact path, 1=G61.1 exact stop, 2=G64 continuous
dist | distance_mode      | 0=absolute distance mode, 1=incremental distance mode
frmo | feed_rate_mode     | 0=G93 inverse-time-mode, 1=G94 units-per-minute-mode, 2=G95 units-per-revolution-mode
macs | machine state | internal state for deeper inspection
cycs | cycle state | internal state for deeper inspection
mots | motion state | internal state for deeper inspection
hold | hold state | internal state for deeper inspection

The following are available for all axes, XYZABC. Only *posX* is shown for all axes for illustration. The rest are implied.

Request | Response | Description
---------|--------------|-------------
posx | x work position | X work position in prevailing units (mm or inch)
_posy_ | _y work position_
_posz_ | _z work position_
_posa_ | _a work position_
_posb_ | _b work position_
_posc_ | _c work position_
mpox | x absolute position | X machine position in absolute coordinate system. Always in mm (degrees for rotary axes), regardless of G20/G21.
g92x | offset | G92 origin offset for X axis
g54x | coord 1 offset | X axis G54 coordinate system offset
g55x | coord 2 offset | X axis G55 coordinate system offset
g56x | coord 3 offset | X axis G56 coordinate system offset
g57x | coord 4 offset | X axis G57 coordinate system offset
g58x | coord 5 offset | X axis G58 coordinate system offset
g59x | coord 6 offset | X axis G59 coordinate system offset
g28x | G28 position | X axis G28 saved position
g30x | G30 position | X axis G30 saved position

Other readable scalar numeric or boolean values can also be selected; for example, `fv` reports the firmware version even though it does not change. Readable groups, strings, commands and report generators cannot be selected. See [Setting Status Report Fields](#setting-status-report-fields) for selection and refusal rules.

_Edge-next 450.01: every position in one status report, in one `pos`, `mpo` or `ofs` group read, and in an M114 reply, is taken from the same instant (with its units and offsets). Earlier builds read each axis separately while the machine moved, so a report could combine two moments and show a point off the programmed path (E166)._

_Build 449: while a cycle is running but motion has not started yet (for example a move or arc that is queued but not executing, or a paused program), `pos`, `mpo` and `ofs` report the position the machine is actually at, not the end point of the queued move._

It's also worth noting that any variable can be independently queried as an individual variable, and axis variables (e.g. pos, G55) can be queried as a group, e.g. `pos`, or `g55`

## Text Mode Status Reports
### Text Mode On-Demand Status Reports
Enter a `?` to get a status report in text mode.

_Build 449: a `?` on a line by itself requests a status report. If a `?` is followed by more text on the same line (for example a status request typed just before a command), the `?` is dropped and the rest of the line is run as if it had been sent alone; such a line is queued as Gcode or as a command according to what follows the `?`._

### Text Mode Automatic Status Reports
Automatically generated status reports may enabled with `$sv=1` or `$sv=2` and a corresponding status interval `$si=250` set in milliseconds. Reports will be generated for each new command entered, during movement every N milliseconds, and when the machine has stopped (i.e. at the end of the final move in the buffer).

`$si` accepts integer milliseconds from 100 through 2,147,483,647. Smaller nonnegative values are raised to 100 and echoed; larger values are refused with status 110 and leave the old interval unchanged. Scheduling continues across clock rollover. A pending report keeps its captured interval; a new interval applies to later requests.

Filtered status reports `$sv=1` return only variables that have changed since the previous report. This saves serial bandwidth and host processing time. We recommend using filtered reports.
<pre>
$sv=0      turn off automatic status reports
$sv=1      turn on filtered automatic status reports
$sv=2      turn on unfiltered automatic status reports
$si=250    request status reports every 250 ms during movement
</pre>

## JSON Mode Status Reports
JSON mode status reports are parent/child objects with a "sr" parent and one or more child NV pairs, as in the example below.<br>

<pre>
{"sr":{"line":1245,"posx":23.4352,"posx":-9.4386,"posx":0.125,"vel":600,"unit":"1","stat":"5"}}
</pre>

### JSON Mode On-Demand Status Reports
The following will return a single status report. The forms below are equivalent.
<pre>
{"sr":null}    request status report in strict JSON mode
{"sr":n}       same as above but null is abbreviated to n
{sr:n}         request status report in relaxed JSON mode

Note that JSON can be received in either strict or relaxed mode, but results
will be will be returned in strict or relaxed mode depending on {js:N} setting
</pre>

### JSON Mode Automatic Status Reports
Automatically generated status reports may enabled with `{sv:1}` or `{sv:2}`. Reports will be generated for each new command entered, during movement every N milliseconds according to `{si:N}`, and when the machine has stopped (i.e. at the end of the final move in the buffer).

Filtered status reports `{sv:1}` return only variables that have changed since the previous report. This saves serial bandwidth and host processing time. However, "stat" is always returned for a final report (i.e. after movement has stopped) so that UI's can reliably know that motion is complete (stat=3) or an M2/M30 program end has been received (stat=4). We recommend using filtered status reports for all UIs.
<pre>
{sv:0}        turn off automatic status reports
{sv:1}        turn on filtered automatic status reports
{sv:2}        turn on unfiltered automatic status reports
{si:250}      request status reports every 250 ms during movement
</pre>

## Setting Status Report Fields

Select scalar numeric or boolean values, such as `stat`, `posx` and `vel`. A selection cannot contain `sr`, `srs`, `qr`, `rx`, group queries, string values, or commands whose reads act on the machine or produce another report. A recognized but unsuitable field is refused with status 110 (value out of range), and the previous list is unchanged. Queue reports remain separate messages controlled by `$qv`; do not add `qr` to the status list.

At startup, unsafe saved selections are removed before any report is generated. Valid fields are retained in order and the cleaned list is saved. If all entries are unsafe, the list becomes empty. One exception with status 35 and the message `Invalid saved status report entries removed` is sent after startup, even when automatic status reports are disabled. A subsequent boot with the repaired list does not repeat the message.

#### Set Status Report Fields - Firmware Build 440.21 and earlier
In addition to on-demand and automatic status reports, JSON mode also supports setting the fields to be displayed in status reports. Although this command is only supported in JSON mode, the fields set in JSON apply to both JSON and text mode reports.

Variables to be included in a status reports are selected by setting values to 'true'. These variables will be returned on subsequent SR requests in the order they were provided in the SET command. For example, the string below could be used to set up the status report in the example above. It will eliminate any previously recorded settings. Note that the `t` is not in quotes - it is actually an abbreviated JSON value for `true`, not a string that says "true". Example:
<pre>
{sr:{line:t,posx:t,posy:t,posz:t,vel:t,unit:t,stat:t}}
</pre>

In firmware build 440.21 and below there is no incremental setting of variables - all variables are reset and must be specified in a single SET command. _See Incremental Status Report Setting (below) for further details_

#### Set Status Report Fields - Firmware Build 440.22 and later
_In edge-0.97 build 449 incremental changes are made with the `srs` token, and `{sr:{...}}` replaces the whole list with the keys that are set to `t`:_
 * `{srs:{set:{<key1>:t,...<keyN>:f}}}` adds keys set to `t` and removes keys set to `f`. If the result would exceed the 30 entry list, it fails with status 107 and the list is unchanged. A number or string value fails with status 116.
 * `{srs:{clear:t}}` clears the list.
 * `{srs:{defa:t}}` restores the default list.
 * `{srs:n}` returns the current status report, under the key `srs`.

_The behaviors listed below describe build 440.22._

Incremental status report setup is supported as of build 440.22. Everything above still applies except that sending a status report setup string will add to the existing settings. Behaviors are:

 * `{sr:f}` removes all status reports (clears)
 * `{sr:t}` restores status reports to default settings for the stored profile
 * `{sr:{<key1>:t,...<keyN>:t}}` adds key1 through keyN to the status report list
 * `{sr:{<key1>:f,...<keyN>:f}}` removes key1 through keyN from the status report list


  - Lines may have a mix of t and f pairs
  - List ordering is not guaranteed in the case of mixed removes and adds in the same command

Error conditions:
  - All failures leave original status report list untouched
  - A key that is not recognized fails with STAT_UNRECOGNIZED_NAME (stat=100)
  - A value other than 't', or 'f' fails with STAT_INPUT_VALUE_RANGE_ERROR (stat=110)
  - An attempt to add an element that exceeds list max fails with STAT_INPUT_EXCEEDS_MAX_LENGTH (stat=107)
  - Malformed JSON (bad syntax) fails as usual (stat=111)
