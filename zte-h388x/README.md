Italiano: [README.it.md](README.it.md)
# check_zte_h388x

Nagios/Icinga plugin for the ZTE H388X modem (firmware AGZHP_1.4.4). It reads the
web interface to check the WAN status (fiber/SFP), LAN port traffic, Wi-Fi traffic
and devices, and connected hosts.

## Requirements

- Python 3.8 or later (standard library only, no external dependencies)
- HTTP access to the modem from the monitoring server
- A read-only user on the modem (recommended)

## Installation

With OMD, copy the plugin to the site's plugin directory:

```bash
cp check_zte_h388x.py /omd/sites/casa/local/lib/monitoring-plugins/check_zte_h388x
chmod 755 /omd/sites/casa/local/lib/monitoring-plugins/check_zte_h388x
```

## Credentials

The plugin reads the username and password from a `KEY=VALUE` file:

```
# /omd/sites/casa/etc/zte.env
ZTE_USER=admin
ZTE_PASS=your_password
```

Permissions: the file must be readable only by the site user.

```bash
chown casa:casa /omd/sites/casa/etc/zte.env
chmod 600 /omd/sites/casa/etc/zte.env
```

The plugin refuses to run if the file is accessible by other users.

## Authorized devices file

Optional, used by the `hosts` mode. Format of each line:

```
mac hostname   # comment
mac,hostname   # comment
mac            # without hostname
```

Everything after `#` is ignored. Example:

```
# authorized devices
86:79:1E:03:EF:B9   iPad            # phone
B8:27:EB:E2:7D:1E   berry           # raspberry
00:0C:29:8C:D3:92   opnsense        # VM
```

Rules:

- the MAC must use the `xx:xx:xx:xx:xx:xx` format, with colons;
- the hostname cannot contain spaces (use `-` or `_`);
- a line with more than two fields, or an invalid MAC, makes the check fail,
  reporting the line number.

The hostname shown in the table comes from the file; if missing, the name announced
by the device; if that is also missing, `(nessun nome)`.

## Modes

| Mode      | What it checks                                              |
|-----------|-------------------------------------------------------------|
| `wan`     | WAN link status, speed, optical power RX/TX (dBm)           |
| `traffic` | LAN port traffic (kbit/s and counters)                      |
| `wifi`    | Active SSIDs, traffic per network and band                  |
| `hosts`   | Connected hosts, known/unknown per port and SSID            |

## Usage

```bash
check_zte_h388x -H 192.168.1.1 -m wan --expect-speed 1000 -w -25 -c -28 --creds zte.env
check_zte_h388x -H 192.168.1.1 -m traffic -p LAN2,LAN4 -w 50000 --creds zte.env
check_zte_h388x -H 192.168.1.1 -m wifi --creds zte.env
check_zte_h388x -H 192.168.1.1 -m hosts -w 15 -c 25 --allowed-macs zte_macs.txt --creds zte.env
```

Main options:

| Option           | Meaning                                              |
|------------------|------------------------------------------------------|
| `-H`             | modem IP address                                     |
| `-m`             | mode (`wan`, `traffic`, `wifi`, `hosts`)             |
| `--creds`        | file with `ZTE_USER` and `ZTE_PASS`                  |
| `-p`             | LAN ports that must be `Up` (`traffic` only)         |
| `--expect-speed` | expected WAN speed in Mbps                           |
| `-w` / `-c`      | warning / critical thresholds                        |
| `--allowed-macs` | authorized devices file (`hosts` only)               |
| `-d`             | debug output on stderr (manual tests only)           |

With a negative `-w` (e.g. dBm), pass the value with a space: `-w -25`.

## Icinga/OMD configuration

Commands in `zte_h388x.cfg`, with the file paths defined in `resource.cfg`:

```cfg
define command {
    command_name    check_zte_wan
    command_line    $USER1$/check_zte_h388x -H $HOSTADDRESS$ -m wan --expect-speed 1000 -w -25 -c -28 --creds $USER3$/zte.env
}
```

Each check is a service on a host dedicated to the modem. The recommended
`check_interval` is 5 minutes for traffic (the speed calculation depends on the
interval between two runs) and 10 minutes for Wi-Fi and hosts.

## Output format

First line: status and summary, with the performance data after `|`.

```
OK - 12 host connessi (6 WiFi, 6 LAN) [LAN2: 5 noti, 0 sconosciuti ; ...] | 'hosts'=12;15;25 ...
```

The following lines (`hosts` only) contain the device table, without borders,
with columns aligned by spaces.

Performance data:

- `c` after a value marks a cumulative counter: it lets the backend calculate
  the derivative (speed);
- labels are simple names (letters, digits, `_`), so NagFlux stores them as
  separate series.

## Display

Thruk does not interpret HTML tags in the long output and does not guarantee a
monospace font: the device table is readable in the terminal with `-v`, and in the
service summary. Do not use the `|` character in the long output: Icinga reads it
as the separator for performance data.

## Troubleshooting

- **`login rifiutato dal modem (login_need_refresh)`**: the login was not
  completed. Check the credentials and that the User-Agent has not changed.
- **`sessione non valida (SessionTimeout)`**: the session is not tied to the
  correct page. The plugin opens the menu page first, as the browser does.
- **`sezione ... assente nella risposta`**: the modem changed the page format after
  a firmware update. Compare the response with the one from the browser (F12 → Network).
- **Counters reset to zero**: the modem was rebooted. The sample is discarded and
  the speed restarts from the next one.o. Il campione viene scartato
  e la velocità riparte dal successivo.
