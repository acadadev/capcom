# capcom: map for Claude

capcom is the user's mission-control console for ROSRider robots: one Python
file (`capcom`, curses) that watches one robot per run. It polls the robot's
`*_upstart` services and gauges over ssh, and listens to its diagnostics
on the robot's ROS domain. Use it, and what it has recorded, to monitor
the robots and debug them. The module docstring and `docs/` are the
documentation; this file is the map.

| Robot | ssh host | `ROS_DOMAIN_ID` | Does |
|---|---|---|---|
| duckiebot | `duckiebot` | 1 | camera, AprilTag floor localization, programs (`/program/state`) |
| caretta | `next` | 2 | lidar, SLAM, nav2 |

Both are in `capcom.yaml` (in this repo; `~/.config/capcom.yaml` or `-c`
overrides it). The robot code is in `~/workspaces/rosrider_ws/src/rosrider`
(its own CLAUDE.md); the robots' systemd units are in `rosrider_sysinit`.

## Debugging a robot problem: where to look

### 1. The recordings, first

The user's capcom records every run it makes (`docs/recording.md` is the
format reference). Read these before touching the robot:

```
~/.local/state/capcom/<robot>/
  latest -> sessions/<YYYY-MM-DD_HHMMSS>   newest run
  sessions/<stamp>/session.txt             start time, capcom version, command, journal level
  sessions/<stamp>/events.log              the timeline: read this first
  sessions/<stamp>/telemetry.csv           1 Hz: time,msgs,volts,amps,link_hz,phase,pwr,mot,sys,ping_ms
  sessions/<stamp>/polls.jsonl             each 5 s ssh poll: load, temp, throttled, wifi,
                                           clock_offset_s, services (state, pid, procs,
                                           cpu_pct, mem_mb, health, reason), rates_hz
  sessions/<stamp>/journal.log             only when run with --journal
  transactions.log                         every command capcom sent, all runs
  marks/<stamp>_m<n>/                      one per M press: state.txt, robot.txt (read
                                           over ssh at the mark), tails of the session files
```

`events.log` has one line per change: `<date> <time.ms> <KIND> <text>`,
`old -> new` after the first value. Kinds: `STATE` (ACQ / GO / CAUTION /
NO GO), `SERVICE`, `LAMP`, `PROGRAM`, `LINK` (OK / LOS), `SSH`, `PING`, `PI`
(throttle), `SEND` / `DONE` / `FAIL` (commands), `START` / `QUIT`, `MARK`,
`JOURNAL`. A value flipping fast is folded into one `FLAPPING` line plus a
`settled` line. Useful starts:

```bash
R=~/.local/state/capcom/duckiebot
grep -E ' (STATE|SERVICE|LINK|SSH|FAIL) ' $R/latest/events.log    # what went wrong, when
grep -v ' PROGRAM ' $R/latest/events.log | tail -50                 # without program noise
ls $R/sessions $R/marks; tail $R/transactions.log                   # older runs, marks, commands
```

Times are echo's local time; robot journal lines carry the robot's clock
(`clock_offset_s` in `polls.jsonl` gives the difference). When the user
pressed `M` at the moment of a problem, the newest folder in `marks/` has
the state then and what the robot said over ssh.

### 2. A live report: `--once`

```bash
~/Documents/REPOS/capcom/capcom duckiebot --once                       # about 5 s
~/Documents/REPOS/capcom/capcom duckiebot --once --log carpet_driver -n 40
```

Read-only: one ssh poll, and 3 s listening on the robot's domain
(subscribe only). It takes no lock, so it runs next to the user's capcom,
and records nothing. It prints host, load, temp, Wi‑Fi, ping, volts / amps,
the PWR / MTR / SYS status bytes decoded, every service (state, pid, CPU* average
since start, memory, since) and, with `--log`, that service's journal tail.
capcom sources the ROS setup files itself when `rclpy` is missing.

### 3. The live screen, in tmux

When the full screen is needed (watching over time, page 3 EVENTS, a
screenshot), run a copy of your own in a private tmux server:

```bash
S=<scratchpad>; mkdir -p $S/run
tmux -L cap new-session -d -s c -x 100 -y 46 \
  "env XDG_RUNTIME_DIR=$S/run ~/Documents/REPOS/capcom/capcom duckiebot --no-record --no-beep"
tmux -L cap send-keys -t c 2            # pages: 1 SERVICES, 2 GRAPHS, 3 EVENTS
tmux -L cap capture-pane -p -t c        # text; -e keeps the colours
tmux -L cap send-keys -t c q            # quit (only Q quits)
```

- `XDG_RUNTIME_DIR` gives your copy its own lock, so it runs beside the
  user's capcom. The user doesn't need to quit theirs.
- `--no-record` keeps your run out of the user's recordings. Each recorded
  run adds a session, and old ones are pruned (`keep_sessions`).
- The charts fill from the moment your copy starts. They show the board's
  motor bus, so they're flat on the charger unless the wheels turn.

## What acts on the robot

Reading is safe: recordings, `--once`, a live copy you only watch. These act
on the robot, so use them only when the user asks for it in that turn:

