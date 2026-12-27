# openpilot for the Škoda Superb Mk4 (2024+, MQB Evo)

This `master` branch is built on **[comma.ai openpilot](https://github.com/commaai/openpilot)** (1.0, released
15 December 2026) and adds
steering support for the **Škoda Superb Mk4** (4th generation, 2024+, MQB Evo GEN2, chassis code `NZ`).
openpilot steers; the car's own ACC keeps gas, brake and emergency braking.

> **Experimental, not supported or reviewed by comma.ai.** Keep your hands on the wheel and be ready to
> take over at any time. You use this software at your own risk.

## Where the code comes from

- **openpilot:** comma.ai openpilot, with small Volkswagen changes to the curvature controller
  (`openpilot/selfdrive/controls`, see [`SUPERB_MK4.md`](SUPERB_MK4.md)).
- **opendbc (car code):** the `opendbc_repo` submodule points at
  [empatidf/opendbc](https://github.com/empatidf/opendbc) branch `master`. That is comma.ai opendbc plus the
  Superb Mk4 port. **The MQB Evo message definitions (`_vw_mqbevo_common.dbc`, `vw_mqbevo_2024.dbc`, unchanged)
  and the MQB Evo platform approach are taken from
  [infiniteCable2/opendbc](https://github.com/infiniteCable2/opendbc)**; the Superb Mk4 platform, its tuning and
  the fixes listed below were added on top.

## What you need

| Item | Notes |
|---|---|
| Car | Škoda Superb Mk4 (2024+) with **ACC** and **Travel Assist**. Other MQB Evo cars are not supported by this port. |
| comma device | **comma four** or **comma 3X**. The car uses CAN FD; older devices do not work. |
| Harness | **VW C harness**: [xnor.shop/products/vw-c-harness](https://xnor.shop/products/vw-c-harness). It goes between the windscreen camera and its connector. |

The comma device and harness are not sold for this car by comma.ai; check fit and plugs before you install.

## Installation from scratch

1. **Harness:** with the car off, open the cover around the windscreen camera (behind the rear-view mirror),
   unplug the camera connector, and plug the VW C harness in between camera and car, following the harness
   instructions. Connect the harness to the comma device and mount the device on the windscreen.
2. **Software:** start the comma device. During setup choose **Custom Software** and enter:

   `installer.comma.ai/empatidf/master`

3. **First start:** switch the car on. openpilot reads the radar firmware to recognise the car (the VIN
   cannot be read from the camera connector). The supported radar firmware is `1N3907567B` (ECU `0x757`).
   If the device shows **"Car Unrecognized"** or dashcam mode, your car has different firmware: open an issue
   with your route, the firmware can then be added.
4. **Calibration:** drive above 24 km/h on straight roads until calibration reaches 100 % (a few minutes).
   openpilot cannot engage before that.
5. **Settings on the device:** make sure openpilot is enabled (Settings → Toggles). Uploading drives to
   comma connect is recommended; logs are the only way to find problems.

### Driving

1. Turn on the car's **ACC** and engage the car's own **Travel Assist** (steering-wheel button, green
   steering-wheel icon in the cluster). openpilot engages together with ACC and disengages when ACC
   switches off; there is no steering without ACC.
2. Keep Travel Assist engaged: without it the steering rack releases openpilot's request for a moment once
   per second, and under load this can end in "LKAS Fault". The rack keeps that fault, and the car's own ACC
   and lane assist stay off with it, until the rack has powered down: turn the ignition off for a minute
   (a 14 s ignition cycle did not clear it, 33 s did; restarting the comma device is not needed).
3. Lane changes: signal and nudge the wheel; openpilot changes lane.
4. Keep your hands on the wheel. Braking, gas or a firm steering input overrides openpilot.

### Updating and removing

- The device updates by itself when the car is off and it has internet; Settings → Software checks by hand.
  A device installed from the old `op` branch: Settings → Software → target branch → `master`.
- Until 27 December 2026 `master` was built on openpilot 0.11.3. A device on that version updates to the 1.0 base
  by itself: it downloads openpilot and AGNOS 20.8 (the device's operating system), restarts, and builds on the
  first start. Leave it on Wi-Fi and allow 15-20 minutes.
- To return the car to stock, unplug the harness and plug the camera connector back in.

## Branches

| Branch | What it is |
|---|---|
| **`master`** (use this) | comma.ai **openpilot 1.0** (15 Dec 2026) with the Superb Mk4 port. It steers with the driving model of the previous `master` (comma's model until 17 Nov 2026). See below |
| `v1` (test) | `master` with the driving model of the 1.0 release instead of the previous one. See "Test branch `v1`" below |
| `sunnypilot` | Earlier port on a sunnypilot base; kept for reference, not developed further |

The current code is the build confirmed on the car as the best working steering so far. Its parameters and
the reasons behind them are in [`SUPERB_MK4_BEST_LATERAL.md`](SUPERB_MK4_BEST_LATERAL.md) (search for
`BEST WORKING LATERAL MODEL`); [`SUPERB_MK4.md`](SUPERB_MK4.md) lists every change and how to update to newer
comma.ai openpilot.

### The openpilot 1.0 base

comma.ai released openpilot 1.0 on 15 December 2026. Since 27 December 2026 `master` is that release's source with
everything this port needs; it was developed on the test branch `v1` (called "this branch" below). The previous
`master` (openpilot 0.11.3) is commit `7d58f81` in the history.

- the opendbc fork (branch `master` of [empatidf/opendbc](https://github.com/empatidf/opendbc)):
  the Superb Mk4 car code of `town-test`, merged with the opendbc version openpilot 1.0 uses, and the
  stock-ACC safety mode ported to comma's rewritten panda safety code;
- the curvature controller changes (integrator kept through overrides, held during lane changes, bled off
  while the car's Travel Assist is active);
- the three `town-test` changes: openpilot yields while you steer against it, the model is told the measured
  steering delay (0.30 s alone, 0.44-0.50 s with Travel Assist), and the hands-on frame `KLR_01` is sent once;
- the driving model of the previous `master` instead of the 1.0 model (next section);
- a rack effort limit while Travel Assist is not active (27 December, from 45 drives / 14.5 h on this branch):
  both "LKAS Fault"s in those drives started at one of the rack's once-per-second releases while the rack was
  working hardest (top 3 % of 2981 releases, a turn at 8 and at 45 km/h). openpilot now lowers the steering
  power while the rack reports an effort above that range, so in a tight turn without Travel Assist the wheel
  gives way and you steer along (about 0.75-1.0 m/s² hands-off at 20-50 km/h). Two faults are a small sample:
  the limit keeps the rack out of the range both happened in, it is not proof that none can happen;
- `KLR_01` only towards the camera: the first `v1` versions also sent a copy on the car bus next to the steering
  wheel's own frame. The two collided, and three times in those drives the car bus went silent for 3.6 s
  ("CAN Bus Disconnected"). With one copy the bus error counter stays at 0.

#### Driving model: the one from the previous `master`

The first version of this branch steered with the model that comes with 1.0 and was driven on 19 December
(8 drives, 50 minutes engaged, 19 of them below 50 km/h). The driver's report: in town it weaves left and right
with small hesitant steering movements, which `master` and `town-test` do not. Everything behind the model was
the same on the three branches (controller, car code; the car carried out the request as before), so the
difference is the model's steering request:

- The `master` model gives a planned path, and the steering request is computed from that path. The 1.0 model
  has a separate output that gives the request directly (`action`), and openpilot uses that.
- In the 1.0 drives the `action` request swung further to both sides than the request computed from the same
  model's planned path: 20% more at 30-50 km/h and 50% more at 20-30 km/h for swings lasting 2.5-7 seconds
  (1.16 against 0.97 and 3.4 against 2.2 degrees of steering wheel; 118 and 18 seconds of data).
- Below 30 km/h the wheel made 20 runs of left-right swings per 10 minutes with a typical swing of 4.1 degrees,
  against 13.5 runs of 2.7 degrees on `master`. From 30 to 50 km/h the counts were equal (8 to 9 per 10 minutes),
  and above 72 km/h the 1.0 model was the calmer one.

The branch therefore builds the previous `master` model (`driving_supercombo_prev.onnx`). openpilot 1.0's model code runs
either model unchanged; checked here by running it with both. What could not be checked without the device is
the compile of the `master` model for the device's GPU with the newer compiler of 1.0. If that compile fails, the
build takes the 1.0 model instead, so the device always starts; a drive log shows which model drove.

The measured part of this is small (19 minutes of town driving on other roads than the `master` drives). The
reason to switch is that the model is the only steering difference between a branch that weaved and two that did
not.

One submodule differs from comma's 1.0: `rednose_repo` is one commit older (`e60428b`, the one `chestnut` uses).
The next rednose commit only adds a generated type stub (`ekf_sym_pyx.pyi`) to the repository. A device that
once built `chestnut` still has that generated file in its checkout, and the updater cannot check out a commit
that tracks a file already lying there: the switch to `v1` ended in "failed to update". The build generates
the stub either way, so nothing changes in how openpilot runs.

A device on any branch of this fork (`town-test`, `chestnut`, `v1`) can switch to `master` from Settings.

What 1.0 itself changes for this car, compared with `master`:

- a newer driving model (four model updates since the `master` base; in 1.0 it is called Scarab). It is not
  used on this branch, see above;
- lane change: the wheel nudge that confirms it must begin after openpilot is engaged;
- camera calibration: the first estimate after a reset is no longer saved, fewer recalibrations;
- always-on sleep detection, a "Cruise Canceled" note when ACC was already on at start-up, comma four UI changes,
  AGNOS 20.8.

The headline feature, Autospeed, needs openpilot longitudinal control and does not apply here; speed stays with
the car's ACC. The big Chestnut model is switched off in the 1.0 release (comma turned it back on in its
development branch the day after), so here the normal model drives whether a Chestnut is connected or not.

Checked against `master` with the recorded drives (13 routes, 78 minutes, 48 of them engaged), before the
`town-test` changes were added: the 1.0 car code read the car's CAN into the same carState, sample for sample,
and sent the same 436,813 frames byte for byte; the 1.0 panda safety allowed every steering frame sent while
engaged; the panda firmware builds with this fork's safety code. The `town-test` changes are the same lines as
on `town-test`, where they have been driven. All parameters in [`SUPERB_MK4_BEST_LATERAL.md`](SUPERB_MK4_BEST_LATERAL.md) are unchanged.

**How to install**

1. Settings > Software > switch branch to `master`, or Uninstall and enter
   `installer.comma.ai/empatidf/master` as Custom Software.
2. Leave the device on Wi-Fi: it downloads openpilot and AGNOS 20.8 (the device's operating system), restarts,
   and builds on the first start. Allow 15-20 minutes in total.

Driven so far: one drive on 27 December (13.6 minutes, 7.9 km, up to 89 km/h, 10 minutes of openpilot steering).
The log confirms the device built the previous `master` model. No fault, no "CAN Bus Disconnected", the car bus
error counter did not move, and the driver reported the steering as good. That is one short drive.

### Test branch `v1`: the 1.0 driving model

`v1` is `master` with one difference: it builds the driving model that comes with openpilot 1.0
(`driving_supercombo.onnx`) instead of the previous one.

Why test it again, after it weaved in town (section "Driving model" above): the 1.0 model gives the steering
request directly, for the steering delay openpilot tells it. In all drives with that model (19-27 December,
14.5 hours) it was told 0.50 s at every speed, while this car answers in 0.30 s when openpilot steers alone. A
request made for a delay two thirds longer than the real one may explain the swings; that is a hypothesis, not a
measurement. The measured delay (0.30 s alone, 0.44-0.50 s with Travel Assist) was added in the same commit
that went back to the previous model, so the 1.0 model has never been driven with it. This branch does that.

What it cannot change: with Travel Assist active the car's own lane centering does most of the steering (see
Limitations), so the model shows mainly where openpilot steers alone: unmarked town roads, turns, lane changes.

Not driven yet. Install with Settings > Software > switch branch to `v1`; go back with the branch switch to
`master`. The first start after either switch compiles the model and takes a few minutes longer.

## What the port does

- Steering by curvature (`HCA_03`), tuned on this car over ~20 logged drives:
  - speed-dependent gain on the command (the rack carries out less of the command above ~100 km/h),
  - a smoothed command at speed, filtered before the legal acceleration/jerk limits,
  - a gentle feedback controller (low proportional gain against highway weave; an integrator that is kept
    through wheel nudges, frozen during lane changes and bled off while Travel Assist steers).
- Stock ACC stays in charge of speed. Short Front Assist warning phases in dense traffic no longer count as a
  cruise fault.

## Open issues

- **Keeps too close to the right lane line in town.** Cause not found yet.
- **Short opposite-direction steering pulses in turns, at a regular rhythm.** Source not found yet; it is
  most likely the car itself (the rack's once-per-second release), but the logs have not confirmed it.
- **Sensors drop out briefly and openpilot disengages ("CAN Bus Disconnected").** Cause found on 27 December:
  openpilot's copy of the steering wheel's hands-on message `KLR_01` on the car bus collided with the wheel's own
  frame until the car bus went silent for 3.6 s. The copy is now sent towards the camera only; in the first drive
  with that change the bus error counter stayed where it was. More drives are needed to call it closed.
- **Sensors missing after a short stop.** When the car is switched off for a short break and started again,
  the assistance sensors sometimes do not come up, and the car has to be switched off and on once more. Not
  fixed.
- **Small left-right steering oscillation at low speed.** Will be addressed in coming versions.

### Limitations

- With Travel Assist engaged, the car's own lane centering does most of the steering; openpilot steers alone
  when Travel Assist pauses, e.g. during lane changes (Travel Assist pauses for about 3–8 s when you signal).
- No openpilot longitudinal control: the radar sits on the car-side bus, outside the camera harness, so its
  acceleration requests cannot be replaced without silencing the whole ADAS unit (which also removes
  emergency braking and Travel Assist).

## License

openpilot is released under the MIT license; see [`LICENSE`](LICENSE). Any user of this software shall
indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders,
affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands,
damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without
limitation attorneys' fees and costs) which arise out of, relate to or result from any use of this software
by user.

**THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT. YOU ARE RESPONSIBLE FOR
COMPLYING WITH LOCAL LAWS AND REGULATIONS. NO WARRANTY EXPRESSED OR IMPLIED.**
