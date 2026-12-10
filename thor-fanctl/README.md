# fanctl — fan profiles for the AYN Thor on LineageOS

A Magisk module that changes fan behaviour by **adjusting thermal trip points**,
never by overriding `pwm1` or `cur_state`. The `step_wise` governor stays in
charge, every trip remains present, and thermal protection is never removed —
only rescheduled.

## Requires

Magisk and root. Nothing else.

Optionally paired with **`thor-fan-tile`**, a Quick Settings tile. The module is
fully usable without it — the CLI is the whole feature.

## Version compatibility

`thor-fan-tile` depends on exactly these:

```
fanctl get
fanctl quiet | balanced | performance
```

`fanctl get` is also the tile's presence check: a non-zero exit is read as
"module not installed or root denied". Removing or renaming `get` makes the
tile look permanently inactive.

## Why trip points

The fan is a thermal cooling device (`type=pwm-fan`, `max_state 8`) driven by
the governor from five zones. **Always resolve it by type, never by index** —
`cooling_device*` numbering follows driver probe order and shifts across
boots (it was 34 on 2026-10-20 and 35 on 2026-10-21, same build). Writing `pwm1` directly
is overwritten at the next evaluation. Moving a trip changes the governor's
*input*, which is both effective and safe.

## The defect this was built for, and its upstream fix

`usb-therm` tripped at **43 °C → fan state 6-7** (pwm 120-150), while the CPU
ladder only reaches state 6-7 at **80 °C**. Those values were inherited
verbatim from Qualcomm's `kalama-sg-hhg` reference design, where they drove a
0-100 `fancontroller` at 80/100. The connector sits near 43 °C whenever the
device is charging, so the fan held ~47 % duty with the SoC idle below 40 °C.

