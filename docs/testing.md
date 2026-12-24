# Testing

## diag_inject

The alarms are hard to test on a real robot: you'd have to short a motor to
see `R_AMP`. `diag_inject` fakes it. It copies the robot's real
diagnostics messages (so volts and amps look normal), sets the fault bits
you ask for, and publishes them for a few seconds, like the board does
while its fault latch is set.

```bash
diag_inject duckiebot                          # FLT_R + M_AMP for 5 s
diag_inject caretta -f V_LOW,POWER_ALERT -t 10
diag_inject caretta -t 0                       # one packet
diag_inject -d 77 -f FLT_L                     # by domain id, no config
```

| Option | |
|---|---|
| `ROBOT` | Robot name from the config (gives domain and topic) |
| `-d`, `--domain ID` | `ROS_DOMAIN_ID` instead of a robot name |
| `-f`, `--flags LIST` | Comma-separated flags (default `FLT_R,M_AMP`) |
| `-t`, `--time SEC` | Seconds to keep publishing (default 5; 0 = one packet) |
| `-r`, `--rate HZ` | Packets per second (default 50) |
| `-c`, `--config FILE` | Config (default: see [configuration.md](configuration.md)) |

Flags:

- power: `POWER_ALERT` `R_AMP` `L_AMP` `M_AMP` `V_HIGH` `V_LOW` `AUX` `CMD_TIMEOUT`
- motor: `FLT_R` `FLT_L`
- system: `EE_INIT` `RESTART` `CUTOFF` `WDOG` `LASTCUT` `INA219` `PARAM` `EE_WR`

The real packets keep arriving between the fake ones, so lamps may flicker.
If no real message is seen within 5 s (the robot's driver is down), it
publishes zeros and says so.

**This publishes on the robot's domain.** Anything else subscribed to the
diagnostics topic sees the fake faults too. Use it on a robot that isn't
driving, or on a test domain.

### What to expect

| Inject | Lamp | Robot | Footer | Beep |
|---|---|---|---|---|
| `M_AMP`, `V_LOW`, ... | red | NO GO | WARNING | 3 |
| `EE_INIT`, `CUTOFF`, `INA219` | red | NO GO | WARNING | 3 |
| `RESTART`, `WDOG`, `PARAM`, `EE_WR` | orange | CAUTION | CAUTION | 1 |
| `FLT_R`, `FLT_L`, `LASTCUT` | orange | unchanged | unchanged | none |
| `AUX` | green | unchanged | unchanged | none |
| `CMD_TIMEOUT` | yellow text on the STATUS row | unchanged | unchanged | none |

## Without a robot

`--no-services` and `--no-battery` turn off the ssh and ROS halves, so the
screen can be tried with only one of them available. On a spare domain,
`diag_inject -d 77` and a robot entry with `domain_id: 77` give a telemetry
source to watch.

## --once

`capcom ROBOT --once` prints the full state as text and exits, which is
handy in scripts and over ssh:

```bash
capcom caretta --once
capcom caretta --once --log rosrider -n 50
```
