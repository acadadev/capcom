# CAPCOM

*A mission control console for ROS 2 robots, in the terminal.*

`capcom` is a console for robots built on
[ROSRider](https://github.com/acadadev/rosrider). One full-screen terminal
page shows the robot's link, computer, power and services, says whether the
robot is GO, and lets you restart a service or read its log, without opening
ten terminals.

It is plain text, so it runs anywhere a terminal does: locally, over ssh, or
on a serial console. That makes it hard to kill: no display server, no
browser, very little bandwidth, and it keeps working on a weak field link
where a GUI would give up.

Not on ROSRider? With `--no-battery`, the services (with their process
checks), link and computer panels work for any ROS 2 robot whose nodes run
as systemd services.

![capcom watching duckiebot, page 1 SERVICES](docs/img/capcom.png)

![page 2 GRAPHS](docs/img/graphs.png)

![page 3 EVENTS](docs/img/events.png)

## What it shows

- **GO / CAUTION / NO GO** for the robot, with a master **CAUTION** and
  **WARNING** lamp in the footer and a beep when things get worse.
- **Link:** ping (latency, loss), Wi‑Fi signal and bitrate, with sparklines
  on a shared 5‑second time base.
- **Computer:** CPU load, temperature and Raspberry Pi throttle flags
  (under-voltage, capped, throttled, hot).
- **Power:** bus voltage and current from the ROSRider board, with a strip
  chart (1 to 60 minutes) and a LOS alarm when telemetry stops.
- **Annunciators:** the board's power, motor and system status bits as lamps
  (over-current, over/under-voltage, motor faults, drive mode, direction).
- **Services:** every `*_upstart` systemd service on the robot with its
  enabled/running state, and a health check per service: required processes,
  topic rates, or a node that must answer.
- **Logs:** the selected service's journal, live.

The robot's panel has three pages (`TAB`, or `1` / `2` / `3`):
**1 SERVICES** with ping, the running program, the services, the log and
the STATUS readout, **2 GRAPHS** with Wi‑Fi, load, temperature, the volts
and amps charts and the annunciator lamps, and **3 EVENTS** with this run's
event log: every change capcom saw and every command it sent. HOST is on
all three.

And from the same screen you can restart, stop, start, enable or disable a
service, and reboot or power off the robot.

## Requirements

On the workstation:

- ROS 2 (developed on Jazzy) with `rclpy` and `rosrider_interfaces`
  (capcom sources the ROS setup files itself if they are not loaded)
- Python 3 with PyYAML
- `ssh` with key login to the robot, and `ping`
- A terminal with 256 colours and a font with box-drawing
  characters (most do)

On the robot:

- ROS nodes run as systemd services named `<name>_upstart`, each with a
  directory `/etc/ros/autobot/<name>_upstart.d`.
  Services that don't follow this are not shown; see
  [docs/robot-setup.md](docs/robot-setup.md#services)
- `journalctl`, and `iw` for the Wi‑Fi gauge
- Linger for the ssh user, if the ROS nodes run as that user:
  `loginctl enable-linger <user>`. Without it, capcom's ssh logins can wipe
  the nodes' shared memory (see
  [docs/robot-setup.md](docs/robot-setup.md#linger))
- Passwordless `sudo` for `systemctl`, `reboot` and `poweroff`, if you want
  the service and power commands (see [docs/robot-setup.md](docs/robot-setup.md))

## Install

Clone it into your home directory and link the two programs into `~/bin`:

```bash
git clone https://github.com/acadadev/capcom.git ~/capcom
mkdir -p ~/bin
ln -s ~/capcom/capcom ~/bin/capcom
ln -s ~/capcom/diag_inject ~/bin/diag_inject
```

Put `~/bin` on your `PATH`, if it isn't already (`echo $PATH` to check):

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Then run it:

```bash
capcom
```

That's all: the robots are configured in the repo's
[capcom.yaml](capcom.yaml), which capcom reads from next to itself (through
the `~/bin` link too). Edit it to add or change robots
([docs/configuration.md](docs/configuration.md)). Without the links, run it
from the clone: `./capcom`.

## Use

```bash
capcom              # the robot $ROBOT_MODEL names, else the first in the config
capcom duckiebot    # a robot by name (or --robot duckiebot)
capcom -t 60        # start with a 1 minute chart
capcom --once       # print one plain-text report and exit
```

One robot per run: open another terminal for another robot. A second
`capcom` for the same robot refuses to start, so a forgotten one in a tmux
window can't double the ssh polling.

| Key | Action |
|---|---|
| `Q` | Quit (ABORT) |
| `↑` `↓` | Select a service |
| `→` | Show the selected service's log in place of the list |
| `+` `-` | Chart time base: 1, 5, 10, 30, 60 minutes |
| `R` | Poll the robot now (RECYCLE) |
| `A` | All running services: then `R` restart all or `S` stop all |
| `P` | Power menu, then `R` reboot or `P` power off; stops all services first |
| `M` | Mark: note the moment and save a snapshot of the robot's state |

In the log view: `←` goes back, `↑` `↓` `PgUp` `PgDn` `Home` `End`
scroll, and `R` `S` `T` `E` `D` restart, stop, start, enable or disable the
service at once.

Full details: [docs/operating.md](docs/operating.md).

Each run records its events, telemetry and the commands it sent under
`~/.local/state/capcom/<robot>/`, with no extra load on the robot;
`--journal` also captures the robot's logs. See
[docs/recording.md](docs/recording.md).

## Documentation

- [docs/screen.md](docs/screen.md): every part of the screen, the lamps, and
  what makes the robot GO, CAUTION or NO GO
- [docs/operating.md](docs/operating.md): keys, the log view, service and power
  commands, command-line options
- [docs/configuration.md](docs/configuration.md): the YAML file and the service
  health checks
- [docs/recording.md](docs/recording.md): what each run records, marks, and
  capturing the robot's journal
- [docs/robot-setup.md](docs/robot-setup.md): what the robot needs (ssh, sudo,
  services)
- [docs/testing.md](docs/testing.md): `diag_inject` for testing the alarms,
  and `--once`

## Files

| File | |
|---|---|
| `capcom` | The console (a single Python file) |
| `diag_inject` | Publishes fake diagnostics packets with fault bits set, to test the lamps and alarms |
| `capcom.yaml` | The robots: caretta and duckiebot |
| `LICENSE` | Apache License 2.0 |

## License

Apache License 2.0, the same licence as ROS 2. See [LICENSE](LICENSE).
