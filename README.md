# RaspPi4-MetaTrader
# MetaTrader 5 on ARM64 with Docker

Run MetaTrader 5 on an ARM64 Linux host and access its desktop through a web
browser. **MT5 launch and browser access were confirmed on a Raspberry Pi 4
Model B Rev 1.4.**

This project adapts [gmag11/MetaTrader5-Docker](https://github.com/gmag11/MetaTrader5-Docker)
using the [ARM64 Hangover fork](https://github.com/pmcenery/MetaTrader5-Docker-Image/tree/arm64-wine-hangover).
The Linux container and Wine runtime run as ARM64. Hangover emulates the
Windows x86/x64 application code, so MT5 itself remains a Windows application.

## Features

- ARM64 container using the LinuxServer Debian Bookworm KasmVNC base.
- Browser desktop with configurable username and password.
- Hangover 11.16 with FEX for Windows x64 and Box64 for Windows x86.
- Automatic first-start installation of the runtime and MT5.
- Persistent Wine prefix, terminal data, charts, and settings under `/config`.
- Docker Compose and Portainer deployment.
- Optional separate container for a second trading account.
- Optional Python bridge inherited from the upstream startup script.

**Validation scope:** the original Hangover configuration was confirmed working
by its user on one Raspberry Pi 4. These public templates parameterize the
credentials, ports, and data folders, and bind the optional RPC port to
localhost by default. The templates have passed YAML schema and shell syntax
checks; a fresh deployment of these public templates has not been separately
confirmed. Python integration, two simultaneous accounts, strategy testing,
and unattended EA operation have not been validated.

## Tested device

| Item | Recorded configuration |
|---|---|
| Device | Raspberry Pi 4 Model B Rev 1.4 |
| Host OS | Raspbian GNU/Linux 11, Bullseye |
| Kernel architecture | `aarch64` |
| Host package architecture | `armhf`, a 32-bit userland |
| Container platform | `linux/arm64` |
| Kernel page size | 4096 bytes required and checked by bootstrap |
| Hangover release configured | 11.16, Debian 12 ARM64 packages |
| Confirmed result | MT5 opens and is accessible through the browser desktop |
| First success report | 6 December 2026 |
| RAM, exact kernel/Docker version, MT5 build | 8GB, Docker version 28.5.2, build ecc6942, MT5 build 6380 |

## Requirements

- A Linux host with an `aarch64` kernel able to execute ARM64 containers.
- A kernel using 4096-byte memory pages.
- Docker with Compose v2, or Portainer connected to Docker Standalone.
- Internet access for the base image, Hangover, MT5, Wine Mono, and Python packages.
- Available disk space for the desktop, runtime, Wine prefix, and downloaded data.
- Available RAM and CPU for the intended charts, indicators, and EAs. No minimum
  RAM or performance benchmark has been established for this project.

Check the host before deployment:

```bash
uname -m
getconf PAGESIZE
dpkg --print-architecture
```

The first two results must be `aarch64` and `4096`. On Debian-derived hosts,
the third result identifies the userland architecture and may differ from
the kernel architecture.

The Compose files retain `seccomp=unconfined` from the working mixed-architecture
Pi setup. This disables Docker syscall filtering for these containers. They
do not request privileged mode.

## Quick start with Docker Compose

Replace `YOUR_GITHUB_USERNAME` with the owner of your copy of this repository.

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/metatrader5-docker-arm64.git
cd metatrader5-docker-arm64
cp .env.example .env
chmod 600 .env
nano .env
```

Set `MT5_PASSWORD` to a private browser password. The template leaves it empty,
and Compose refuses to deploy the first instance until it is set. These are
desktop credentials; enter your trading-account credentials inside MT5.

Validate and start the stack:

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose logs -f --tail 100 mt5-native
```

Open:

```text
http://<PI_IP>:3002
```

Log in with `MT5_USER` and `MT5_PASSWORD`. Once MT5 opens, select
**File → Login to Trade Account** and choose the appropriate broker server.

On first container creation, the bootstrap downloads approximately **293 MB**
for Hangover, plus its dependencies and the Windows application components.
The desktop starts after the initial runtime installation. On a Pi this can
take several minutes or longer; follow the logs rather than assuming a fixed
completion time.

## Deploy with Portainer

Use a **Docker Standalone** environment.

1. Open **Stacks → Add stack** and choose a descriptive name.
2. Use **Upload** or **Web editor** with `compose.yaml`. You can also use
   **Git repository** with this repository URL and `compose.yaml` as the Compose path.
3. Under **Environment variables**, add `MT5_USER` and `MT5_PASSWORD`, or use
   **Load variables from .env file** with your private local file.
4. Set `DATA_DIR` to an absolute path on the Docker host, such as
   `/srv/mt5/MT5-1-native`. This makes the persistent location explicit.
5. Deploy the stack and follow the `mt5-native` container logs.
6. Open `http://<PI_IP>:3002`.

A committed `.env.example` does not supply your private password automatically.
Keep your real `.env` local and use Portainer's environment-variable controls.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `MT5_USER` | `mt5user` | Browser desktop username |
| `MT5_PASSWORD` | Required | Browser desktop password |
| `TZ` | `Etc/UTC` if unset | Container timezone; the example uses `Asia/Ho_Chi_Minh` |
| `WEB_PORT` | `3002` | Host port for the browser desktop |
| `DATA_DIR` | `./MT5-1-native` | Host folder mounted as `/config` |
| `RPC_BIND_IP` | `127.0.0.1` | Host interface for the optional Python RPC port |
| `RPC_PORT` | `8002` | Host port mapped to the Python bridge's internal port `8001` |

The default desktop is reachable on the host's network interfaces. Use it on
a trusted network or through an authenticated TLS gateway/VPN. HTTP does not
encrypt the desktop credentials. The Python RPC service is not intended for
direct public exposure; its published port is restricted to localhost here.

## Two MT5 accounts

Use **one independent container and data folder per account**. The optional
second-instance file provides:

| Instance | Container | Browser port | Host data folder |
|---|---|---|---|
| First | `mt5-native` | `3002` | `./MT5-1-native` |
| Second | `mt5-account2` | `3003` | `./MT5-2-native` |

Set `MT5_USER_2` and `MT5_PASSWORD_2` in your private `.env`, then deploy the
second file as a **separate Compose project**:

```bash
sudo docker compose -p mt5-account2 -f compose.account2.yaml config --quiet
sudo docker compose -p mt5-account2 -f compose.account2.yaml up -d
```

With Portainer, create a separate stack using `compose.account2.yaml`, supply
the second-instance variables, and use a distinct absolute `DATA_DIR_2`.

Open `http://<PI_IP>:3003` in another browser tab or window and log in to the
second trading account inside MT5. Never share the same `/config` host folder
between running instances.

## Persistent data, EAs, and indicators

The entire `/config` directory is persisted through the configured host folder.
The Wine prefix is `/config/.wine`.

Inside MT5, choose **File → Open Data Folder** to locate the active terminal's
data folder. Place EAs in `MQL5/Experts`, indicators in `MQL5/Indicators`,
and scripts in `MQL5/Scripts`. Use this menu to find the actual location because
it depends on the terminal's normal or portable mode.

Keep runtime data out of Git. It may contain account details, saved passwords,
EA state, trading history, and private files.

For a consistent backup, stop the container and copy its host data folder,
then start it again:

```bash
sudo docker compose stop
# Back up the folder selected by DATA_DIR using your normal backup tool.
sudo docker compose start
```

Use a fresh data folder when moving from the earlier AMD64/QEMU setup to
Hangover. Existing Hangover deployments should retain their current host data
folder when moving between stacks.

## Optional Python integration

The pinned upstream bootstrap attempts to install:

| Component | Configured version |
|---|---|
| Windows Python | 3.9.13, x64 |
| Windows `MetaTrader5` package | 5.0.36 |
| `mt5linux` bridge | 0.1.9 |
| Wine Mono for Hangover | 11.3.0 |

It starts the Linux bridge on internal port `8001`, mapped to host
`127.0.0.1:8002` by default.

Consult [mt5linux](https://github.com/lucas-campagna/mt5linux) for its API and
[the troubleshooting notes](docs/TROUBLESHOOTING.md) for diagnostics.

## Lifecycle and troubleshooting

```bash
sudo docker compose ps
sudo docker compose logs --tail 100 mt5-native
sudo docker stats --no-stream mt5-native
sudo docker compose restart
sudo docker compose down
```

The runtime is installed into the container's writable layer. An ordinary
restart retains it; **container recreation repeats the installation**.
The separate host data folder persists unless you delete or change it.
The base image tag and MT5's own updates can introduce compatibility changes.

For `exec format error`, earlier exit code 159, missing Wine files, a blank
desktop, or MT5's debugger-detected dialog, see
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Repository files

| File | Purpose |
|---|---|
| `README.md` | ARM64 setup, usage, and validation limits |
| `compose.yaml` | First MT5 instance |
| `compose.account2.yaml` | Optional second independent instance |
| `.env.example` | Public configuration template with no real password |
| `.gitignore` | Excludes local credentials and runtime data |
| `.gitattributes` | Consistent text line endings |
| `docs/TESTED-DEVICE.md` | Raspberry Pi 4 test record |
| `docs/TROUBLESHOOTING.md` | Diagnostics and known limitations |
| `LICENSE.md` | Retained upstream MIT license |
| `NOTICE.md` | Attribution, pinned inputs, and dependency notices |

A `Dockerfile` is not required for this deployment method. Compose uses the
ARM64 LinuxServer base image and performs runtime setup on first creation.
No prebuilt MT5 ARM64 image is published by this repository.

An optional screenshot can be added later under `docs/images/` after hiding
account numbers, balances, usernames, and other private information. No
screenshot is supplied as proof of the Pi test.

## Contributing

Report your device model, kernel and userland architectures, kernel page size,
Docker version, MT5 build, and sanitized logs. Distinguish a successful desktop
launch from successful Python integration, EA operation, and long-running use.

## Acknowledgments and license

Thanks to [gmag11/MetaTrader5-Docker](https://github.com/gmag11/MetaTrader5-Docker),
[pmcenery's ARM64 Hangover fork](https://github.com/pmcenery/MetaTrader5-Docker-Image/tree/arm64-wine-hangover),
[Hangover](https://github.com/AndreRH/hangover), [Wine](https://www.winehq.org/),
[FEX](https://github.com/FEX-Emu/FEX), [Box64](https://github.com/ptitSeb/box64),
[LinuxServer](https://github.com/linuxserver/docker-baseimage-kasmvnc),
[KasmVNC](https://github.com/kasmtech/KasmVNC), and
[mt5linux](https://github.com/lucas-campagna/mt5linux).

The repository configuration and documentation are distributed under the
[retained MIT license](LICENSE.md). Dependencies and proprietary MetaTrader 5
remain subject to their own terms. See [NOTICE.md](NOTICE.md).


