# NetScope Inventory

A local-first network inventory dashboard. NetScope finds the devices on a network
you administer, records their addresses and manufacturers, separates IoT hardware
from IT assets, and turns the result into an authorized assessment checklist.

![NetScope landing page](docs/landing.png)

```
git clone https://github.com/spideyanik/network-inventory.git
cd network-inventory
./run
```

No packages to install. Python 3.10+, `nmap`, and a Linux host are all it needs.

## What it does

- **Discovery** — host discovery over the 50 most common TCP ports with light
  service detection. Online hosts are recorded with hostname, IPv4 and MAC
  address, manufacturer, and a best-effort device type.
- **Service inventory** — a bounded scan of the open TCP services on each host,
  including product and version banners where the service reveals them.
- **Assessment planning** — for any device, NetScope builds a device-specific,
  non-destructive checklist for IT, network, and IoT assets. Plans export as JSON
  so findings can be tracked as evidence.
- **Read-only sharing** — publish the current inventory behind an unguessable
  link. Viewers see device names, addresses, and scan details, and the owner can
  revoke the link at any time.
- **Agent mode** — a public controller with isolated workspaces and outbound-only
  desktop agents, so several people can inventory their own LANs without exposing
  the controller host's network.

The interface adapts to desktop, tablet, and phone widths, with device and
service filters, sortable columns, copyable addresses, a persistent dark theme,
and CSV or JSON export of the filtered inventory.

## Screenshots

| Workspace inventory | Read-only share |
| --- | --- |
| ![Device inventory](docs/dashboard.png) | ![Shared inventory](docs/shared-view.png) |

## Quick start

```bash
git clone https://github.com/spideyanik/network-inventory.git
cd network-inventory
./run
```

`./run` prints the NetScope banner, starts the server on the first free port from
`8080` upwards, waits until the dashboard answers, and opens it in your browser.
Press `Ctrl+C` to stop it.

```bash
./run --port 9090     # pin the port
./run --no-browser    # start the server only and print the URL
./run --help
```

Install the system dependencies on Debian or Ubuntu with:

```bash
sudo apt install python3 nmap
```

## Pages

The interface is split into independent pages that share the same server state:

| Page | URL |
| --- | --- |
| Inventory | <http://127.0.0.1:8080/inventory> |
| Assessments | <http://127.0.0.1:8080/assessments> |
| Activity | <http://127.0.0.1:8080/activity> |

Select a directly connected network, choose a scan depth, and review the result.
Inventory updates live while a scan is running.

## Agent mode

The controller lets separate users inventory their own local networks without
exposing the controller host's LAN. Each user creates an isolated capability
workspace and pairs an outbound-only desktop agent.

```bash
./run-controller.sh                      # start the controller (port 8090)
python3 agent.py --server https://your-controller.example --pair ABCD1234
python3 agent.py                         # keep the agent polling
```

The pairing code is single-use and expires after ten minutes. Scan results stay
in the workspace after the agent disconnects, so a workspace remains useful as a
record between scans. The agent accepts only directly connected RFC1918 IPv4
networks with no more than 4,096 addresses; arbitrary CIDRs and public internet
targets are rejected.

## Configuration

| Variable | Used by | Default | Purpose |
| --- | --- | --- | --- |
| `NETSCOPE_USERNAME` | `app.py` | unset | Enables HTTP basic auth when set with `NETSCOPE_PASSWORD` |
| `NETSCOPE_PASSWORD` | `app.py` | unset | Password for the basic auth gate |
| `NETSCOPE_DB` | `controller.py` | `data/controller.db` | SQLite file behind the public controller |
| `NETSCOPE_PORT` | `run` | `8080` | Starting port for the launcher |

For an authenticated deployment, create the private environment file first:

```bash
cp .netscope-env.example .netscope-env
chmod 600 .netscope-env
./run-public.sh
```

The service binds to `127.0.0.1` by default. Do not expose it to another network
without authentication and HTTPS. Never commit `.netscope-env`, tunnel
credentials, or TLS certificates.

## Project layout

```
.
├── app.py                # LAN dashboard server, scan orchestration, assessments
├── agent.py              # Desktop agent that executes controller scan tasks
├── controller.py         # Public controller: workspaces, agents, shares, storage
├── run                   # One-command launcher with banner and browser handoff
├── run.sh                # Plain server launcher
├── run-public.sh         # Launcher that loads .netscope-env before starting
├── run-controller.sh     # Launcher for the public controller
├── static/               # Inventory, assessments, and activity pages
├── public/               # Controller landing page and workspace dashboard
├── docs/                 # Screenshots used in this README
└── data/                 # Local database and runtime state (git-ignored)
```

The project has no Python or JavaScript dependencies outside the standard
library; `nmap` is the only external program it calls.

## Scope and limits

- Host discovery checks the 50 most common TCP ports with light service detection.
- It does not test vulnerabilities, credentials, or internal device processes.
- Targets must be inside a directly connected IPv4 network, and a single scan is
  limited to 4,096 addresses.
- Service detection is limited to the first 128 online devices per scan.
- MAC addresses are generally visible only on the same layer-2 network.
- Device type is a best-effort classification from hostname and manufacturer.
- The local inventory is kept in memory and resets when the service restarts.
- Assessment plans are non-destructive and do not launch exploits, password
  attacks, denial-of-service tests, or persistence actions.

## Responsible use

NetScope is built for networks you own or are authorized to administer. Scanning
a network without permission may be illegal where you are. The tool deliberately
refuses public internet ranges and anything outside a directly connected subnet.

## License

MIT — see [LICENSE](LICENSE).
