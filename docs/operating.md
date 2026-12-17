# Operating capcom

## Starting

```bash
capcom                  # the robot $ROBOT_MODEL names, else the first in the config
capcom duckiebot        # a robot by name
capcom --robot duckiebot
```

| Option | |
|---|---|
| `ROBOT`, `-r`, `--robot ROBOT` | Robot to watch (default: the one whose name or model is `$ROBOT_MODEL`, else the first in the config) |
| `-c`, `--config FILE` | Config file (default: see [configuration.md](configuration.md)) |
| `-t`, `--timebase SEC` | Chart width in seconds (default from the config) |
| `-l`, `--log SERVICE` | Service selected at start, whose log is shown (default `log_service`, `rosrider`) |
| `-1`, `--once` | Print one plain-text report and exit |
| `-n`, `--lines N` | With `--once --log`: log lines to print (default 15) |
| `--no-beep` | Never beep |
| `--no-services` | Don't poll the robot over ssh |
| `--no-battery` | Don't listen to ROS (no telemetry, charts or lamps) |
| `--no-record` | Record nothing (see [recording.md](recording.md)) |
| `-j`, `--journal [LEVEL]` | Also capture the robot's journal into the session: `warn` (default) or `all`. Loads the robot and the network |

When stdout is not a terminal (piped, cron), capcom prints the `--once`
report.

### One robot per run

Each `capcom` watches one robot. Run one per terminal for several robots.
A second `capcom` for the same robot refuses to start:

```
capcom: already running for caretta (pid 12345); quit it with Q, or: kill 12345
```

The lock is `$XDG_RUNTIME_DIR/capcom.<robot>.lock`. The kernel releases it
when capcom ends, even after a crash. `--once` takes no lock.

## Keys

| Key | |
|---|---|
| `Q` | Quit. `Esc` does not quit |
| `TAB` `Shift-TAB` | Next / previous page: 1 SERVICES, 2 GRAPHS, 3 EVENTS (see [screen.md](screen.md#pages)); a new WARNING turns to its page by itself, except from page 3 |
| `1` `2` `3` | Page 1 SERVICES, page 2 GRAPHS, page 3 EVENTS |
| `↑` `↓` `PgUp` `PgDn` `Home` `End` | Scroll the events; `End` follows new ones (page 3) |
| `↑` `↓` (`k` `j`) | Select a service (page 1) |
| `→` (`⏎`) | Log view for the selected service (page 1) |
| `+` `-` | Chart time base: 1, 5, 10, 30, 60 minutes (page 2) |
| `R` | Poll the robot now instead of waiting for the next poll |
| `A` | All-services menu: restart or stop every running service (page 1) |
| `M` | Mark: a line in the event log and a snapshot folder (see [recording.md](recording.md#marks-m)) |
| `P` | Power menu |

## Log view

![log view](img/logview.png)

`→` on a service shows its journal in place of the service list, using all
the rows. The title shows the unit, its state, and `FOLLOWING` or
`▲ n LINES UP`.

| Key | |
|---|---|
| `←` (`Esc`, `⏎`, `Backspace`) | Back to the service list |
| `↑` `↓` | Scroll one line |
| `PgUp` `PgDn` | Scroll one page |
| `Home` (`g`) | Oldest line |
| `End` (`G`) | Newest line, and follow new ones |
| `R` | `systemctl restart` the service |
| `S` | `systemctl stop` |
| `T` | `systemctl start` |
| `E` | `systemctl enable` |
| `D` | `systemctl disable` |
| `A` | All-services menu |
| `M` | Mark |
| `P` | Power menu |
| `TAB` `2` `3` | Page 2 GRAPHS or 3 EVENTS; the log view is still there when you come back to page 1 |
| `Q` | Quit |

Service commands run at once, with no confirmation, so you can restart a
service and watch it come back in its log. The footer shows the result
(`RESTART NAV2_UPSTART ON CARETTA: DONE`, or the error), and the service list is polled again
right after.

Lines are coloured by level: errors red, warnings orange, debug dim.

## All-services menu

`A` opens a menu in the footer for every service that is running right now
(`CARETTA ALL 3 RUNNING`):

| Key | |
|---|---|
| `R` | Restart all running services |
| `S` | Stop all running services |
| any other | Cancel |

"Running" means systemd is running the service: active, starting
(activating) or reloading, as of the last poll. Stopped and failed services
are left alone, so `R` restarts what was up and doesn't start anything that
was off on purpose. To bring stopped services back, use `T` on each in the
log view.

All the services go in one `systemctl restart` (or `stop`) call over one
ssh connection, so systemd handles them together. The footer shows
`RESTART 3 RUNNING SERVICES ON CARETTA...`, then `DONE` or the error, and the
service list is polled again right after. With nothing running it says
`NO RUNNING SERVICES` and sends nothing.

## Power menu

`P` opens the power menu in the footer:

| Key | |
|---|---|
| `R` | Reboot the robot |
| `P` | Power off the robot |
| any other | Cancel |

The robot first stops all its running services, waits until they are down
(up to 45 seconds), and then reboots or powers off. The footer shows
`STOPPING 5 SERVICES`, then `SERVICES STOPPED, SENT`. A service that can't be
stopped doesn't hold it up: the footer lists it as `NOT STOPPED`, and the
robot goes down anyway. The whole sequence runs on the robot, so it finishes
even if the link drops. Expect `LOS` and `NO LINK` until it is back.

Enabled services start again at the next boot.

## --once report

`capcom --once` prints the same information as text: state, gauges,
telemetry, lamps and services, and exits. With one poll only, its `CPU*`
column is the service's average since it started, not the last 5 s. Add `--log SERVICE` to print the
last lines of a service's log too:

```bash
capcom caretta --once --log nav2 -n 30
```

It waits up to `listen` seconds for the first telemetry message.