| In capcom | Does |
|---|---|
| `R` `S` `T` `E` `D` in the log view | `systemctl restart/stop/start/enable/disable` at once, no confirmation |
| `A` then `R` / `S` | restart / stop every running service |
| `P` then `R` / `P` | reboot / power off the robot (stops the services first) |
| `diag_inject` | **publishes** fake fault bits on the diagnostics topic |

Never publish on domains 1 or 2 unless the user asks. For tests, use
`diag_inject -d <spare domain>` with `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`
and a config whose robot has that `domain_id` (other sessions use 77; pick an
empty one). With no real robot on that domain it publishes zeros.

## Code map (`capcom`, by name)

| Part | Names |
|---|---|
| Config | `DEFAULTS`, `CONFIGS`, `load_config`, `default_robot` (`$ROBOT_MODEL`) |
| ssh poll | `REMOTE_SCRIPT` (one bash script per poll: systemctl show, cgroup cpu / memory, gauges), `fetch_services`, `ServicePoller`, `add_cpu` |
| Robot commands | `service_action`, `SERVICE_ACTIONS`, `ALL_ACTIONS`, `POWER_SCRIPT`, `robot_power` |
| Ping, logs | `PingMonitor`, `LogStream`, `parse_journal`, `journal_cmd` |
| ROS | `ensure_ros`, `Listener` (diagnostics, topic rates, node replies, program topic), `RosBus` |
| Health and alarms | `status_rows` (PWR / MTR / SYS bits), `service_health`, `assess` (GO / CAUTION / NO GO and its causes), `throttle_text` |
| Charts | `build_chart`, `ChartScale` (axis that doesn't hop), `line_chart`, `plot_rows` |
| `--once` | `run_once` |
| Events and recording | `robot_facts`, `EventLog` (in memory, page 3), `Recorder` (files), `RecordLoop`, `JournalCapture`, `MARK_SCRIPT`, `JOURNAL_SCRIPT` |
| Screen | `MissionControl`: `run` (keys), `draw` (layout per page), `draw_panel`, `draw_services`, `draw_logview`, `draw_events`, `draw_charts`, `draw_status`, `follow_warnings`, `check_escalation` (beep) |
| Start | `main`, `run_live`, `single_instance` (lock `$XDG_RUNTIME_DIR/capcom.<robot>.lock`) |

`diag_inject` is the fault-injection tool (`docs/testing.md`).

## Docs

| File | What |
|---|---|
| `README.md` | overview and screenshots |
| `docs/screen.md` | every row, page, colour and alarm rule |
| `docs/operating.md` | options and keys |
| `docs/configuration.md` | config keys, service health checks |
| `docs/recording.md` | recording file formats, marks, `--journal` |
| `docs/robot-setup.md` | what a robot needs (ssh, linger, sudoers, services) |
| `docs/testing.md` | `diag_inject`, running without a robot |

## Changing capcom

- Edit here, on echo. `~/bin/capcom` and `~/bin/robots` are symlinks to
  this repo; nothing is installed on the robots.
- Commit and push only when the user asks; stage by path.
- Keep the module docstring and `docs/` true when behaviour changes.
- `REMOTE_SCRIPT`, `POWER_SCRIPT`, `JOURNAL_SCRIPT` and `MARK_SCRIPT` are
  filled with Python `%`, so a literal `%` in them must be `%%`.
- Only characters every monospace font has (box drawing, `♥`, braille): no
  emoji. The console must work over ssh in any terminal.
- Don't change how capcom uses ssh (no ControlMaster or the like): the user
  decided against it.
- `python3 -m pyflakes capcom` has three known warnings (unused `rclpy`, `Diagnostics`,
  `lock`); there should be no others.
- Test without the robots: a fake ssh on `PATH` that runs the command locally
  (and refuses `sudo`, `reboot`, `poweroff`), a fake `systemctl` that maps
  the units to harmless ones, and a config whose `ros_dir` points at a folder
  of `*_upstart.d` directories, with a spare `domain_id`. Run it in tmux as
  above.
- Screenshots in `docs/img`: ask the user before re-rendering them. They are
  made from a live copy at 100×46 (`capture-pane -e`, then ANSI to PNG with
  rich and PIL, DejaVu Sans Mono 16).

## Decisions the user made (keep them)

- One robot per run; one terminal per robot.
- The board firmware latches faults; capcom doesn't. No voltage thresholds
  of capcom's own: only the board's `V_LOW` / `V_HIGH` bits alarm.
- `FLT_R` / `FLT_L` / `LASTCUT` are orange lamps without CAUTION or beep. `CMD_TIMEOUT`
  is a notice (yellow text), not an alarm.
- A service's health is its processes in the unit's cgroup plus one light
  heartbeat (a topic rate, or a node answering `list_parameters`).
- Services CPU: 100% = one core. CPU and MEM have no alarms.
- Charts: one dot per column by default (`chart: dots`), no time-axis row,
  volts and amps the same height. The scale is filtered, the data isn't.
- Page 3 EVENTS shows `events.log` as written: no filter, no counts, no
  shortening, this run only.
- A new WARNING turns to the page that shows its cause (not from page 3).
- Service commands in the log view run without confirmation (the user
  found confirming too slow).
