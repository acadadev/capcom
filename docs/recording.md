# Recording

Every `capcom` run records what it saw and what it did, in plain files on
this computer. Afterwards you can see what happened and when, without having
watched: when the robot went NO GO, which service dropped first, what the
voltage was, who restarted what. The files are written so that people and
tools such as an LLM can read them directly.

Recording adds no load on the robot or the network: it writes down what
capcom already polls and listens to. The one exception is the robot's
journal, which is off unless you ask for it with `--journal`
([below](#the-robots-journal---journal)).

`--once` records nothing. `--no-record`, or `record: false` in the config,
turns recording off.

## Where

```
~/.local/state/capcom/duckiebot/
  transactions.log              every command capcom sent, all runs
  latest -> sessions/2026-12-14_163012
  sessions/2026-12-14_163012/   one folder per capcom run
    session.txt
    events.log
    telemetry.csv
    polls.jsonl
    journal.log                 only with --journal
  marks/2026-12-14_163348_m1/   one folder per M press
```

`record_dir` in the config moves the whole tree. There is one tree per
robot. `latest` always points at the newest session.

All times are this computer's local time. Robot journal lines carry the
robot's own clock; `clock_offset_s` in `polls.jsonl` says how far apart the
two clocks are.

## session.txt

What this run was: start time, the capcom version (`git describe`, `-dirty`
for uncommitted changes), the command line, the config file, the robot's
host, domain and model, and whether the journal is captured.

## events.log

One line per change, never a repeat. This is the timeline to read first.
Page 3 EVENTS shows the same lines live ([screen.md](screen.md#events)),
also with `--no-record`.

```
2026-12-14 16:33:01.050 STATE    ROBOT: CAUTION
2026-12-14 16:33:01.050 SERVICE  CARPET_DRIVER: ENABLED DEGRADED (/CARPET/FUSED_POSE < 15 HZ)
2026-12-14 16:33:04.882 MARK     1 -> marks/2026-12-14_163304_m1
2026-12-14 16:33:08.050 STATE    ROBOT: CAUTION -> NO GO
2026-12-14 16:33:08.050 LINK     LINK: OK -> LOS
2026-12-14 16:33:15.050 SSH      SSH: OK -> CONNECT TO HOST DUCKIEBOT PORT 22: NO ROUTE TO HOST
2026-12-14 16:33:17.052 LAMP     M_AMP: off -> ON
2026-12-14 16:35:10.201 SEND     restart carpet_driver_upstart
2026-12-14 16:35:12.611 DONE     restart carpet_driver_upstart: DONE (2.4 s)
```

The first line for each item gives its value when capcom first saw it, with
no arrow; lamps that are off at the start are left out. After that, a line
is written only when the value changes.

| Kind | What changed |
|---|---|
| `STATE` | The robot's lamp: `ACQ`, `GO`, `CAUTION`, `NO GO` |
| `SERVICE` | A service's enabled state and health: `RUNNING`, `DEGRADED (reason)`, `DEAD (reason)`, or its systemd state when it has no check. Rates are in `polls.jsonl`, not here |
| `LINK` | Diagnostics arriving (`OK`) or not (`LOS`) |
| `SSH` | The service poll's ssh: `OK`, or the error |
| `PING` | `NO REPLY` after two lost pings in a row, `OK` on the next reply |
| `LAMP` | `POWER` (`GOOD` / `ALERT`), each fault lamp `ON` / `off`, `CMD_TIMEOUT`, `DRIVE MODE`. Wheel direction is left out: it changes all the time while driving |
| `PI` | Raspberry Pi throttle flags, as in the TEMP row |
| `PROGRAM` | The program state text (robots with `program_topic`) |
| `SEND` `DONE` `FAIL` | A command capcom sent, and how it ended (also in `transactions.log`) |
| `MARK` | `M` was pressed; the folder it saved |
| `JOURNAL` | `--journal` capture lost the robot, reconnected, or stopped |
| `START` `QUIT` | capcom started or quit |

A value that changes more than 4 times in 10 s, a lamp flickering or a rate
hovering at its limit, is folded into one `FLAPPING` line. One more line
follows when it has been steady for 10 s: `settled after 23 changes in 40
s, now OK`.

## transactions.log

Every command capcom sent the robot, from every run, in one file per robot:
service restarts, stops, starts, enables and disables, the all-services menu,
and reboot / power off. Each command gets a `SEND` line and a `DONE` or
`FAIL` line, with the time it took. `START` and `QUIT` lines mark each run.

```
2026-12-14 16:30:12.040 duckiebot  START  capcom 47d04f6 pid 4123, session 2026-12-14_163012
2026-12-14 16:35:10.201 duckiebot  SEND   restart carpet_driver_upstart
2026-12-14 16:35:12.611 duckiebot  DONE   restart carpet_driver_upstart: DONE (2.4 s)
2026-12-14 17:02:44.310 duckiebot  SEND   poweroff, stopping first: cam_upstart rosrider_upstart
2026-12-14 17:02:51.902 duckiebot  DONE   poweroff: SERVICES STOPPED, SENT (7.6 s)
```

It answers "did someone restart that, or did it restart itself?". At 10 MB
it is renamed to `transactions.log.1` (replacing the old one) when capcom
starts.

## telemetry.csv

One row per second, what the charts and the STATUS row show:

| Column | |
|---|---|
| `time` | The second, local time |
| `msgs` | Diagnostics messages received in that second (0: none) |
| `volts`, `amps` | Bus voltage and current, averaged over the second |
| `link_hz` | Diagnostics rate over `rate_window` |
| `phase` | The board's phase error |
| `pwr`, `mot`, `sys` | Status bytes, hex (see [screen.md](screen.md#annunciator-lamps)) |
| `ping_ms` | Ping in that second, `lost`, or empty |

Columns are empty when there was no data, so gaps show.

## polls.jsonl

One JSON object per service poll (every `poll`, 5 s): `ssh_error`,
`uptime_s`, `load`, `ncpu`, `temp_c`, `throttled` (hex),
`wifi_dbm`, `wifi_mbit`, `clock_offset_s`, `services` (name, enabled,
state, since, pid, processes found, `cpu_pct` (100 = one core, over the
last poll), `mem_mb`, health and reason) and `rates_hz` (every
checked topic's rate, and `READY` / `NO REPLY` for checked nodes).

`clock_offset_s` is the robot's clock minus this computer's, to about 10
ms. Use it to line up the robot's journal with capcom's times when the
clocks are not synced.

## Marks (M)

Press `M` when something looks wrong. capcom writes a `MARK n` line into
`events.log` and saves a folder in `marks/` (marks are never deleted by
capcom):

| File | |
|---|---|
| `state.txt` | Everything `events.log` follows, as it is now |
| `events.log`, `telemetry.csv`, `polls.jsonl` | The end of this session's files: about the last 10 minutes |
| `robot.txt` | Read from the robot over ssh: date and uptime, `systemctl status` of the services, their journal for the last 10 minutes (at most 5000 lines), the kernel log of this boot (last 300 lines), `chronyc tracking`, addresses, Wi‑Fi link, power save and multicast groups, Pi throttle flags, disk, memory, `top`, and the git commit of every workspace under `~/*_ws/src` and `~/workspaces/*/src` |

The robot part runs in the background; the footer says `MARK 1: READING
THE ROBOT...`, then `MARK 1 SAVED: ...`. If the robot can't be reached the
folder still has capcom's side, and the footer says so. Everything read on
the robot is read only.

Then: "look at mark 1".

## The robot's journal (--journal)

```bash
capcom duckiebot --journal          # warnings and errors
capcom duckiebot --journal all      # everything
```

or `record_journal: warn` / `all` in the config. This follows the journal
of every `*_upstart` service, systemd's start and stop lines for them, and
the kernel's messages, into the session's `journal.log`, as the robot
writes them. The robot itself keeps nothing extra.

It costs the robot one `journalctl` process and one ssh connection, and the
network the log's traffic, which is why it is off by default:

- `warn` sends only warnings and errors (`journalctl -p warning`): light,
  unless something is spamming warnings.
- `all` sends every line, which can be a lot: a node that logs at 50 Hz, or
  a burst of checksum errors.

The header shows `REC JOURNAL WARN` (or `ALL`) while it runs, `REC` without
it.

When the link drops, capture retries every 10 s and, once back, asks for
everything since the last line it got: the robot keeps its journal in RAM
until it reboots, so the gap is filled. A capture that reconnects first
stops the `journalctl` the dropped one left running on the robot. At
`journal_mb` (200 MB) the capture stops for the session, with a `JOURNAL`
line in `events.log`.

## Cleaning up

At start capcom deletes the oldest sessions beyond `keep_sessions` (30), and
more of the oldest while all sessions together pass `keep_mb` (2000 MB).
Marks and `transactions.log` are not deleted.

| Config key | Default | |
|---|---|---|
| `record` | `true` | Record each run |
| `record_dir` | `~/.local/state/capcom` | Where |
| `record_journal` | `off` | `off`, `warn` or `all` (`--journal`) |
| `journal_mb` | `200` | A session's `journal.log` stops at this size |
| `keep_sessions` | `30` | Sessions kept |
| `keep_mb` | `2000` | Most space all sessions may use |
