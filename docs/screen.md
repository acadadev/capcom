# The screen

![capcom, page 1 SERVICES](img/capcom.png)

![capcom, page 2 GRAPHS](img/graphs.png)

![capcom, page 3 EVENTS](img/events.png)

The screen has a header bar, one panel for the robot, and a footer. The
footer is always the bottom row, however small the terminal; see
[Short screens](#short-screens).

## Header bar

| | |
|---|---|
| `MET 000:12:34` | Mission elapsed time: how long this `capcom` has been running |
| `GMT 342:12:45:49` | UTC as day of year : hours : minutes : seconds |
| `REC` | On the left: this run is being recorded; `REC JOURNAL WARN` / `ALL` while the robot's journal is captured too (see [recording.md](recording.md)) |

## Pages

The panel has three pages; `TAB` goes to the next, `Shift-TAB` to the one
before, `1` `2` `3` pick one. The page names in the top border show which
is on (white) and which are not (dim).

| Page 1 SERVICES | Page 2 GRAPHS | Page 3 EVENTS |
|---|---|---|
| HOST | HOST | HOST |
| PING, PROGRAM | WIFI, LOAD, TEMP | the event log |
| services, then the log | volts chart, amps chart | |
| STATUS | PWR / MTR / SYS lamps | |

The log (page 1), the charts (page 2) and the events (page 3) take the
rows the others leave.

A new WARNING turns to the page that shows its cause, with
`WARNING <cause>: PAGE n` in the footer for a few seconds: a red lamp
(`M_AMP`, `V_LOW`, ...) to page 2; a service in red (failed, `DEAD`, or a
health check at WARNING), `NO LINK` (ssh) or `LOS` to page 1. If the page shown has a new
WARNING too, it stays. Page 3 always stays: the WARNING is in its list. A WARNING that is still on (or went off for less
than 10 s) doesn't turn the page again, so you can `TAB` away from it.
CAUTIONs don't turn the page. The footer lists only the keys of the page shown. The
state lamp, CAUTION / WARNING, beeps and recording work the same on all
pages.

## Panel title

`┤ CARETTA ├` and the page names on the left, and the robot's state lamp on
the right:

| Lamp | Meaning |
|---|---|
| `GO` (green) | Nothing wrong |
| `CAUTION` (orange) | Something needs attention, the robot still works |
| `NO GO` (red, blinking) | Something is broken or the robot can't be reached |
| `ACQ` (orange) | Starting up: no service poll or telemetry yet |

See [What sets CAUTION and NO GO](#what-sets-caution-and-no-go).

## Rows

**HOST / DOMAIN / UP / MODEL:** the ssh host, `ROS_DOMAIN_ID`, robot uptime
(from `/proc/uptime`) and `model` from the config.

**PING** (page 1): latest round trip, average and maximum of the last 30 pings, and
loss over the last 30. The value turns orange above `ping_warn` and red above
`ping_bad`; `NO REPLY` blinks red when the last ping got no answer. LOSS is
orange above 0 % and red from 20 %.

**WIFI** (page 2): signal in dBm, transmit bitrate in Mbit/s, and the weakest signal
seen this run (`MIN`). Read with `iw dev <if> link` on the robot.

**LOAD** (page 2): 1, 5 and 15 minute load average and the number of CPUs.

**TEMP** (page 2): CPU temperature, Raspberry Pi throttle state (`THR`) and the
hottest temperature seen this run (`MAX`). `THR` shows the first flag that is
active now in orange (`UV` under-voltage, `THROT` throttled, `CAP` frequency
capped, `HOT` soft temperature limit), or the first one that happened since
boot in brackets, dim (`(UV)`, `(TH)`, `(CP)`, `(HT)`), or `OK`.

**STATUS** (page 1): from `rosrider_interfaces/Diagnostics`: bus voltage, bus current,
the message rate (`LINK`), and the board's phase error (`PHASE`). `LINK`
shows `LOS` (loss of signal, blinking red) when no message came for `los`
seconds, and `ACQ` before the first one. `CMD_TIMEOUT` on the right turns
yellow (yellow text, no lamp box) when the board's command watchdog has
fired, meaning no `cmd_vel` lately. That is normal for a robot standing
still, so it is a notice, not an alarm: no CAUTION, no beep.

**PROGRAM** (page 1, only with `program_topic`): the state string the robot's
current program latches, for example `FOLLOW FOLLOW SPEED=NORMAL TARGET=0
SEEN`. The first word is the program, the second its mode; `IDLE` is dim,
`STOPPING` / `ESTOP` and `LOST` are orange. It shows `-` when
nothing is publishing the topic: no program is running.

### Sparklines

PING (page 1), WIFI, LOAD and TEMP (page 2) each have a bar graph to the
right. All four are the same length and share one time base: one bar per service poll (`poll`,
5 s by default), the newest on the right, so bars in the same column are the
same moment.

| Graph | Bar height |
|---|---|
| PING | The slowest reply in that 5 s; orange if some pings in it were lost, `×` if all were |
| WIFI | −90 dBm empty to −30 dBm full |
| LOAD | 1 minute load; full is all cores busy (or the highest load shown) |
| TEMP | 20 °C empty to 85 °C full (the Pi's limit) |

A poll that took too long leaves a gap; a gap of one or two bars is filled
with the previous value.

## Charts

On page 2, below TEMP. **Volts:** a strip chart of the bus voltage, scaled to the range on screen,
drawn with small dots (`˙` `·` `.`: one point per column, three heights per
row), or braille with `chart: braille`. Newest on the right; the chart
spans the time base shown in the footer: 1, 5, 10, 30 or 60 minutes
(`+` / `-`).

**Amps:** the bus current below it, over the same time and the same height:
the two charts share their rows equally.

**Scale.** Each chart's scale fits what is on screen, but calmly, so the
trace doesn't hop: the limits are round numbers (steps of 0.05 V and
0.01 A), widen at once when a point falls outside (nothing is cut off), and
narrow only when the data would fit in a range more than one step tighter,
gliding there over about 30 s. A sag widens the volts scale once; after it
scrolls off the left edge, the scale slowly comes back. Each column covers
fixed seconds of the clock, so the trace moves left a column at a time and
a column changes only when its data does. A new time base starts the scale
over.

`AWAITING DATA` shows until the first telemetry arrives.

## Services

On page 1. Every `*_upstart` systemd service on the robot (found under `ros_dir`),
sorted by name:

| Column | |
|---|---|
| `●` / `○` | Running / not running. Colour follows the health |
| SERVICE | Name without `_upstart`. The selected one is highlighted |
| ENABLED | `ENABLED`, `DISABLED`, ... (`MISSING` in red) |
| STATUS | systemd state, or for checked services `RUNNING`, `DEGRADED`, `DEAD` |
| HEALTH | Measured rate (`10.0 HZ`; grey `0.0 HZ` on a topic with `alarm: false`), `READY` / `NO REPLY` for a node check, `...` while measuring, `-` with no check |
| CPU | CPU the whole service used since the last poll (5 s): every process and thread in its systemd unit. 100% is one full core, so a 4-core Pi can show up to 400%. `-` on the first poll, after the service restarted, and for services not running |
| MEM | Memory the service holds now (its cgroup's `memory.current`, the same number `systemctl status` shows; it includes file cache the service read) |
| SINCE | When the service started, or the reason it is DEGRADED / DEAD |

CPU and MEM come from the counters the kernel keeps for each systemd unit
(`/sys/fs/cgroup/.../cpu.stat` and `memory.current`), read in the same
poll with shell builtins only: about 3 ms of robot CPU per poll for 8
services, no extra ssh. The percent is worked out on this computer from
two polls and the robot's uptime, so a slow ssh doesn't skew it. They are
shown only, never an alarm.

The heart `♥` at the right of the header is the robot's heartbeat: red and
steady while idle, beating (blinking) while a service poll is on the air,
and dim grey, not beating, when the last poll got no answer. It is a plain
card-suit character, in every monospace font, so it works over ssh too.
`ESTABLISHING LINK...` shows before the first poll, `NO LINK: <ssh error>`
when ssh fails.

The health checks are set per service in the config: see
[configuration.md](configuration.md#service-health-checks).

## Log

On page 1, below the services, the last lines of the selected service's journal, live
(`journalctl -f` over ssh). Press `→` to show the log full height in place
of the service list: see [operating.md](operating.md#log-view).

## Events

Page 3. This run's event log, line for line as capcom writes it to
`events.log` ([recording.md](recording.md#eventslog)): every change it saw
on the robot (state, services, lamps, program, link, ssh, ping, Pi
throttle), every command it sent and its result, and marks. Nothing is
filtered, counted or shortened; a line wider than the panel wraps, the rest
indented under the text. Newest at the bottom.

The title line shows `FOLLOWING`, or `▲ n LINES UP` when scrolled back, and
where the file is (`NOT RECORDING: ON SCREEN ONLY` with `--no-record`: the
page still works, the lines are only not saved). It keeps the last 5000
lines of the run.

Colours: red for a fault (`NO GO`, a service `DEAD` or failed, a red lamp,
`LOS`, ssh errors, a command that failed), amber for a caution (`CAUTION`,
`DEGRADED`, an orange lamp, ping or throttle trouble, a flapping value),
yellow for `CMD_TIMEOUT ON`, green for good values and the program, white
for capcom's own lines (`START`, `SEND`, `DONE`, `MARK`, `QUIT`).

Keys: `↑` `↓` one line, `PgUp` `PgDn` one page, `Home` the oldest,
`End` back to the newest and follow.

## Annunciator lamps

On page 2, at the bottom. The ROSRider board's status bytes, as lamps:

| Row | Lamp | Colour when lit |
|---|---|---|
| `PWR_STATUS` | `POWER` | always lit: green = power good, red = POWER ALERT |
| | `R_AMP` `L_AMP` `M_AMP` | red: right / left / main over-current |
| | `V_HIGH` `V_LOW` | red: bus voltage too high / too low |
| | `AUX` | green: auxiliary power on |
| `MTR_STATUS` | `FLT_R` `FLT_L` | orange: right / left motor driver fault (shown only, no alarm) |
| | `MODE1` `MODE2` | green: driver mode bits |
| | `R_FWD`/`R_REV`, `L_FWD`/`L_REV` | always lit: wheel direction |
| | `DRIVE_n` | always lit: drive mode |
| `SYS_STATUS` | `EE_INIT` | red: EEPROM failed at boot, the board runs on defaults; motors off |
| | `RESTART` | orange: a changed parameter needs a board reset (the node sends it, so it is short); motors off |
| | `CUTOFF` | red: battery empty, the board powers off in 2 s; motors off |
| | `WDOG` | orange: the board's program had stopped and it reset itself; on until the next reset |
| | `LASTCUT` | orange: the last power-off was a battery cutoff; on until the next power-off (shown only, no alarm) |
| | `INA219` | red: no battery reading for 1 s; motors off until a board reset, also when the sensor comes back |
| | `PARAM` | orange: a stored parameter was refused at boot |
| | `EE_WR` | orange: the last EEPROM write failed |

The number after the row name is the byte as received, and the lamps show
the bits as sent. The board's firmware latches the over-current bits, so
those lamps stay lit until the board clears them. `V_LOW` comes after 1 s
below the limit, and `V_LOW` and `V_HIGH` clear by themselves once the
voltage is 0.3 V back inside it.

While `INA219` is lit, the volts and amps on STATUS and the charts are the
last good values, frozen (0 if there was none since boot): they look normal,
but they are not live.

The SYS bits are named in full in `rosrider_interfaces/README.md` (SYSTEM
STATUS) of the rosrider repo. Boards with older firmware (caretta's, as of
2026-12-24) don't have all of these bits: there, a dark SYS lamp doesn't
prove that all is well.

## Footer

Keys on the left, the master alarm on the right:

| Lamp | |
|---|---|
| `ALL SYSTEMS GO` | No caution or warning |
| `CAUTION` (orange) | At least one caution |
| `WARNING` (red, blinking) | At least one warning |
| `ACQUIRING` | Starting up |

CAUTION and WARNING can be lit together. Messages (`RESTART NAV2_UPSTART ON CARETTA: DONE`,
errors) show in place of the keys for a few seconds.

## What sets CAUTION and NO GO

**WARNING → NO GO:**

- ssh to the robot fails (`NO LINK`)
- a service is `failed`
- a checked service is `DEAD` (a required process is missing)
- no diagnostics for `los` seconds (`LOS`)
- a red PWR lamp: POWER ALERT, R_AMP, L_AMP, M_AMP, V_HIGH, V_LOW
- a red SYS lamp: EE_INIT, CUTOFF, INA219

**CAUTION:**

- an enabled service is not running
- a checked service is `DEGRADED` (topic too slow or silent, node not
  answering)
- the Pi is under-voltage, throttled, capped or hot right now
- an orange SYS lamp: RESTART, WDOG, PARAM, EE_WR

`FLT_R`, `FLT_L` and `LASTCUT` light orange but raise no alarm and no beep.

When the robot gets worse it beeps: once for CAUTION, three times for NO GO,
at most once every 10 s for the same state. Getting better is silent, and so
is the first state after start. `--no-beep` or `beep: false` turns it off.

## Short screens

When the terminal is too short, capcom shrinks the middle of the page:

- page 1: first the log section, then rows from the end of the service
  list;
- page 2: first the amps chart, then the volts chart, then rows from TEMP
  upwards;
- page 3: fewer event lines.

HOST, the panel border and the footer always stay, and also PING, PROGRAM
and STATUS on page 1 and the PWR, MTR and SYS lamp rows on page 2.