**LineageOS has fixed that upstream.** `usb-therm`'s two fan trips became
**47 °C → state 1-2** and **52 °C → state 3-4**, leaving the higher states to
the CPU and GPU zones — [change 517882][fix], merged 2026-12-09, closing
[LineageOS/issues#816][issue], which this project reported and diagnosed.
`odin2thor` nightlies are weekly on Mondays, so the first build carrying it is
**20261214**.

**From v0.6.0 this module detects that and stands down on `usb-therm`.** A
recorded stock trip at or above `USB_RELAXED_AT` (47000, upstream's value)
means the zone is already relaxed, and every mode then leaves it exactly as
found. Raising it to 60 °C would only strip upstream's deliberate low-end
assist, which is the opposite of helpful.

So what the module is for depends on the build:

- **up to 20261207** — it fixes the 43 °C trip *and* offers tiers.
- **20261214 onward** — the fix is upstream's. `fanctl` becomes a
  **ladder-only** adjustment, and `quiet` *is* upstream thermal policy.

Upstream still declines any user-facing fan control ([#816][issue]), so the
tiers have no official equivalent either way.

The detection is by trip *temperature*, because sysfs does not expose the fan
state a cooling map requests — only the trip it hangs off. That is the same
gap that made the original defect invisible from sysfs alone. The decision is
taken once, from the **first** `usb-therm` fan trip, and applied to the whole
zone, so it can never end up half-managed with the two trips crossed.

[fix]: https://review.lineageos.org/c/LineageOS/android_kernel_ayn_qcs8550-devicetrees/+/517882
[issue]: https://github.com/LineageOS/issues/issues/816

## Modes

| Mode | usb-therm | CPU/GPU ladder |
|---|---|---|
| `quiet` | first trip raised to **60 °C**, second keeps the stock gap | untouched (stock) |
| `balanced` | same | shifted **-5 °C** (ramps sooner) |
| `performance` | same | shifted **-10 °C** (ramps sooner still) |
| `default` | restored from recorded originals | restored |

All three tiers apply the same `usb-therm` plan and differ only in the ladder.
What that plan is depends on the recorded originals:

| recorded originals | all three tiers apply |
|---|---|
| 43000 / 45000 (to 20261207) | 60000 / 62000 — **managed** |
| 47000 / 52000 (20261214 on) | 47000 / 52000 — **untouched** |

When managed, the first trip gets `USB_QUIET_TEMP` (60 °C) and the second keeps
whatever gap the originals had, with a 2 °C minimum; both stay under
`USB_CEILING` (70 °C), so the clamp is never reached.

`fanctl status` says which of the two applies, so you never have to infer it.

**On a relaxed build every mode is strictly-more-cooling-or-equal versus
stock**, because the only thing any tier does is lower ladder trips.
`quiet` and `default` then produce byte-identical plans — both are upstream
policy — and that is asserted in `tests/test_plan.sh` rather than left implied.

`quiet`, `balanced` and `performance` are the three user-facing tiers, and they
are what the picker in `thor-fan-tile` offers. `default` is a CLI-only restore
used by `uninstall.sh`.

**Why `default` is still not in the picker.** It was excluded because stock
contained the 43 °C `usb-therm` trip, so "go back to stock" meant "go back to
the loud fan", and the way to get there is disabling the module, not picking a
mode. On a relaxed build there is no longer anything to go back *from*:
`quiet` already is upstream policy. Either way the picker needs three entries,
not four — a fourth would also have to be ranked against the others for
`thor-appwatch`'s `max(baseline, top, bottom)`, and "stock" has no honest place
on that axis (it adds *more* fan at idle than `quiet` and the *same* under
load). So the three tiers stay, and `FanMode.STOCK` stays report-only.

```
fanctl status | quiet | balanced | performance | default [--dry-run]
fanctl get | json | selftest | discover | capture [--force]
```

## Safety design

- Trips are **discovered**, not hardcoded: the script walks every zone and only
  touches trips bound to a cooling device whose `type` is `pwm-fan`. It adapts
  if Lineage renumbers zones.
- **Invariants** enforced in `plan_for_mode()` and unit-tested: never raise a
  CPU/GPU fan trip, never move `usb-therm` outside `[35000, 70000]`, never
  switch a zone to `user_space`, never write `pwm1`/`cur_state`.
- Plans are computed from **recorded originals**, never from current values, so
  repeated applies cannot drift.
- Every write is **verified by read-back**, not by exit code.
- `customize.sh` aborts installation on non-Thor hardware or if no pwm-fan
  cooling device / writable fan trip exists.
- `service.sh` runs `capture --force` at boot *before* applying. At boot the
  kernel has just parsed the device tree, so trips are guaranteed stock — the
  only moment originals can be recorded with certainty. This makes the stored
  originals self-healing.

## Two bugs found during bring-up

Both were caught by verification rather than assumption, and both now have
regression guards in `tests/test_module.sh`.

**1. `selftest` took over 14 minutes.** It called `discover()` twice per trip
per mode — roughly 192 full scans of every thermal zone, each spawning a process
per read. The churn heated the SoC enough to spin the fan up by itself. Fixed by
snapshotting discovery once and doing each check as a single `awk` pass:
**14 minutes -> 5 seconds**.

**2. The fan latched at state 6 after applying.** These zones have
`polling-delay = <0>` in the device tree — there is no `polling_delay` sysfs
attribute, and they only re-evaluate on a sensor threshold event. A fan state
latched *before* a trip change therefore persisted indefinitely: observed sitting
at state 6 / pwm 120 for minutes with every zone at ~40 °C. Fixed with
`settle()`, which re-writes one trip per affected zone after applying to force
re-evaluation. A single nudge took the fan 6 -> 0.

## Testing

```
./build.sh          # runs both suites, refuses to package on failure
./tests/test_plan.sh    # 42 tests, pure logic, no device
./tests/test_module.sh  # 37 tests, module structure + safety guards
adb shell su -c 'fanctl selftest'   # 11 checks, on-device, read-only
```

Verified on device (LineageOS `24.0-20261019`, kernel 5.15.220):

- apply `quiet`: 2 trips changed, 30 untouched, all read back correct
- revert `default`: 32 trips checked, 0 mismatches
- survives reboot: `service.sh` re-captures originals and re-applies the mode
- **kill switch**: `touch /data/adb/modules/thor-fanctl/disable` + reboot ->
  `fanctl` gone from PATH, every trip back to stock (43000/45000, 55000 on that
  build)
- idle after fix: state 0 / pwm 0 at ~42 °C, where it previously latched at 6

**That build predates the upstream fix**, so every measurement below describes
the 43 °C baseline — the one where `usb-therm` is managed.

### v0.6.0 on device (LineageOS `24.0-20261130-NIGHTLY`, 2026-12-10)

The relaxed path cannot occur naturally on any released build yet — 20261214 is
the first — so it was exercised by lowering `USB_RELAXED_AT` to 40000, which
makes this build's stock 43000 read as relaxed. That is a real write through
the real code path, not a simulation of the planner.

- `status` reports the verdict both ways: `stock 43000 < 47000 -- managed by
  fanctl`, and with the threshold lowered, `stock 43000 >= 40000 -- relaxed
  upstream, left untouched`.
- **managed path unchanged from v0.5.1**: all three tiers plan
  `usb-therm` 60000/62000, `default` restores 43000/45000 — matching the host
  tests against the device's own recorded originals.
- **relaxed path leaves the zone alone**: `quiet` wrote `usb-therm` back to the
  recorded stock 43000/45000, verified by read-back, while the ladder still
  moved (`gpuss-0` 50000/55000 for quiet, 45000/50000 balanced, 40000/45000
  performance).
- **the downstream effect is real.** On that relaxed run the connector was at
  46.4 °C, past the stock 45 °C trip, and the fan went to **state 8 / pwm 175**
  within the same command. That is the original defect, reproduced on demand —
  and the clearest demonstration of what the gate is protecting: on a build
  where stock is 47 °C → state 1-2, the same code leaves a *mild* assist in
  place instead of this.
- survives reboot: `service.sh` re-captured 43000/45000 (32 trips) and
  re-applied `performance`.
- `fanctl selftest` — 11/11.
- **kill switch**: `disable` + reboot → `fanctl` gone from PATH, `usb-therm`
  43000/45000, `cpu-1-9`/`cpu-1-10` trip 5 at 55000, `gpuss-0`/`gpuss-1`
  trip 4 at 50000. Re-enabled and rebooted back to `performance`.

Not exercised: the genuine 47000/52000 baseline, which needs nightly 20261214.
Everything above says the code takes the right branch and writes the right
values; it does not say how upstream's state 1-2 assist feels in use.

**The premise is confirmed by measurement.** An earlier version of this section
said `usb-therm` "stayed around 40-42 °C and never crossed the stock 43 °C
threshold on its own", so the day-to-day benefit was unproven. That was already
out of date when written:

- **51.7 -> 55.7 °C** over 8.9 min (53 samples, 10 s interval) under charge plus
  game load — 12.7 °C past the stock 43 °C trip, with the fan pinned at state
  6-8 the whole time.
- **47.5 °C at idle**, plugged in with nothing running, held across ~30 s of
  sampling. The 43 °C trip is exceeded with no load at all, which is why this
  module was built — and is the behaviour upstream's change responds to. Note
  that it also sits above upstream's new 47 °C trip, which asks for state 1-2.

`performance` has also been applied on hardware, by the device's owner.

**Still genuinely open:** the **60 °C `quiet` trip has never been validated**
on either baseline (60/62 before 20261214, 60/65 after).
`usb-therm` has not been observed reaching 60 °C, so whether that trip ever
fires in practice is unproven — and the 55.7 °C session charged at only ~4.5 W,
because the battery was in constant-voltage taper and PD cannot negotiate while
adb occupies the USB-C port. That figure is near a *best* case for this sensor,
so the apparent margin says nothing about margin at 27 W. A real worst-case test
needs `adb tcpip` over WiFi, a charger that negotiates full PD, and the battery
at 30-50 %.

## Contract for the app layer

The QS tile should shell out through root rather than touching sysfs:

| Call | Purpose |
|---|---|
| `fanctl get` | current mode, one word — cheap enough for a tile refresh |
| `fanctl json` | machine-readable status: mode, fan state, pwm, every trip |
| `fanctl quiet\|balanced\|performance` | apply a tier; exit status is meaningful |
| `fanctl default` | CLI-only restore; an app layer should not offer it |
| `fanctl selftest` | read-only health check |

`fanctl` installs to `/system/bin`, so `su -c 'fanctl quiet'` works from any
app with root. Mode persists in `/data/adb/thor-fanctl/mode` and is re-applied
at boot, so the tile only needs to reflect state, not maintain it.
