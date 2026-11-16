**The settings on this page are for firmware version 0.97.**
The version number can be found as the fv variable in the startup JSON message, or by typing $fv. Version 0.97 encompasses builds 412.01 - 440.xx and later.

If you have an older firmware version:
* [Configuration for Firmware Version 0.96](TinyG-Configuration-for-Firmware-Version-0.96)
* [Configuration for Firmware Version 0.95](TinyG-Configuration-for-Firmware-Version-0.95)
* [Configuration for Firmware Version 0.94](TinyG-Configuration-for-Firmware-Version-0.94-and-Earlier)

<br>
This page describes how configuration works in text mode from the [Command Line](TinyG-Command-Line). All configs on this page are also accessible in [JSON mode](JSON-Operation). Well almost. Those few commands that apply to only one mode or the other are noted.

**Note: If you are scripting or otherwise automating settings see [Scripting Settings](scripting-settings)**

### Unit conversion and numeric range

Settings expressed in linear units are converted to millimeters when G20 is active. The converted value must be finite; a value that overflows during conversion is refused with status 110 (value out of range), and the previous setting is kept. A finite number in the request can still be too large after conversion. Individual settings may impose tighter bounds. Rotary settings expressed in degrees are not converted; radius settings are lengths and do follow G20/G21.

Coordinate-offset settings `g54x` through `g59c` must lie between −1e18 and +1e18 in canonical units after conversion. An invalid write is refused with status 110 and leaves the stored offset unchanged. See [coordinate range](Gcode-Support#coordinate-range) for target checks during motion.

Integer settings must fit their storage range as well as any narrower range documented for the setting. Eight-bit values are limited to 0–255 and sixteen-bit values to 0–65,535. Larger values are refused with status 110 before storage; they do not wrap into a smaller value. Boolean and mode settings usually have much smaller allowed ranges.

### Changing settings while a job runs

Settings that are saved to EEPROM can only be changed while the machine is idle. While anything is running, a write to such a setting is refused with status 117 ("Setting refused: stop the job first") before it takes effect. "Running" means any of these:

* motion, homing, probing or jogging is in progress;
* the machine is in a feedhold;
* a command is queued that has not finished, including a lone G4 dwell.

The refusal changes nothing: the setting keeps its previous value, both in use and in EEPROM, and the job continues. There is no alarm and no hold. It applies in JSON and in text mode, for single settings and for groups. A group such as `{"x":{"vm":700,"jm":50}}` is refused as a whole; none of its values are applied. The same holds for a JSON line with several settings, such as `{"n":12345,"xvm":700}`: if any of them would be refused, the whole line is refused with status 117 and none of them is applied. The status report list (`$sr`) counts as a setting.

The [feed override](Feed-Override) values `mfo`, `mfoe` and `m48e` are not saved to EEPROM and can be changed while a job runs.

Reading settings is always allowed, and so are the commands that are not settings: feedhold, resume, queue flush, job kill and reset, status and queue reports, alarm and clear, and the `rt` runtime controls. [G10](Gcode-Support) coordinate offsets are G-code, not settings: they are accepted during a job and saved once motion has ended.

To change a saved setting, let the job finish, or stop it, and send the setting again.

# Summary / Cheat Sheet
Connect to the TinyG USB at 115,200 baud.
To see a value enter `$cmd`. To set a value enter `$cmd=value`.
Most commands are self explanatory. See the sections following the cheat sheet for those that require further explanation.
### JSON Cheat Sheet
All of the commands in this cheat sheet are also available using JSON, which is the preferred access method if you are writing a UI or controller. The equivalent JSON commands follow these examples:
<pre>
$1ma   equivalents: {"1ma":null}  {1ma:null}   {1ma:n}    {1:{ma:null}}
$1ma=0 equivalents: {"1ma":0}     {1ma:0}                 {1:{ma:0}}
</pre>
There are a few exceptions where JSON offers commands that are not available in text mode. These are noted. See also:

* [JSON Operation - for basic on JSON use](JSON-Operation)
* [JSON Details - more information](JSON-Details)

## Motor Groups
Settings specific to a given motor. There are 4 motor groups, numbered 1,2,3,4 as labeled on the TinyG board.<br><br>
_Please note: In TinyG the motor travel settings are independent of each other. You don't need to put them into an equation. The board does this for you. Please see note about this in the [Motor Settings](#motor-settings) section._

Setting | Description | Notes
--------|-------------|-----------------------------
[$1ma](#1ma---map-motor-to-axis) | Motor mapping to axis | Configures the axis to which this motor is connected (for Cartesian machines) Typically: $1ma=0, $2ma=1, $3ma=2, $4ma=3 to map motors 1-4 to X,Y,Z,A, respectively. Build 449: 0-5 (X-C); larger values fail with status 110
[$1sa](#1sa---step-angle-for-the-motor) | Step angle | Motor parameter indicating the angle traveled per whole step. Typical setting is $1sa=1.8 for 1.8 degrees per step (200 steps per revolution)
[$1tr](#1tr---travel-per-revolution) | Travel per revolution | How far the mapped axis moves per motor revolution. E.g 2.54mm for a 10 TPI screw axis
[$1mi](#1mi---microsteps) | Microsteps | Microsteps per whole step. Only 1, 2, 4 and 8 are supported. Other nonzero values are refused with status 110; zero is refused with status 108. Cannot be changed while a job runs (status 117)
[$1po](#1po---polarity) | Polarity | Set polarity for proper movement of the axis. 0=clockwise rotation, 1=counterclockwise - although these are dependent on your motor wiring, and axis movement is dependent on the mechanical system.
[$1pm](Power-Management) | Power management mode | 0=motor disabled, 1=motor always on, 2=motor on when in cycle, 3=motor on only when moving
[$1pl](#1pm---power-management-mode) | Power level (ARM only) | 0.000=no power to steppers, 1.00=max power to steppers

## Axis Groups
Settings specific to a given axis. There are 6 axis groups, X,Y,Z linear axes, and A,B,C rotary axes. Not all axes have all parameters.

Setting | Description | Notes
--------|-------------|-------
[$xam](#xam---axis-mode) | Axis mode | Normally this is =1 "normal". See details for setting.
[$xvm](#xvm---velocity-maximum) | Velocity maximum | Max velocity for axis, aka "traverse rate" or "seek"
[$xfr](#xfr---feed-rate-maximum) | Feed rate maximum | Sets maximum feed rate for that axis. Does NOT set the Gcode F word
[$xtn](#xtn-xtm---travel-minimum-travel-maximum) | Travel minimum | Minimum travel in absolute coordinates. Used by homing and soft limits
[$xtm](#xtn-xtm---travel-minimum-travel-maximum) | Travel maximum | Maximum travel in absolute coordinates. Used by homing and soft limits
[$xjm](#xjm---jerk-maximum) | Jerk maximum | Main parameter for acceleration management (Note: takes the place of a max acceleration value)
[$xjh](#xjh---jerk-homing) | Jerk Homing | Jerk used during homing operations. (found on axes XYZA only)
[$xjd](#xjd---junction-deviation) | Junction deviation | Sets the theoretical radius For cornering control. Larger values yield faster cornering, but more corner jerk.
[$ara](#ara---radius-value) | Radius setting | An artificial radius to convert incoming linear values to degrees. Found on rotational axes (ABC) only. Build 449: `$ara` is a length and follows G20/G21; the other A, B and C values (vm, fr, tn, tm, jm, jh, jd, sv, lv, lb, zb) are in degrees and are not converted by G20/G21.
[$xsn](#homing-settings) | Minimum switch mode | 0=disabled, 1=homing-only, 2=limit-only, 3=homing-and-limit, 4=probe (build 449; see [Probing](Probing-Description-and-Operation)) (XYZA only)
[$xsx](#homing-settings) | Maximum switch mode | 0=disabled, 1=homing-only, 2=limit-only, 3=homing-and-limit, 4=probe (build 449) (XYZA only)
[$xsv](#homing-settings) | Search velocity | Homing speed during search phase (drive to switch) (XYZA only)
[$xlv](#homing-settings) | Latch velocity | Homing speed during latch phase (drive off switch) (XYZA only)
[$xlb](#homing-settings) | Latch backoff | Maximum distance to back off switch during latch phase (drive off switch) (XYZA only)
[$xzb](#homing-settings) | Zero backoff | Offset from switch for zero in absolute coordinates (XYZA only)

## PWM Group (Pulse Width Modulation)
There is currently only one PWM channel (p1), but the configs are structured for multiple PWM groups. The PWM channel is set up to act as a remote control Electronic Speed Controller (ESC), but can be used for other PWM functions using these settings.

Setting | Description | Notes
--------|-------------|-------
$p1frq | Frequency | in Hz, e.g. 100
$p1csl | Clockwise speed low | In RPM - arbitrary units unless you calibrate it, e.g. 1000
$p1csh | Clockwise speed high | In RPM
$p1cpl | Clockwise phase low | 0.000 to 1.000, e.g. 0.125 for 12.5% phase angle
$p1cph | Clockwise phase high | 0.000 to 1.000
$p1wsl | Counter clockwise speed low | In RPM
$p1wsh | Counter clockwise speed high | In RPM
$p1wpl | Counter clockwise phase low | 0.000 to 1.000
$p1wph | Counter clockwise phase high | 0.000 to 1.000
$p1pof | Phase off | 0.000 to 1.000 used to set OFF phase for PWM devices that are not off at 0 phase

_Build 449, how the PWM output follows the spindle (also used for laser power):_
* _With M3 the duty cycle is `$p1cpl + (S - $p1csl) / ($p1csh - $p1csl) * ($p1cph - $p1cpl)`, with S first clamped to `$p1csl`..`$p1csh`. M4 uses the `$p1w..` values the same way. M5, and any alarm, shutdown or panic, set the duty cycle to `$p1pof`._
* _If `$p1csl` equals `$p1csh` (a single speed, e.g. a fixed-power laser), any S gives the high phase `$p1cph` (M4: `$p1wph`). Changed in edge-0.97 build 449 (E149): earlier builds computed 0/0 here and drove the output to almost 0%, below the off phase. A duty that cannot be computed (an invalid setting) leaves the output unchanged._
* Duty cycle values must be 0.000 to 1.000; a computed value outside that range is not applied and the output keeps its previous duty cycle. Equal low and high speed settings select the high phase, as described above.
* A duty of exactly 0 drives the PWM output continuously low, with no residual pulse. A duty of exactly 1 drives it continuously high. Returning to a duty strictly between 0 and 1 resumes timer-generated PWM. M5 uses `$p1pof`, so it drives the output low only when that off phase is 0.
* `$p1frq` is applied at power up and reset only. A successful write saves the frequency; it does not immediately retune the running output. See the frequency limits below.
* M3, M4, M5 and S are queued with the moves and the planner stops motion at each of them, so the PWM value cannot change on the fly during continuous motion (for example for laser power ramping). A queued S uses the spindle direction in effect when that command executes. A later M5 or program end already received by the host interface does not turn off that earlier speed command before it executes.

### PWM frequency limits

On the board's 32 MHz clock, `$p1frq` must be finite, no greater than 125,000 Hz, and representable by the selected timer divider. Values below 7 Hz return status 108; values above 125,000 Hz return status 109. Non-finite values and frequencies whose selected timer period is outside 1 through 65,535 return status 110. A refusal preserves the saved frequency and current output.

The representable bands are shown below. Lower endpoints are approximate; requests at a rounded boundary can be refused. Ordinary choices such as 8, 50, 100, 1,000 and 10,000 Hz avoid the narrow gaps between bands.

Accepted frequency, Hz | Selected divider
-----------------------|-----------------
32,000,000 / (64 × 65,535) through less than 61 (about 7.62951–61) | 64
32,000,000 / (8 × 65,535) through less than 122 (about 61.03609–122) | 8
32,000,000 / (4 × 65,535) through less than 244 (about 122.07218–244) | 4
32,000,000 / (2 × 65,535) through less than 488 (about 244.14435–488) | 2
32,000,000 / 65,535 through 125,000 (about 488.28870–125,000) | 1

## System Group
The system group contains the following global machine and communication settings. The system group can be listed by requesting `$sys`  or {"sys":""} in JSON mode

**Identification Settings**
These are reported on the startup strings and should be included in any support discussions.

Setting | Description | Notes
--------|-------------|-------
[$fb](#fb---firmware-build-number) | Firmware build | Read-only value, e.g. 435.05
[$fv](#fv---firmware-version) | Firmware version | Read-only value, e.g. 0.97
[$hp](#hp---hardware-platform) | Hardware platform | Read-only value, 1=Xmega, 2=Due, 3=v9(ARM). _Build 449: `$hp` can be set and is saved to EEPROM_
[$hv](#hv---hardware-version) | Hardware version | Read-write value, set this to to 6 for v6 and earlier boards, 7 or 8 for v7 and v8 boards, respectively. Defaults to 8
[$id](#id---unique-board-identifier) | Unique ID | Each board has a read-only unique ID

**Global System Settings**

Setting | Description | Notes
--------|-------------|-------
[$ja](#ja---junction-acceleration) | Junction acceleration | Global cornering acceleration value
[$ct](#ct---chordal-tolerance) | Chordal tolerance | Sets precision of arc drawing. Trades off precision for max arc draw rate
[$st](#st---switch-type) | Switch type | 0=NO, 1=NC
[$mt](#mt---motor-power-timeout) | Motor disable timeout | Number of seconds before motor power is automatically released. Maximum value is 40 million. Build 449: values are clamped to 0.1 - 4294967 seconds and the clamped value is returned
[$spep](#build-449-additions) | Spindle enable polarity | Build 449. 0=active low, 1=active high (default 1)
[$spdp](#build-449-additions) | Spindle direction polarity | Build 449. 0=clockwise is low, 1=clockwise is high (default 0)
[$prbp](Probing-Description-and-Operation) | Probe input polarity | Build 449. 0=normally open (default), 1=normally closed; independent of $st
[$os](#build-449-additions) | Optional stop enable | Build 449. 0=M1 is ignored (default), 1=M1 stops like M0. Not saved to EEPROM


**Communications Settings**
Set communications speeds and modes.

Setting | Description | Notes
--------|-------------|-------
[$ej](#ej---enable-json-mode-on-power-up) | Enable JSON mode | 0=text mode, 1=JSON mode
[$jv](#jv---set-json-verbosity) | JSON verbosity | 0=silent ... 5=verbose (see details)
[$js](#js---set-json-syntax) | JSON syntax | 0=relaxed, 1=strict
[$tv](#tv---set-text-mode-verbosity) | Text mode verbosity | 0=silent, 1=verbose
[$qv](#qv---queue-report-verbosity) | Queue report verbosity | 0=off, 1=filtered, 2=verbose. Build 449: 0=off, 1=single (`qr` only), 2=triple (`qr`, `qi`, `qo`)
[$sv](#sv---status-report-verbosity) | Status report verbosity | 0=off, 1=filtered, 2=verbose
[$si](#si---status-interval) | Status report interval | in milliseconds (50 ms minimum interval). Build 449: 100 ms minimum; smaller values are set to 100
[$ic](#ic---ignore-cr-or-lf-on-rx) | Ignore CR / LF on RX | REMOVED IN 0.97. Not needed.
[$ec](#ec---expand-lf-to-crlf-on-tx-data) | Enable CR on TX | 0=send LF line termination on TX, 1= send both LF and CR termination
[$ee](#ee---enable-character-echo) | Enable character echo | 0=off, 1=enabled
[$ex](#ex---enable-flow-control) | Enable flow control | 0=off, 1=XON/XOFF enabled, 2=RTS/CTS enabled
[$baud](#baud---set-usb-baud-rate) | Baud rate | 1=9600, 2=19200, 3=38400, 4=57600, 5=115200, 6=230400 -- 115200 is default

**Gcode Initialization Defaults**
Gcode settings loaded on power up, abort/reset and Program End (M2 or M30). Changing these does NOT change the current Gcode mode, only the initialization settings.

Setting | Description | Notes
--------|-------------|-------
[$gpl](#gpl---gcode-default-plane-selection) | Default plane selection | 0=XY plane (G17), 1=XZ plane (G18), 2=YZ plane (G19)
[$gun](#gun---gcode-default-units) | Default units mode | 0=inches mode (G20), 1=mm mode (G21)
[$gco](#gco---gcode-default-coordinate-system) | Default coordinate system | 1=G54, 2=G55, 3=G56, 4=G57, 5=G58, 6=G59. Build 449: other values fail with status 110
[$gpa](#gpa---gcode-default-path-control) | Default path control mode | 0=Exact path mode (G61), 1=Exact stop mode (G61.1), 2=Continuous mode (G64)
[$gdi](#gdi---gcode-distance-mode) | Default distance mode | 0=Absolute mode (G90), 1=Incremental mode (G91)

## Commands and Reports
These $configs invoke reports and functions

Command | Description | Notes
--------|-------------|-------
[$sr](#sr---status-report) | Request status report | SR also sets status report format in JSON mode
[$qr](#qr---queue-report) | Request queue report |
[$qf](#qf---queue-flush) | Flush planner queue | Used with '!' feedhold for jogging, probes and other sequences. Usage: {"qf":1}
[$md](Power-Management) | Disable motors | Unpower all motors
[$me](Power-Management) | Energize motors | Energize all motors with timeout in seconds
[$test](#test---run-self-test) | Invoke self tests | $test=n for test number; $test returns help screen in text mode
[$defa](#defa---reset-default-profile-settings) | Reset to factory defaults | $defa=1 to reset
$boot | Enter boot loader | $boot=1 enters boot loader
        ^x | Reset tinyG | cntl+x restarts tinyG same as hardware rest button
$help | Show help screen | Show system help screen; $h also works

Note: Status report parameters is settable in JSON only - see JSON mode for details

**Hidden System Settings**

The following settings are accessible but do not appear in the system group listings. This is because they really should not be messed with.

Setting | Description | Notes
--------|-------------|-------
[$ml](#ml--minimum-line-segment) | Minimum line length | Not present in build 449 (status 100)
[$ma](#ma---minimum-arc-segment) | Arc segment length | Build 449: kept only so old backups load. Reads 0; any finite value of 0 or more is accepted and ignored, other values fail with status 110
[$ms](#ms---minimum-segment-time-in-microseconds---refers-to-s-curve-interpolation-segments) | Segment timing | Not present in build 449 (status 100)
$net, $fd | Legacy | Build 449: kept only so old backups load. Read 0; 0 is accepted, other values fail with status 110

### Build 449 additions
_These rows exist in edge-0.97 build 449.01._

Setting | Description | Notes
--------|-------------|-------
$spep | Spindle enable output polarity | 0=active low, 1=active high. 0 or 1 only (status 110). Refused with status 117 while a job runs, and with status 106 while the spindle is on. Saved to EEPROM
$spdp | Spindle direction output polarity | 0=clockwise is low, 1=clockwise is high. Same rules as $spep
$prbp | Probe input polarity | 0=normally open, 1=normally closed. Refused with status 117 while a job runs. Saved to EEPROM
$os | Optional stop | 0=M1 does nothing, 1=M1 is a program stop like M0. 0 or 1 only. Defaults to 0 at power up; not saved
$pwr1 ... $pwr4 | Motor power state | Read-only. 1 if the motor driver is currently enabled, 0 if not. `{pwr:n}` returns all four. TinyG v8 has 4 motors, so there is no $pwr5 or $pwr6
$fstk | Free stack | Read-only diagnostic. Lowest number of unused stack bytes seen so far
$adc3 | ADC input 3 | Read-only. Raw signed 12-bit reading of ADC B input 3 (port B pin 3), referenced to VCC/1.6. M105 reports the same input
$spph, $spde, $coph | Not present | Not present (status 100). A feedhold stops motion only: spindle and coolant keep running. A saved value from an earlier build is dropped by the settings migration at first boot; every other setting is kept
<br>
<br>
# Settings Details
Settings are case insensitive - they are shown in upper case for emphasis only. The leading '1' can be any motor, 1-4, and the leading 'x' can be any axis (with some restrictions as noted).

## Motor Settings
_Note: In TinyG the motor travel settings are independent of each other. You don't need to put them into an equation - the board does that for you. For example, if you want run motor #1 with a 200 step per revolution motor, a 3mm GT2 timing belt with a 20 tooth pulley, and 8 microsteps you simply enter:_
* $1sa=1.8
* $1tr=60   (which is 3 * 20)
* $1mi=8

### $1MA - MAp motor to axis
Axes must be input as numbers, with X=0, Y=1, Z=2, A=3, B=4 and C=5. As you might expect, mapping motor 1 to X will cause X movement to drive motor 1. The example below is a way to run a dual-Y gantry such as a 4 motor Shapeoko setup. Movement in Y will drive both motor2 and motor4.

<pre>
 $1ma=0    Maps motor 1 to the X axis
 $2ma=1    Maps motor 2 to the Y axis
 $3ma=2    Maps motor 3 to the Z axis
 $4ma=1    Maps motor 4 to the Y axis
</pre>

### $1SA - Step Angle for the motor

Step angle and travel per revolution must be finite and greater than zero; microsteps must be a positive integer. Zero or negative step angle/travel, and zero microsteps, are refused with status 108. Changing any of these settings also validates the complete combination:

`steps per unit = 360 × microsteps / (step angle × travel per revolution)`

Both steps per unit and its reciprocal must be finite and positive. On the 50 kHz pulse timer, steps per unit must not exceed 270 billion, the limit at the smallest usable feed. A combination outside these limits is refused with status 110 before changing the setting. This is a geometry check, not permission to run at an arbitrary feed: motion is also limited by the [motor pulse rate](Gcode-Support#motor-pulse-rate-limit).

This is a decimal number which is often 1.8 degrees per step, but should reflect the motor in use. You might also find 0.9, 3.6, 7.5 or other values. You can usually read this off the motor label. If a motor is indicated in steps per revolution just divide 360 by that number. A 200 step-per-rev motor is 1.8 degrees, a 400 step-per-rev motor has 0.9 degrees per step.

<pre>
 $1sa=1.8This is a typical value for many motors
</pre>

### $1TR - Travel per Revolution
TR needs to be set to the distance the mapped axis will move for one revolution of the motor. - e.g. if motor 1 is mapped to the X axis, then $1tr applies to the Xaxis. If the machine is in mm mode (G21) the TR value for XYZ axes should be entered in mm. If in inches mode (G20) XYZ should be entered in inches. ABC axes are always entered in degrees. See examples below. _Build 449: `$1tr` is converted from inches in G20 for every motor, including motors mapped to A, B or C; enter TR for rotary axes while in G21._

For XYZ the travel-per-revolution value is usually the result of the lead screw pitch or pulley circumference.
* A 10 thread-per-inch (TPI) leadscrew moves 0.100" per revolution. TR in inches would be 0.100, or 2.54 in mm mode.
* A 0.500" radius pulley will travel 3.14159" per revolution, absent any other gearing. A typical value for a Shapeoko or Reprap belt driven machine is on the order of 36.540 mm per revolution. Don't take this as exact - you will need to do your own calibration on your machine to get this setting exact.

For ABC the travel-per-revolution value is entered in degrees. This value will be 360 degrees for an axis that is not geared down - one revolution = 360 degrees. The value for a geared rotary axis is 360 divided by the gear ratio. For example, a motor-driven rotary table with 4 degrees of table movement per handle rotation has a gear ratio of 90:1. The Travel per Revolution value should be set to 4.

Note that the travel-per-revolution is independent of the radius setting in the rotary axis settings. Set TR first to reflect the gearing, then set any Radius values if that is needed.  

Note that Travel per Revolution is a motor parameter, not an axis parameter as one might think. Consider the case of a dual Y gantry with lead screws of different pitch (how weird). The travel per revolution would be different for each motor.

<pre>
$1tr=2.54          Sets motor 1 to a 10 TPI travel from millimeters (2.54 mm per revolution)
</pre>

Note that the equation for units-per-step is:
<pre>
units = travel-per-revolution / ((360/step-angle) * microsteps)

Example: 0.00078125 mm = 1.25 / ((360/1.8) * 8)
</pre>

### $1MI - MIcrosteps
TinyG microsteps are set in firmware, not as hardware jumpers as on some other systems. The following microstep values are supported:

* 1 = no microsteps (whole steps)
* 2 = half stepping
* 4 = quarter stepping
* 8 = eighth stepping

<pre>
$3mi=8        Set 1/8 microsteps for motor 3
</pre>

Only 1, 2, 4 and 8 are accepted. Zero is refused with status 108 (value below minimum); any other integer is refused with status 110 (value out of range). A refusal leaves the previous microstep setting, motor scaling and driver pins unchanged. This restriction also applies when using external drivers through the breakout headers; match the external driver to a supported setting. Changes while a job runs are refused with status 117 (see [Changing settings while a job runs](#changing-settings-while-a-job-runs)).

_Note about Microsteps: It is a misconception that higher microstep values are better - beyond a certain point they are a detriment to performance. In a typical setup the total power delivered to the motor (and hence torque) will go down as you increase the microsteps, especially at higher speeds. Also, using microsteps to set the finest machine resolution is source of error as the shaft angle isn't necessarily going to be at the theoretical point. Don't just assume that 1/8 microstepping is the right setting for your application. Try out different settings to balance smoothness and power._

### $1PO - POlarity
Set to one of the following:

* 0 = Normal motor polarity
* 1 = Invert motor polarity

Polarity sets which direction the motor will turn when presented with positive and negative Gcode coordinates. It's affected by how you wired the motors and by mechanical factors. Set polarity so the indicated axis travels in the correct orientation for your machine.

Travel in X and Y is dependent on the conventions for your particular machine and CAD setup. Typically X is left/right movement, and Y is towards and away from you, but people often set up the machine to agree with the visualization their CAD program provides, and can depend on where you stand when operating the machine. Typically X+ moves to the right, X- to the left, Y+ away from you, and Y- towards you. Z is by convention the cutting axis, which is the vertical axis on a typical milling machine. Z+ should move up, and Z- should move down, into the work.

<pre>
$3po=0        Set polarity to normal
</pre>

### $1PM - Power Management mode
Power management is used to keep the steppers on when you need them and turn them off when you don't. See [Power Management](Power-Management) page.

## Axis Settings

### $xAM - Axis Mode
Sets the function of the axis.

* 0 = Disable. All input to that axis will be ignored and the axis will not move.
* 1 = Standard. Linear axes move in length units. Rotary axes move in degrees.
* 2 = Inhibited. Axis values are taken into account when planning moves, but the axis will not move. Use this to perform a Z kill or to do a compute-only run.
* 3 = Radius mode. (Rotary axes only) In radius mode gcode values are interpreted as linear units; either inches or mm depending on the prevailing G20/G21 setting. The conversion of linear units to degrees is accomplished using the radius setting for that axis. See $aRA for details.

<pre>
$zam=2      Inhibit the Z axis; $zam1 will restore standard operation
</pre>

_Build 449: X, Y and Z accept 0-2 and A, B, C accept 0-3; larger values fail with status 109._

**Coordinate range.** Keep every axis position within about 8.4 million motor steps (2<sup>23</sup>) of zero: position × steps per unit, where steps per unit = 360 × `$Nmi` / (`$Nsa` × `$Ntr`). Positions are 32-bit floating point, and beyond that range a single motor step can no longer be represented, so a move can stop with an internal error ("step rate exceeds DDA") that needs a reset. Linear axes never get near it (about 6.5 m at 1280 steps/mm, about 105 m at 80 steps/mm). A rotary axis that keeps turning one way can: at 44 steps per degree the limit is about 520 revolutions. On long rotary jobs, bring the machine position back near zero now and then with `G28.3`, for example `G28.3 A0` when the axis is at a whole number of turns. `G92` does not help: it shifts work coordinates, not the machine position.

### $xVM - Velocity Maximum

The velocity limit must be finite and at least 0.00001 mm/min for linear axes or 0.00001 degrees/min for rotary axes. The minimum is checked after converting linear values from inches. Smaller values, including zero and negative values, are refused with status 108 (value below minimum); conversion overflow is refused with status 110 (value out of range). A refused write leaves the previous setting unchanged. To disable an axis, use its axis-mode setting, such as `$xam=0`, rather than a zero velocity limit.

(aka traverse rate or seek rate). Sets the maximum velocity the axis will move during a G0 move (traverse). This is set in length units per minute for linear axes, degrees per minute for rotary axes.

Note that the max velocity is *per-axis*. Diagonal / multi-axis traverses will actually occur at the fastest speed the combined set of axes and the geometry will allow, and may be faster than the individual axis max velocities. For example, max velocity for X and Y are set to 1000 mm/min. For a 45 degree traverse in X and Y the toolhead would travel at 1414.21 mm/min.

<pre>
$xvm=1200        sets X maximum velocity (G0) to 1200 mm/min - assuming G21 is active (i.e. the machine is in MM mode)
$zvm=30.0        sets Z to 30 inches per minute - assuming G20 is active (i.e. inches mode)
$avm=36000       sets A to 100 revolutions per minute (360 * 100)
</pre>

### $xFR - Feed Rate maximum

The feed-rate limit has the same minimum and refusal rules as the velocity limit: at least 0.00001 mm/min for linear axes or 0.00001 degrees/min for rotary axes, checked after conversion. A smaller value is refused with status 108; conversion overflow is refused with status 110. A refused write leaves the previous setting unchanged. Even with valid settings, a move whose calculated duration is non-finite or exceeds 178,000 minutes is refused with status 110 before a planner buffer is taken.

Sets the maximum velocity the axis will move during a feed in a G1, G2, or G3 move. This works similarly to maximum velocity, but instead of actually setting the speed, it only serves to establish a "do not exceed" for Gcode F words. Put another way, the maximum feed rate setting is NOT used to set the Gcode's F value; it is only a maximum that may be used to limit the F value provided in a gcode file.

Axis feed rates should be equal to or less than the maximum velocity. See [TinyG Tuning](https://github.com/synthetos/TinyG/wiki/TinyG-Tuning) for more details.

<pre>
$xfr=1000       sets X max feed rate to 1000 mm/min - assuming G21 is active (i.e. the machine is in MM mode)
</pre>

### $xTN, $xTM - Travel Minimum, Travel Maximum
Defines the maximum extent of travel in that axis. This is used during homing. See [Homing](https://github.com/synthetos/TinyG/wiki/Homing-and-Limits-Description-and-Operation) for more details on how this is used.

Both values can be positive or negative, but maximum must be greater than minimum or equal to minimum. If minimum and maximum are equal the axis is treated as an infinite axis (i.e. no limits). This is useful for rotary axes - for example:
<pre>
$xtn = -1
$xtm = -1
or
$xtn = 0
$xtm = 0
</pre>

_Build 449: travel limits are also the soft limits. Soft limits are tested only when `$sl=1`, only for axes that have been homed, and not for an axis whose minimum and maximum are equal. A minimum or maximum of -1000000 or less disables that one end. A move that would exceed a soft limit is not made and puts the machine in ALARM (status 220); see [Alarms](TinyG-Alarms)._

### $xJM - Jerk Maximum

The jerk setting must be finite. After interpreting the million-unit notation and converting linear units, the minimum jerk is 1,000,000 mm/min³ for X, Y and Z, or 1,000,000 degrees/min³ for A, B and C. A smaller value, zero or a negative value is refused with status 108 (value below minimum), leaving the previous setting unchanged. In G21, `$xjm=1` selects the minimum using million-unit notation.

Sets the maximum jerk value for that axis. Jerk is settable independently for each axis to support machines with different dynamics per axis - such as Shapeoko with belts for X and Y, screws for Z, Probotix with 5 pitch X and Y screws and 12 pitch Z screws, and any machine with both linear and rotary axes.

Jerk is in units per minutes^3, so the numbers are quite large (but see note below). Some common values are shown in *millimeters* in the examples below

<pre>
$xjm=50,000,000          Set X jerk to 50 million MM per min^3. This is a good value for a moderate speed machine
$zjm=25,000,000          A reasonable setting for a slower Z axis
$xjm=5,000,000,000       X jerk for Shapeoko. Yes, that's 5 billion
</pre>

The jerk term in mm is measured in mm/min^3. In inches mode it's units are inches/min^3. So the conversion from mm to inches is 1/(25.4). The same values as above are shown in inches are:
<pre>
50,000,000 mm/min^3      is 1,968,504 in/min^3 2,000,000 would suffice
25,000,000 mm/min^3      is 984,251 in/min^3 1,000,000 would suffice
5,000,000,000 mm/min^3   is 196,850,400 in/min^3 200,000,000 would suffice
</pre>

Values up to and including 1,000,000 use million-unit notation; values greater than 1,000,000 are entered as full units. For example, `5000` selects 5 billion units/min³, and `1` selects 1 million units/min³ before linear-unit conversion. This convention applies to both motion and homing jerk. An accepted motion-jerk change updates the jerk used by subsequent planning, including when its previous value was very small.

For both `$xJM` and `$xJH`, the fully expanded jerk must also remain finite after any inch-to-millimeter conversion and the million-unit scaling. Overflow in that expanded value is refused with status 110 before the setting is stored. The previous jerk is kept.

### $xJH - Jerk Homing

Homing jerk uses the same finite-value and minimum-jerk rules as `$xJM`: at least 1,000,000 canonical units/min³ after conversion. A value below the minimum is refused with status 108, leaving the previous setting unchanged.

Sets the jerk value used for homing to stop movement when switches are hit or released. You generally want this value to be larger than the $xJM value, as this determines how fast the axis will stop once it hits the switch. You generally want this as fast as you can get it without losing steps on the accelerations.

### $xJD - Junction Deviation

Junction deviation must be finite and between 0.00001 and 1,000,000, inclusive, in canonical units: millimeters for X, Y and Z, degrees for A, B and C. Linear values are checked after conversion from inches; rotary values remain in degrees. Values below the minimum are refused with status 108. Non-finite values or values above the maximum are refused with status 110. A refused write leaves the previous setting unchanged.

This one is somewhat complicated. Junction deviation - in combination with Junction Acceleration ($JA) from the system group - sets the velocity reduction used during cornering through the junction of two lines. The reduction is based on controlling the centripetal acceleration through the junction to the value set in JA with the junction deviation being the "tightness" of the controlling cornering circle. An explanation of what's happening here can be found on [Sonny Jeon's blog: Improving grbl cornering algorithm] (http://onehossshay.wordpress.com/2011/09/24/improving_grbl_cornering_algorithm/ onehossshay.wordpress.com/2011/09/24/improving_grbl_cornering_algorithm/).

It's important to realize that the tool head does not actually follow the controlling circle - the circle is just used to set the speed of the tool through the defined path. In other words, the tool does go through the sharp corner, just not as fast. This is a Gcode G61 - Exact Path Mode operation, not a Gcode G64 - Continuous Path Mode (aka corner rounding, or splining) operation.

While JA is set globally and applies to all axes, JD is set per axis and can vary depending on the characteristics of the axis. An axis that moves more slowly should have a JD that is less than an axis that can move more quickly, as the larger the JD the faster the machine will move through the junction (i.e. a bigger controlling circle). The following example has some representative values for a Probotix Fireball V90 machine. The V90 has 5 TPI X and Y screws, and 12 TPI Z. All values in MM.

<pre>
 $xJD 0.05     Units are mm
 $yJD 0.05
 $zJD 0.02     Setting Z to a smaller value means that moves with a change in the Z component will move proportionately slower depending on the contribution in Z.
 $JA 200,000   Units are mm/min^2. As before, commas are ignored and are provided only for clarity
</pre>

### $aRA - Radius value

The A, B and C radius settings must be finite, greater than zero and no greater than 1,000,000 mm after conversion, even when radius mode is not currently selected. Zero and negative radii are refused with status 108. A radius above the maximum, conversion overflow, or a radius whose degrees-per-unit conversion is not positive and finite is refused with status 110. The old value is kept. If a rotary move cannot be converted to a finite angle using the stored radius, the move is refused with status 110 rather than being queued.

The radius value is used by rotational axes only (A, B and C) to convert linear units to degrees when in radius mode.

For example; if the A radius is set to 10 mm it means that a value of 62.8318531 mm will make the A axis travel one full revolution - as 62.383... is the circumference of the circle of radius R ( 2*PI*R, or 10 * 2 * 3.14159...) (Assuming $nTR = 360 -- see note below). Receiving the gcode block `G0 A62.83` will turn the A axis one full revolution (360 degrees) from a starting position of 0. All internal computations and settings are still in degrees - it's just that gcode units received for the axis are converted to degrees using the specified radius.

Note that the Travel per Revolution value ($1TR) is used but unaffected in radius mode. The degrees per revolution still applies, it's just that the degrees were computed based on the radius and the Gcode axis values. See Travel per Revolution (See $1TR) in the motor group.

### Homing Settings
Please see [TinyG Homing](https://github.com/synthetos/TinyG/wiki/Homing-and-Limits-Description-and-Operation) for details and more help on homing settings:

* $xSN - Minimum switch mode
* $xSX - Maximum switch mode
* $xSV - Homing Search Velocity
* $xLV - Homing Latch Velocity
* $xLB - Homing Latch Backoff
* $xZB - Homing Zero Backoff

By way of example, my Shapeoko is set up this way:

Setting | Description | Example
--------|-------------|--------------
$ST | Switch Type | 1=NC
$XJH | X Homing Jerk | 10000000000 (10 billion)
$XSN | X Minimum Switch Mode | 3=limit-and-homing
$XSX | X Maximum Switch Mode | 2=limit-only
$XTM | X Travel Maximum | 180 mm
$XSV | X Homing Search Velocity | 3000 mm/min
$XLV | X Homing Latch Velocity | 100 mm/min
$XLB | X Homing Latch Backoff | 20 mm
$XZB | X Homing Zero Backoff | 3 mm
||
$YJH | Y Homing Jerk | 10000000000 (10 billion)
$YSN | Y Minimum Switch Mode | 3=limit-and-homing
$YSX | Y Maximum Switch Mode | 2=limit-only
$YTM | Y Travel Maximum |  180 mm
$YSV | Y Homing Search Velocity | 3000 mm/min
$YLV | Y Homing Latch Velocity | 100 mm/min
$YLB | Y Homing Latch Backoff | 20 mm
$YZB | Y Homing Zero Backoff | 3 mm
||
$ZJH | X Homing Jerk | 100000000 (100 million)
$ZSN | Z Minimum Switch Mode | 0=disabled (with NC switches it's important all unused switches are disabled)
$ZSX | Z Maximum Switch Mode | 3=limit-and-homing
$ZTM | Z Travel Maximum | 100 mm
$ZSV | Z Homing Search Velocity | 1000 mm/min
 $ZLV | Z Homing Latch Velocity | 100 mm/min
$ZLB | Z Homing Latch Backoff | 10 mm
$ZZB | Z Homing Zero Backoff | 5 mm
||
$ASN | A Minimum Switch Mode | 0=disabled
$ASX | A Maximum Switch Mode | 0=disabled
<br>
<br>
## System Group Settings
These are general system-wide parameters and are part of the "sys" group.
<br>
### Identification Settings

### $FB - Firmware Build number
Read-only value. Example `$fb=345.06`<br>
Indicates the build of firmware and changes frequently. Please provide this number in any communication about an issue.

### $FV - Firmware Version
Read-only value. Example `$fv=0.97`<br>
Indicates the major version of the firmware; changes infrequently. Generally all settings, behaviors and other system functions will remain the same within a version - that's why this page is useful for all 0.97 versions.

### $HP - Hardware Platform
Read-only value. Returns:
_(Build 449: `$hp` can be set and the value is saved to EEPROM; it is not used to change behavior.)_
* 1 = TinyG Xmega series
* 2 for Arduino Due G2 (ARM)
* 3 for TinyG v9 G2 (ARM)

### $HV - Hardware Version
Read-write value. Used to set behaviors inside the firmware. Defaults to 8 for v8. If you have a TinyG v6 or earlier you must set this value to 6. _Build 449: values above 8 fail with status 109; setting it re-initializes the port bindings and switches._

### $ID - Unique Board Identifier
Read-only value.

###Global System Settings

### $JA - Junction Acceleration

Junction acceleration must be finite and greater than zero. Zero and negative values are refused with status 108 (value below minimum). A value that cannot remain positive and finite after conversion to millimeters is refused with status 110 (value out of range). The previous setting is kept when the write is refused.

In conjunction with the global $jd setting sets the cornering speed. See $jd for explanation

<pre>
$ja=50000   - 50,000 mm/min^2 - a reasonable value for a modest performance machine
$ja=200000  - 200,000 mm/min^2 - a reasonable value for a higher performance machine
</pre>

### $CT - Chordal Tolerance
Arcs are generated as sets of very short straight lines that approximate a curve. Each line is a "chord" that spans the endpoints of that segment of the arc. Chordal tolerance sets the maximum allowable deviation between the true arc and straight line that approximates it - which will be the value of the deviation in the middle of the line / arc.

Setting chordal tolerance high will make curves "rougher", but they can execute faster. Setting it smaller makes smoother arcs that may take longer to execute. `$ct` must remain finite and strictly greater than zero after conversion to millimeters. Zero, negative zero, negative values and conversion overflow are refused with status 110 (value out of range), leaving the previous setting unchanged. An arc using an invalid stored tolerance is also refused with status 110 before arc calculation.
<pre>
$ct=0.01   - Normally a good value (in mm)
</pre>

_Build 449: the number of arc segments is set by `$ct` and by a minimum segment time; there is no minimum arc segment length setting (`$ma` is ignored). `$ct` is converted from inches in G20._

### $SL - Soft Limit Enable
0 = soft limits off (default), 1 = soft limits on. These are the only accepted values. Any other integer is refused with status 110 (value out of range), leaving the previous setting unchanged. For example, sending 256 cannot disable enabled soft limits by wrapping to zero. See $xTN and $xTM.

### $ST - Switch Type
Sets the type of switch used for homing and/or limits. All switches must be of the same type (mixes are not supported).
<pre>
$st=0   - Normally Open switches (NO)
$st=1   - Normally Closed switches (NC)
</pre>

Note that probing cycles (G38.2) will work regardless of the switch setting. Probing (currently) assumes a normally open switch in the Z minimum position. During the probe cycle switches are set to NO (and ignored). They are restored to their actual $st setting when probing is complete. _Build 449: the probe is the one X, Y or Z switch input whose mode is 4, and its polarity is set by `$prbp`, independently of `$st`. Other switches keep their limit function during the probe. See [Probing](Probing-Description-and-Operation)._

### $MT - Motor Power Timeout
Sets the number of seconds motors will remain powered after the last 'event'. E.g. set to 60 to keep motors powered for 1 minute after a move completes. Only applies to motors with power management modes that actually time out the motors (modes 2 and 3). See also $ME and $MD commands, further down this page.
<pre>
$mt=5        - Keep motors energized for 5 seconds after last movement command
$mt=1000000  - Keep motors energized for 1 million seconds after last movement command (11.57 days)
</pre>

See also [Power Management](Power-Management)
### Communications Settings

### $EJ - Enable JSON Mode on Power Up
This sets the startup mode. JSON mode can be invoked at any time by sending a line starting with an open curly '{'. JSON mode is exited any time by sending a line starting with '$', '?' or 'h'

<pre>
$ej=0      - Disable JSON mode on power-up and reset
$ej=1      - Enable JSON mode on power-up and reset
</pre>

_Note: The two startup lines on reset will always be in JSON format regardless of setting in order to allow UIs to sync with an unknown board._

_Note: Disabling JSON mode using JSON `{ej:0}` will return a response in text mode (typically `stat:N`. Since you just disabled JSON mode your response will be in text mode. Parsers beware._

### $JV - Set JSON verbosity
Sets how much information is returned in JSON mode. If you are using JSON mode with high-speed files (many short lines at high feed rates) you probably do not full verbose mode (5).
<pre>
$jv=0 - Silent   - No response is provided for any command
$jv=1 - Footer   - Returns footer only - no command echo, gcode or messages
$jv=2 - Messages - Returns footers, exception messages and gcode comment messages
$jv=3 - Configs  - Returns footer, messages, config commands
$jv=4 - Linenum  - Returns footer, messages, config commands, and gcode line #s
$jv=5 - Verbose  - Returns footer, messages, config commands, and gcode blocks
</pre>

_Note that if you set verbosity to 0 using JSON mode you will not get a response, as that's what you just told it to do (i.e. not respond). `{jv:0}` or `{"jv":0}` will not return a response. Parsers beware._

### $JS - Set JSON syntax
Sets relaxed or strict syntax for JSON messages. See [JSON Syntax](JSON-Operation#json-syntax-option---relaxed-or-strict) for details.

### $TV - Set Text mode verbosity
Sets how much information is returned in text mode. We recommend using Verbose, except for very special cases.
<pre>
$tv=0      - Silent - no response is provided
$tv=1      - Verbose - returns OK and error responses
</pre>

### $QV - Queue Report Verbosity
Queue reports return the number of available buffers in the planner queue. The planner queue has 28 buffers and therefore can have as many as 28 Gcode blocks queued for execution. An empty queue will report 28 available buffers. A full one will report 0. _Build 449: the planner pool has 32 buffers, and a new input line is read only while at least 12 are free._

Using the planner queue depth as a way to manage flow control when sending a Gcode file is actually a much better way than managing the serial input buffer. If you keep the planner full to about 2 blocks available it will run really smoothly. You also want to make sure the queue doesn't starve, say - more than 20 blocks available.

Verbosity settings are:
<pre>
$qv=0      - Silent - queue reports are off
$qv=1      - Single - returns reports when depth changes and is above hi water mark or below low water mark
           (build 449: there are no water marks; a report is requested every time buffers are added or removed, throttled while arcs are being generated)
$qv=2      - Triple - returns queue reports for every block queued to the planner buffer
</pre>

You can also get a manual queue report by sending [$qr](https://github.com/synthetos/TinyG/wiki/TinyG-Configuration-for-Firmware-Version-0.97#qr---queue-report)

_Note: In general you don't want to fill up the buffer with more than 24 commands as some Gcode blocks can occupy multiple planner buffer slots (4 are allowed)._

### $SV - Status Report Verbosity
Please see [Status Reports](https://github.com/synthetos/TinyG/wiki/Status-Reports) for a discussion of $sv and $si status report settings.
<pre>
$sv=0      - Silent   - status reports are off
$sv=1      - Filtered - returns only changed values in status reports
$sv=2      - Verbose  - returns all values in status reports
</pre>

### $SI - Status Interval
The interval is an integer from 100 through 2,147,483,647 ms. A smaller nonnegative value is raised to 100 ms and the applied value is returned. A value above the maximum is refused with status 110, leaving the previous interval unchanged. Report scheduling uses elapsed time, so system-clock rollover does not trigger an early report or an extended wait. A pending report keeps the interval captured when it was requested; a changed setting applies to later requests.
<pre>
$si=250    - Status interval in milliseconds
</pre>

### $IC - Ignore CR or LF on RX
_Note: IC was removed in 0.97. Lines may be terminated with any combination of <CR>, <LF>, <CR<LF>, <LF<CR>. It doesn't matter anymore._

### $EC - Expand LF to CRLF on TX data
If this setting is OFF returned lines have a single <LF>. If on they are terminated with <CR><LF> (2 characters).
<pre>
$ec=0      - off
$ec=1      - on
</pre>

### $EE - Enable Character Echo
This should be disabled for JSON mode. In text mode it's optional either way.
<pre>
$ee=0      - Disable character echo
$ee=1      - Enable character echo
</pre>

### $EX - Enable Flow Control
<pre>
$ex=0      - Disable flow control
$ex=1      - Enable XON/XOFF flow control protocol
$ex=2      - Enable RTS/CTS flow control protocol
</pre>

### $BAUD - Set USB Baud Rate
The default baud rate for the USB port is 115,200 baud. The following additional baud rates may be set. The sequence for changing the baud rate is: (1) Issue the $baud command, (2) wait for a response verifying the command, (3) change to the new baud rate.
<pre>
$baud=0     - Illegal baud rate setting. Returns an error
$baud=1     - 9600
$baud=2     - 19200
$baud=3     - 38400
$baud=4     - 57600
$baud=5     - 115200
$baud=6     - 230400
</pre>

_Build 449: values other than 1-6 fail with status 110. The baud rate is changed after the response has been sent. It is not saved to EEPROM: the port is at 115200 after every power up or reset._

#### Gcode Default Parameters
These parameters set the values for the Gcode model on power-up or reset. They do not affect the current gcode dynamic model. <br><br>
For example, entering $gun=0 will cause the system to start up from reset or power up in inches mode, but will **not** change the system to inches mode when it is entered. A G20 or G21 received in the Gcode stream will change the units to inches or MM mode, respectively. On reset or restart they will change back to the $gun setting.

These parameters are reported as part of the "sys" group.

### $GPL - Gcode Default Plane Selection
<pre>
$gpl=0      - G17 (XY plane)
$gpl=1      - G18 (XZ plane)
$gpl=2      - G19 (YZ plane)
</pre>

### $GUN - Gcode Default Units
<pre>
$gun=0      - G20 (inches)
$gun=1      - G21 (millimeters)
</pre>

### $GCO - Gcode Default Coordinate System
<pre>
$gco=1      - G54 (coordinate system 1)
$gco=2      - G55 (coordinate system 2)
$gco=3      - G56 (coordinate system 3)
$gco=4      - G57 (coordinate system 4)
$gco=5      - G58 (coordinate system 5)
$gco=6      - G59 (coordinate system 6)
</pre>

### $GPA - Gcode Default Path Control
<pre>
$gpa=0      - G61 (exact path mode)
$gpa=1      - G61.1 (exact stop mode)
$gpa=2      - G64 (continuous mode)
</pre>

### $GDI - Gcode Distance Mode
<pre>
$gdi=0      - G90 (absolute mode)
$gdi=1      - G91 (incremental mode)
</pre>

## Coordinate System and Origin Offsets
### $g54x - $g59c
Coordinate system offsets are the values used by G54, G55, G56, G57, G58 and G59 commands to define the offsets from the machine (absolute) coordinate system for X,Y,Z,A,B and C. G54-G59 correspond to the Gcode coordinate systems 1-6, respectively.

By convention G54 is often set to no offsets (all zeroes) so it is the same as the machine's absolute coordinate system. This is true because the G53 command "move in absolute coordinates" is only in effect for the current Gcode block. After that the dynamic model reverts to the coordinate system previously in effect. So if you want to say in absolute coordinates you need a persistent machine coordinate system, by convention G54.

Another convention is to set G55 to your common coordinate system, we set this to be 0,0 in the middle of the table. So once you have zeroed issuing g55 g28 will set to this system and position the head in the middle of the table. (Note: this can be done on one line of gcode - it does not need to be 2 separate commands).

G54-G59 offsets can be set per the following example:
<pre>
$g54x=0         Set G54 to be the same as the machine coordinate system
$g54y=0
$g54z=0
$g54a=0
$g54b=0
$g54c=0

$g55x=90.0      Set G55 to be in the middle of the table
$g55y=90.0
$g55z=0
$g55a=0
$g55b=0
$g55c=0
</pre>

In JSON mode you can set a coordinate system in a single command. Only those axes specified are changed.
<pre>
{"g55"":{"x":90,"y":90,"z":"0"}}
</pre>

#### Displaying Offsets
Offsets can be displayed individually

`$g54x` - returns a single value

...or as a group:
`$g54` - returns all 6 values in the G54 group
`$g92` - returns all 6 values of the origin offset group

...or all together:
`$o` - returns all offsets in the system (not available in JSON)

Note: the G54-G59 settings are persistent settings that are preserved between resets (i.e. in EEPROM), unlike the G92 origin offset settings and the G28 and G30 "go home" settings which are just in the volatile Gcode model and are thus not preserved.

#### G10 Operation

G10 L2 sets coordinate offsets directly; G10 L20 calculates offsets from the current position. For example, `G10 L2 P2 X20` sets the X offset of G55 to 20 in the current units.

When idle, TinyG saves changed offsets before replying to G10. A sender that waits for each response can send the next G10 immediately after the reply. Writes requested during motion are saved later; see [G10 reply and persistence timing](Gcode-Support#g10-set-parameters-offsets).

### $SR - Status Report
Returns a status report or set the contents of a status report (JSON only). Identical to ? command. See [Status Reports]() for details.

### $QR - Queue Report
Manually request a queue report. See [$QV](https://github.com/synthetos/TinyG/wiki/TinyG-Configuration#qv---queue-report-verbosity) for details.

### $QF - Queue Flush
Removes all Gcode blocks remaining in the planner queue. This is useful to clear the buffer after a feedhold to create homing, jogging, probes and other cycles.

_Build 449: `$qf=1` / `{qf:1}` works like the `%` character: it is honored only during a feedhold, and it also discards all buffered host input. Reading `$qf` does nothing. See [Feedhold and Resume](TinyG-Feedhold-and-Resume#single-character-controls-in-edge-097-build-449)._

### $MD - Motor De-energize
Unpower all motors. See [Power Management](Power-Management)

### $ME - Motor Energize
Energizes all non-disabled motors. Motors will time out according to their power management a mode and timeout value. See [Power Management](Power-Management)

_Build 449: `$me=N` keeps the motors energized for N seconds instead of the `$mt` timeout. `$md=N` (N = 1-4) de-energizes motor N only._

### $TEST - Run Self Test
Execute `$test` to get a listing of available tests. Run `$test=N`, where N is the test number.

The JSON form is `{"test":n}`. While the selected test reads its program from flash, TinyG does not read commands from the host. Incoming serial bytes still occupy the receive ring, which has **248 usable bytes**. Repeated status queries, including polling every 100 ms, can fill it during the test; later bytes are lost and the board reports `input lost` and alarms when it resumes reading them. This is a real receive overrun.

Suspend host polling and command streaming while the flash test owns the input source. The reply to `{"test":n}` acknowledges starting the test, not its completion. Replies generated by the test must not be mistaken for acknowledgements of later host requests. When the test finishes, resume with [matched transaction IDs](Text-Wrappers-and-Transaction-IDs#matching-requests-and-replies).

Use **Ctrl-X (`^X`, byte `0x18`) to abort the self-test**. Feedhold (`!`), queue flush (`%`) and job kill do not cancel the flash program source; they are not substitutes for resetting out of a self-test.

### $DEFA - Reset default profile settings
TinyG comes with a set of defaults pre-programmed to a specific machine profile. The default profile is set for a relatively slow screw machine such as the Zen Toolworks 7x12. Other default profiles are settable at compile time by including the right settings_XXXXXX.h file. If you are having trouble with your settings and want to revert to the default settings enter: `$defa=1`  

_Build 449: the value must be 1 (true); `$defa` without a value, or any other value, shows the help screen instead._

***WARNING*** This will revert all settings to defaults. Do a screencap of the $$ dump if you want to refer back to the current settings

#### Settings that do not load at startup
At power up and reset TinyG reads every saved setting from EEPROM. A saved value that its setting refuses (for example one left by an older firmware, or a damaged byte) is not used: that setting runs on its default from the machine profile, so the board always starts with valid values and keeps answering.

Once TinyG is ready it sends one exception report naming the settings it restored, with status 118, for example:
<pre>
{"er":{"fb":450.02,"st":118,"msg":"Settings restored to defaults - 1mi,xvm"}}
</pre>
Up to eight settings are named, then `(+N more)`. The report is sent whatever the JSON verbosity. The value saved in EEPROM is not changed: check the named settings and send them again to save valid values. If even a default cannot be applied (a firmware fault), that setting keeps its previous value and is reported separately with status 90.

## Hidden Parameters
These parameters are not part of any group and generally should not be changed. Serious malfunction can occur if these are not set correctly

### $ML- Minimum Line Segment
Don't change this unless you are seriously tweaking TinyG for your application. It can cause many things to break. This value does not appear in system group listings ($sys)
<pre>
$ml=0.08    - Do not change this value
</pre>

_Not present in build 449 (status 100)._

### $MA - Minimum Arc Segment
Don't change this unless you are seriously tweaking TinyG for your application. It can cause many things to break. This value does not appear in system group listings ($sys)
<pre>$ma=0.10    - Do not change this value
</pre>

_Build 449: kept only so old backups load. It reads 0; any finite value of 0 or more is accepted and ignored._

### $MS - Minimum Segment time in microseconds - Refers to S-curve interpolation segments
Don't change this unless you are seriously tweaking TinyG for your application. It can cause many things to break. This value does not appear in system group listings ($sys)
<pre>
$ms=5000  - Do not change this value
</pre>

_Not present in build 449 (status 100)._
