# Robot setup

capcom needs no software on the robot beyond ROS and standard tools. It
reaches the robot two ways:

- **ROS 2** on the robot's `ROS_DOMAIN_ID`: telemetry, topic rates and
  node checks. capcom only subscribes and calls `list_parameters`; it never
  publishes on the robot's domain.
- **ssh**: services, journal, gauges, and the service and power commands.

## ssh

capcom runs `ssh -o BatchMode=yes <host> ...`, so key login must work
without a password prompt:

```bash
ssh-copy-id next
ssh next true          # must return without asking anything
```

An alias in `~/.ssh/config` is fine as `host`. Ping uses the hostname the
alias resolves to; set `ping_host` if that's not pingable.

## Services

capcom only shows services that follow two rules. A service that breaks
either one is not listed.

1. **The systemd unit is named `<name>_upstart`**, for example
   `nav2_upstart.service`.
2. **It has a directory `<name>_upstart.d` in `/etc/ros/autobot`** on the
   robot, for example `/etc/ros/autobot/nav2_upstart.d`.

capcom finds services by scanning `/etc/ros/autobot/*_upstart.d`; each
directory found is one row, named after it without `_upstart.d`
(`nav2_upstart.d` → `NAV2`). On caretta that looks like:

```
/etc/ros/autobot/
├── lidar_upstart.d/       → lidar_upstart.service     → LIDAR
├── nav2_upstart.d/        → nav2_upstart.service      → NAV2
├── rosrider_upstart.d/    → rosrider_upstart.service  → ROSRIDER
├── slam2_upstart.d/       → slam2_upstart.service     → SLAM2
└── state_upstart.d/       → state_upstart.service     → STATE
```

On a ROSRider robot each service is a small set of plain files:

| File | |
|---|---|
| `/lib/systemd/system/<name>_upstart.service` | The systemd unit |
| `/usr/sbin/<name>_upstart-start` | Sets up the ROS environment and runs `ros2 launch` as the robot user |
| `/usr/sbin/<name>_upstart-stop` | Stops it |
| `/etc/ros/autobot/<name>_upstart.d/installed_files` | The list of the files above |

The layout comes from `robot_upstart`, which is no longer maintained; the
files are now written and kept directly, without it.

For your own service, name its unit `<name>_upstart` and create the
directory. capcom only checks that the directory exists; what is inside it
doesn't matter.

```bash
sudo mkdir -p /etc/ros/autobot/mynode_upstart.d   # mynode_upstart.service
```

Services somewhere else: set `ros_dir` in the config. `robot_upstart`
itself puts them in `/etc/ros/<ros distro>`, so a robot set up with it needs,
for example, `ros_dir: /etc/ros/jazzy`.

If the list says `NO *_UPSTART.D SERVICES`, ssh works but nothing in
`ros_dir` matches.

The config's health checks use the name without `_upstart`
(`services: {nav2: {...}}`).

For each service capcom reads `systemctl is-enabled`, `systemctl show`, and
the processes in the unit's cgroup.

Reading the journal (`journalctl -u <unit>`) needs the ssh user to be in the
`systemd-journal` or `adm` group, or the log stays empty for system units:

```bash
sudo usermod -aG systemd-journal $USER     # on the robot
```

## Gauges

| Gauge | Needs on the robot |
|---|---|
| UP, LOAD | `/proc/uptime`, `/proc/loadavg` |
| TEMP | `/sys/class/thermal/thermal_zone0/temp` |
| THR | Raspberry Pi firmware `get_throttled` in sysfs, or `vcgencmd` |
| WIFI | `iw` (`sudo apt install iw`) and a wireless interface |

A missing one just shows `-`.

## sudo for commands

Service and power commands run with `sudo -n` (never prompting). Without
passwordless sudo they fail with an error in the footer; monitoring still
works. To allow exactly these commands, on the robot:

```bash
sudo visudo -f /etc/sudoers.d/capcom
```

```
# capcom: service and power commands without a password
ros ALL=(root) NOPASSWD: /usr/bin/systemctl restart *_upstart, \
                         /usr/bin/systemctl stop *_upstart, \
                         /usr/bin/systemctl start *_upstart, \
                         /usr/bin/systemctl enable *_upstart, \
                         /usr/bin/systemctl disable *_upstart, \
                         /usr/sbin/reboot, /usr/sbin/poweroff
```

Replace `ros` with the ssh user.

## ROS domain and discovery

capcom joins the robot's domain from the workstation, so ROS discovery
must work between the two: the same `ROS_DOMAIN_ID`, a network that passes
multicast, and the same RMW. If ssh works but STATUS stays at `LOS`, check
discovery first:

```bash
ROS_DOMAIN_ID=2 ros2 topic hz /rosrider/diagnostics
```
