# Troubleshooting

## Start with the architecture

```bash
uname -m
getconf PAGESIZE
dpkg --print-architecture
sudo docker inspect mt5-native --format '{{.Config.Image}}'
sudo docker logs --tail 100 mt5-native
```

This deployment requires an `aarch64` kernel and 4096-byte pages. An `armhf`
package architecture describes the host userland and does not by itself prove
that the kernel is 32-bit. The recorded Pi used an `aarch64` kernel.

## Compose says MT5_PASSWORD is missing

Copy `.env.example` to `.env` and set a private `MT5_PASSWORD`. In Portainer,
set it under the stack's environment variables. `MT5_PASSWORD_2` is separately
required by `compose.account2.yaml`.

Validate without printing the resolved credentials:

```bash
sudo docker compose config --quiet
```

Do not paste an expanded `docker compose config` into a public issue because it
can contain your password.

## exec /init: exec format error

This commonly indicates an architecture mismatch or a host kernel that cannot
execute the selected binaries. This repository uses `platform: linux/arm64`
with the LinuxServer base image. Verify that the host kernel is `aarch64`.

The earlier `gmag11/metatrader5_vnc` AMD64 image is a different deployment path.
Selecting `linux/amd64` does not convert that image to ARM64. This Hangover
configuration does not require registering an AMD64 Linux-container emulator.

## Earlier exit code 159

In the earlier AMD64/QEMU attempt on the mixed-architecture Pi, an ordinary
AMD64 Alpine test failed until Docker syscall filtering was disabled. Exit
159 is consistent with termination by SIGSYS on that system.

The working Hangover configuration retains `seccomp=unconfined` for this
mixed-architecture environment. This disables syscall filtering for that
container. It is not proof that every ARM64 host requires the same setting.

## The desktop is initially unavailable

The bootstrap installs packages before starting `/init`. The browser port will
not be ready during that stage. Follow the logs for download progress and
errors:

```bash
sudo docker compose logs -f --tail 100 mt5-native
```

Look for `[bootstrap] Runtime ready`, then the desktop startup and MT5 installation
messages. The Hangover archive alone is approximately 293 MB. Slow networking,
storage, or emulation can extend setup time.

An `Up` container state does not prove that installation has finished or MT5
has opened.

## Installation repeats after an update

Hangover and supporting packages are installed in the container's writable
layer. A restart retains them. Removing/recreating the container, including
during some stack updates, starts that installation again.

Wine and MT5 data live in the host folder mounted at `/config`. Keep that folder
and its mount path consistent. To inspect the current mapping:

```bash
sudo docker inspect mt5-native --format '{{json .Mounts}}'
```

Back up the folder while the container is stopped before making changes.

## Missing Wine files or failed first installation

A fresh ARM64/Hangover setup needs its own Wine prefix. Do not reuse a prefix
created by the earlier AMD64/QEMU container.

Look for the first actual download or Wine error in the logs. Some inherited
startup-script status messages are unconditional; a line saying that a
component was installed is not sufficient evidence that it works.

Avoid deleting a prefix that contains account settings or EA state. Back it up
and use a separate empty data folder for a clean installation test.

## A debugger has been found running in your system

This message was observed during the earlier AMD64/QEMU/Wine attempt. Killing
Wine processes, disabling Wine log output, and a relay-tracing test did not
resolve it on the recorded Pi. The later Hangover setup was reported working.

This does not establish a universal cause or guarantee that a later MT5 update
cannot show the same message. Capture your MT5 build, Wine version, and logs.
Changing `WINEDEBUG` changes diagnostic logging; it is not a general solution
for debugger detection.

## Audio, X11, or preloader warnings

The earlier logs included PulseAudio connection failures, Xinerama warnings,
and Wine preloader reservation warnings. Judge them together with the actual
desktop/application result. Do not assume every warning is fatal or harmless
on every host.

A blank desktop still needs investigation. Check startup progress, container
resource usage, and the first relevant application error.

## Python bridge does not work

The Pi confirmation covered MT5 and the browser desktop, not the optional
Python integration. Check whether internal port `8001` is listening:

```bash
sudo docker exec mt5-native sh -c 'ss -ltn | grep ":8001"'
sudo docker exec -u abc mt5-native wine python --version
sudo docker exec -u abc mt5-native python3 -m pip show mt5linux
```

The examples publish the RPC port only on `127.0.0.1` on the Docker host.
Another machine cannot connect to it directly. Use a controlled tunnel or
private-network arrangement if remote integration is needed.

The startup script pins `mt5linux==0.1.9`. Newer mt5linux releases have different
Python and command-line requirements; changing only that package can break
the inherited server command.

## Two accounts conflict or the Pi becomes slow

Each container needs a distinct name, host web/RPC ports, and host `/config`
folder. Use the supplied second file as a separate project or Portainer stack.

Check memory and CPU while both run:

```bash
sudo docker stats --no-stream mt5-native mt5-account2
free -h
```

The Pi 4 dual-instance workload is unverified. Start with a small number of
charts and indicators and assess responsiveness before adding heavier EAs or
strategy optimization.

## Source references

- [Upstream MetaTrader5 Docker project](https://github.com/gmag11/MetaTrader5-Docker).
- [ARM64 Hangover fork, pinned source](https://github.com/pmcenery/MetaTrader5-Docker-Image/tree/54893b7a7de005a9c1916c78c22dfd9efd1f64d3).
- [Hangover documentation](https://github.com/AndreRH/hangover).
- [Docker Compose variable interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/).
- [Portainer stack deployment](https://docs.portainer.io/user/docker/stacks/add).
- [MT5 startup and data modes](https://www.metatrader5.com/en/terminal/help/start_advanced/start).

