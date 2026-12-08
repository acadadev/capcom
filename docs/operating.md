# Operating capcom

## Starting

```bash
capcom                  # the first robot in the config
capcom duckiebot        # a robot by name
capcom --robot duckiebot
```

| Option | |
|---|---|
| `ROBOT`, `-r`, `--robot ROBOT` | Robot to watch (default: the first in the config) |
| `-c`, `--config FILE` | Config file (default: see [configuration.md](configuration.md)) |
| `-t`, `--timebase SEC` | Chart width in seconds (default from the config) |
| `-l`, `--log SERVICE` | Service selected at start, whose log is shown (default `log_service`, `rosrider`) |
| `-1`, `--once` | Print one plain-text report and exit |
| `-n`, `--lines N` | With `--once --log`: log lines to print (default 15) |
| `--no-beep` | Never beep |
| `--no-services` | Don't poll the robot over ssh |
| `--no-battery` | Don't listen to ROS (no telemetry, charts or lamps) |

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
| `↑` `↓` (`k` `j`) | Select a service |
| `⏎` | Log view for the selected service |
| `+` `-` (`→` `←`) | Chart time base: 1, 5, 10, 30, 60 minutes |
| `R` | Poll the robot now instead of waiting for the next poll |
| `P` | Power menu |

## Log view

![log view](img/logview.png)

`⏎` on a service shows its journal in place of the service list, using all
the rows. The title shows the unit, its state, and `FOLLOWING` or
`▲ n LINES UP`.

| Key | |
|---|---|
| `Esc`, `⏎`, `Backspace` | Back to the service list |
| `↑` `↓` | Scroll one line |
| `PgUp` `PgDn` | Scroll one page |
| `Home` (`g`) | Oldest line |
| `End` (`G`) | Newest line, and follow new ones |
| `R` | `systemctl restart` the service |
| `S` | `systemctl stop` |
| `T` | `systemctl start` |
| `E` | `systemctl enable` |
| `D` | `systemctl disable` |
| `P` | Power menu |
| `Q` | Quit |

Service commands run at once, with no confirmation, so you can restart a
service and watch it come back in its log. The footer shows the result
(`RESTART NAV2_UPSTART ON CARETTA: DONE`, or the error), and the service list is polled again
right after.

Lines are coloured by level: errors red, warnings orange, debug dim.

## Power menu

`P` opens the power menu in the footer:

| Key | |
|---|---|
| `R` | Reboot the robot |
| `P` | Power off the robot |
| any other | Cancel |

The command is sent at once. The robot runs it a second later so ssh can
return cleanly; expect `LOS` and `NO LINK` until it is back.

## --once report

`capcom --once` prints the same information as text: state, gauges,
telemetry, lamps and services, and exits. Add `--log SERVICE` to print the
last lines of a service's log too:

```bash
capcom caretta --once --log nav2 -n 30
```

It waits up to `listen` seconds for the first telemetry message.
