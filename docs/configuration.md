# Configuration

capcom reads the first config it finds:

1. the file given with `-c FILE`,
2. `~/.config/capcom.yaml`, if it exists (a per-machine override),
3. [capcom.yaml](../capcom.yaml) next to the program, the one in the repo.

So a fresh clone runs with the repo's robots. Edit the repo's `capcom.yaml`
to change them for everyone, or copy it to `~/.config/capcom.yaml` to change
them on one machine only. `diag_inject` uses the same lookup.

The file has two parts: `defaults`, and a list of `robots`. Any default can
be overridden per robot.

## Robots

```yaml
robots:
  - name: caretta          # shown on screen; `capcom caretta`
    host: next             # ssh host or alias (default: name)
    domain_id: 2           # ROS_DOMAIN_ID
    model: caretta         # shown in the header
    services: {...}        # health checks, see below
```

| Key | |
|---|---|
| `name` | Required. Label, and the name you start capcom with |
| `host` | ssh host for services, logs, gauges and commands. An alias from `~/.ssh/config` is fine. Default: `name` |
| `domain_id` | Required. The robot's `ROS_DOMAIN_ID` |
| `model` | Shown in the header |
| `topic` | Diagnostics topic (default `/rosrider/diagnostics`) |
| `ping_host` | Address to ping. Default: the hostname ssh resolves `host` to (`ssh -G`) |
| `program_topic` | Latched `std_msgs/String` with the running program's state, shown on a PROGRAM row |
| `services` | Health checks per service |

With no robot given, `capcom` watches the robot whose `name`, else
`model`, matches the `ROBOT_MODEL` environment variable, which ROSRider
setups usually export. Without a match it watches the first robot in the list.

## Defaults

| Key | Default | |
|---|---|---|
| `topic` | `/rosrider/diagnostics` | Diagnostics topic |
| `ros_dir` | `/etc/ros/autobot` | Where the `*_upstart.d` service directories are on the robot |
| `ssh_timeout` | `5` | ssh connect timeout, seconds |
| `poll` | `5.0` | Seconds between service polls; also one sparkline bar |
| `los` | `3.0` | Seconds without diagnostics before LOS (NO GO) |
| `rate_window` | `5.0` | Seconds over which topic rates are measured |
| `timebase` | `600` | Chart width in seconds; `+` / `-` step through 60, 300, 600, 1800, 3600 |
| `history` | `3600` | Seconds of battery history kept |
| `listen` | `3.0` | `--once`: longest wait for the first telemetry message |
| `ping_interval` | `1.0` | Seconds between pings |
| `ping_warn` | `50.0` | ms; ping above this is orange |
| `ping_bad` | `200.0` | ms; ping above this, or lost, is red |
| `log_service` | `rosrider` | Service selected at start |
| `beep` | `true` | Beep when the robot gets worse |
| `chart` | `dots` | Volts and amps chart style: `dots` (the font's small `˙` `·` `.`, one point per column, three heights per row) or `braille` (2 × 4 braille dots per cell: twice the detail, but gnome-terminal draws them as big squares) |
| `ros_setup` | Jazzy + `~/workspaces/rosrider_ws` | ROS setup files sourced if `rclpy` or `rosrider_interfaces` can't be imported |
| `record` | `true` | Record each run (see [recording.md](recording.md)) |
| `record_dir` | `~/.local/state/capcom` | Where recordings go, one folder per robot |
| `record_journal` | `off` | Capture the robot's journal: `off`, `warn` or `all` (`--journal`) |
| `journal_mb` | `200` | A session's `journal.log` stops at this size |
| `keep_sessions` | `30` | Sessions kept; older ones are deleted at start |
| `keep_mb` | `2000` | Most space all sessions may use |

## Service health checks

Without a check, a service shows only its systemd state. With one, capcom
also looks inside it and reports `RUNNING`, `DEGRADED` or `DEAD`.

The key is the service name without `_upstart` (`nav2` for `nav2_upstart`).

```yaml
services:
  rosrider: {procs: [rosrider_node, twist_mux], node: /twist_mux, min_hz: 10,
             topic: [/rosrider/diagnostics, /odom, /joint_states]}
  lidar:    {procs: [ldlidar_stl_ros2_node], topic: /scan, min_hz: 5}
  slam2:    {procs: [sync_slam_toolbox_node], node: /slam_toolbox}
  base_tf:  {topic: {topic: /tf, frame: base_link}, min_hz: 20}
  carpet_localization: {procs: [carpet_localization.py], topic: /carpet_pose, alarm: false}
```

| Key | |
|---|---|
| `procs` | Processes that must be running in the service's cgroup: the executable name, or the script name for Python nodes (`follow.py`). One missing → `DEAD`, NO GO |
| `topic` | A topic the service publishes regularly, or a list of them. capcom subscribes and measures the rate; with a list, the slowest counts. Silent or below `min_hz` → `DEGRADED`, CAUTION |
| `frame` | With `topic: /tf`: count only transforms with this child frame, since several nodes publish `/tf`. An item in a topic list can be `{topic: /tf, frame: odom}` |
| `min_hz` | Lowest acceptable rate (default: any rate above zero) |
| `alarm` | `false`: show the topic's rate in HEALTH but never raise an alarm on it; `0.0 HZ` shows grey. For topics that go quiet in normal use, like a localization fix with no tag in view. Processes and the `node` check still alarm |
| `node` | A node that must answer. Every poll capcom calls its `list_parameters` service (read-only). HEALTH shows `READY`, or `NO REPLY` → `DEGRADED`. For nodes with no regular topic of their own |

Pick light topics for rates: capcom subscribes with raw (unparsed) messages
and only counts them, but a camera image still crosses the network. A
`camera_info` topic at the same rate is cheaper.

Checks only run while the service is active. Until enough messages have
been counted, HEALTH shows `...` with no alarm.
