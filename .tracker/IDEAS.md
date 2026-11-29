# Ideas

Prospective work. An idea taken up leaves this file in the commit that opens its spec; a dropped
idea stays, with its reason.

## Reference missions checked in DCS

The tests compare two builds (`test/fixtures/*/expected.miz`) with their recipes, but neither
mission has been opened in the Mission Editor or flown. Check them in DCS, fix what is wrong, and
build further test missions for what the helpers write and nothing checks yet, so the reference
is a mission known to work.

`example` was opened and flown on 2026-11-29 (DCS 2.9.32.30490): the Mission Editor shows its
groups, tasks, Game Master slot and trigger; in flight both scripts log, the SA-6 ignores the
invisible MQ-9, and the MQ-9 releases its four GBU-38s on the bombing point. `sa10` was opened
and started on 2026-11-29 (same version): the build and its trigger are right, and its EWR is
moved off a slope. Its scripts are stand-ins, so it does not show that Skynet runs.

## Templates for the maps not yet covered

`building-dcs-missions/templates/` covers only the maps the maintainer owns: Caucasus, Marianas,
Nevada, Persian Gulf, Sinai and Syria. DCS sells more (the current list is on its store). Someone who
owns one saves an empty mission on it (New, pick the map, Save), named after its `theatre` id in
lowercase; the `Templates` tests check the name, that it is empty and that it builds back unchanged.
Until then an agent asks the user for that template, as the skill says.
