# Ideas

Prospective work. An idea taken up leaves this file in the commit that opens its spec; a dropped
idea stays, with its reason.

## Reference missions checked in DCS

The tests compare two builds (`test/fixtures/*/expected.miz`) with their recipes, but neither
mission has been opened in the Mission Editor or flown. Check them in DCS, fix what is wrong, and
build further test missions for what the helpers write and nothing checks yet, so the reference
is a mission known to work.

## Templates for other maps

`building-dcs-missions` ships only `caucasus.miz`. Each map needs an empty mission saved by the
Mission Editor on it.

## DCS behaviour met by Skynet-IADS's in-sim suite

Seen while building that suite's scenarios, each confirmed in a run; worth a line in the skills
where it would have saved the search.

- **A waypoint task starts when the waypoint is reached.** `building-dcs-missions` says an attack
  task on an air-started group's first waypoint is ignored and goes on waypoint 2. If waypoint 2 is
  the end of the route, the attack starts only there: an F-16 told to fire a HARM from 70 km flew
  the whole route with both missiles on. Put waypoint 2 just after the start, carrying the task, and
  the route on to a third. Belongs in `writing-dcs-scripts` too: a group spawned by
  `coalition.addGroup` takes the same route table.
- **What the AI fires a HARM at.** At an SA-6's radar and a P-19, not at a 1L13 EWR, and never at a
  radar that is off (the SkynetMunitionTests campaign, confirmed again there).
- **`SetInvisible` hides from sensors, not from scripts.** An invisible aircraft is in no radar's
  detections, but `coalition.getGroups` still lists it: a script that reacts to any hostile aircraft
  nearby, seen or not, still reacts to it.
- **An EW radar far from a munition does not report it.** A 1L13 35 km and more away reported no bomb
  and no Maverick; a 55G6 2 km away reported every one within a second of release. A scenario
  measuring a reaction to munitions puts the EW radar beside the target.

## DCS behaviour met by an AI HARM run on an SA-10

Seen on 2026-11-28 (DCS 2.9.32.30490), scripting an AI F/A-18C that fires AGM-88C at an SA-10
(S-300PS) defended by an IADS script that keeps it dark until a target comes in range. Each was
measured from a script in the live mission, most with an immortal shooter so the run could not end
with a kill. Worth a line in `writing-dcs-scripts`, and in `building-dcs-missions` where it holds for
a group placed in the editor.

- **A group's main task bounds what its tasks can do.** An air-spawned group with `task = "Nothing"`
  and an `AttackUnit` (weaponType 32768, anti-radiation) on an emitting radar never fired; the same
  group with `task = "SEAD"` fired its four HARMs.
- **The AI picks its anti-radiation target when the attack task starts.** An `AttackUnit` given while
  the radar is off never fired, even though the radar emitted for the last 60 km of the approach.
  The same task pushed (`controller:pushTask`) once `Unit.getRadar()` returned true fired all four
  HARMs within 4 s. A script whose target may be dark at the start waits for it to emit, then gives
  the task.
- **What the AI fires a HARM at, continued** (see the Skynet-IADS idea above): at the SA-10's search
  radar `S-300PS 64H6E sr`, never at its tracking radar `S-300PS 40B6M tr`, with the radar emitting,
  through `AttackUnit` or `AttackGroup` on the site.
- **A shot-down aircraft is still there for a while.** After `S_EVENT_KILL` and `S_EVENT_UNIT_LOST`,
  `Group.getByName` still returns the group, `isExist()` is true and the unit falls as a wreck, with
  `getAmmo()` empty. A script that reads "no ammo left" as "it fired everything" is misled: count
  `S_EVENT_SHOT`, or search the world for the weapons in flight.
- **`S_EVENT_WEAPON_ADD` fires at birth**, once per store on the pylons, with no `weapon` field: not a
  launch.

