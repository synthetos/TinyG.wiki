Feed override lets a host speed up or slow down the feed rate of a running job, from 5% to 200%, without stopping it. It is available from firmware build 450.05.

The settings use the same names as g2core, so a host that already drives g2core's feed override can send the same commands.

## The settings

Token | Access | Meaning | Default
------|--------|---------|--------
`mfo` | read/write | Requested feed factor, 0.05 to 2.0 | 1.0
`mfoe` | read/write | Operator feed override enable, 0 or 1 | 1
`m48e` | read/write | Operator master override enable, 0 or 1 | 1
`mfc` | read only | Feed factor currently in effect | 1.0
`mcp` | read only | 1 if axis or motor speed limits capped the accepted speed | 0
`mfe` | read only | Effective permission: 1 only if `m48e`, `mfoe` and the program all allow override | 1

Set them like any other setting: `{"mfo":0.5}` in JSON or `$mfo=0.5` in text mode asks for 50%. Read them with `{"mfo":null}` or `$mfo`.

These values are never saved to EEPROM. Because of that they are accepted while a job runs, unlike saved settings, which are refused with status 117 during a job (see [Changing settings while a job runs](TinyG-Configuration-for-Firmware-Version-0.97#changing-settings-while-a-job-runs)). `$defa` does not change them, and they are not part of a settings backup.

* A factor outside 0.05 to 2.0, or an enable other than 0 or 1, is refused with status 110 and changes nothing.
* Writing a read-only token (`mfc`, `mcp`, `mfe`) is refused with status 104.
* `mfo`, `mfc`, `mcp` and `mfe` can be added to the status report list.

## When a change takes effect

The reply to `{"mfo":0.5}` confirms that the request was accepted. The machine changes speed at the next point in the planned path where it can reach the new speed smoothly, within its acceleration and jerk limits; `mfc` changes to the new factor at that moment. If no remaining part of the queued path can take the change, the request waits until one can.

In build 450.05 the factor takes effect only in the constant-speed part of a straight `G1` move that has more than about 0.17 s of constant speed left. Each new move starts at its programmed feed and `mfc` reads 1.0 until the factor is applied again part-way through that move. Arcs, rapids, inverse-time moves and short moves are not slowed, so on a job made of many short moves or arcs the override has little or no effect. On a single long straight move the change starts about 0.15 s after the request.

The factor scales the programmed feed rate. Axis and motor speed limits, acceleration and jerk still apply, so 200% does not promise twice the speed; `mcp` reports when a limit capped it. Read `vel` in a status report for the actual speed.

During a feedhold a new factor is accepted and used after resume. Changing the factor never resumes motion by itself.

## Permission: operator and program

Three switches must all allow override:

* `m48e` and `mfoe`, set by the host (the operator);
* the program's own permission, set by G-code in queue order: `M48` enables, `M49` disables, `M50` (or `M50 P1`) enables and `M50 P0` disables. Other P values are refused with status 161.

Writing `m48e` or `mfoe` to 1 cannot override an `M49` in the program. Changing permission keeps the requested factor. `M51` (spindle override) is not supported and returns status 132.

## Resets

A board reset, a job kill (^D) and program end (`M2`/`M30`, when it executes in the queue) restore the factor to 1.0, both operator switches to 1 and the program permission to enabled, following the [LinuxCNC program-end rule](https://www.linuxcnc.org/docs/html/gcode/m-code.html). A queue flush (`%`) or feedhold keeps the operator's requested factor.

## Change events

A host that wants to be told when the factor changes can enable events with `{"rt":{"ov":1}}` (`0` turns them off). Events are sent at most once per status report interval, each on its own line without a footer:

```
{"ov":{"v":1,"q":4,"mfo":1.500,"mfc":1.500,"mfe":1,"capped":true}}
```

`q` is a revision number that increases with every change. `{"rt":{"ov":null}}` asks for one event even when events are off. Events stay enabled after a job ends, so the host sees the reset. See [Runtime Session (rt)](Runtime-Session-(rt)) for the `rt` family; the older `rt` forms still work: `{"rt":{"mfo":0.5}}` is the same as `{"mfo":0.5}`, writing `rt.mfe` sets `mfoe`, and reading `rt.mfe` gives the effective permission `mfe`.

## Compared with g2core

The names and the "not saved" behaviour match g2core. TinyG switches override on by default and keeps the program's permission (`M48`/`M49`/`M50`) separate from the operator switches. Spindle and rapid override are not implemented: there are no `mto` or `ssoe` controls, and the spindle factor stays at 1.0.
