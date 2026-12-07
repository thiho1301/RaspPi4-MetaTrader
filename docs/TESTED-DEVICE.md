# Raspberry Pi 4 test record

## Confirmed system

| Field | Recorded value |
|---|---|
| Board | Raspberry Pi 4 Model B Rev 1.4 |
| OS | Raspbian GNU/Linux 11 (Bullseye) |
| `uname -m` | `aarch64` |
| `dpkg --print-architecture` | `armhf` |
| Kernel/userland combination | 64-bit kernel, 32-bit userland |
| Kernel page size | Bootstrap requires and checks 4096 bytes |
| Container platform | `linux/arm64` |
| Configured Hangover package | 11.16 for Debian 12 ARM64 |
| Desktop access | KasmVNC through the browser |
| First success report | 6 December 2026 |

The container is Debian Bookworm regardless of the Bullseye host userland.
The container uses the host kernel, so kernel architecture and page size remain
host requirements.

RAM capacity, precise kernel and Docker versions, MT5 terminal build, and
resource measurements were not captured.

## What was observed

The earlier AMD64 image under QEMU encountered an initial execution-format
error, exit code 159, Wine startup failures, and an MT5 debugger-detected dialog.
The switch to an ARM64 container with Hangover and a fresh Wine prefix was
followed by the user's confirmation that MT5 worked well.

This is a user-reported functional launch result. There is no published
benchmark or automated runtime test for the Pi.

| Capability | Status |
|---|---|
| Original Hangover stack starts MT5 | User confirmed |
| Browser desktop access | User confirmed |
| Fresh deployment of the sanitized public templates | Not independently confirmed |
| Login and trading through a specific broker | Not documented |
| Two simultaneously active accounts | Configuration supplied; unverified |
| Python/RPC integration | Unverified |
| EA execution and restart recovery | Unverified |
| Strategy Tester and optimization | Unverified |
| Continuous operation over days/weeks | Unverified |
| Other Raspberry Pi or ARM boards | Unverified |

The public examples preserve the working bootstrap commands. They replace
embedded credentials with variables, allow ports/data folders to be configured,
and restrict the optional published RPC port to localhost by default.

## Capture a new test report

Run these on the host and record the relevant output:

```bash
cat /proc/device-tree/model
uname -m
uname -r
cat /etc/os-release
dpkg --print-architecture
getconf PAGESIZE
sudo docker version
sudo docker compose version
free -h
sudo docker stats --no-stream mt5-native
```

Record the terminal version from **Help → About** in MT5. Record the runtime:

```bash
sudo docker exec -u abc mt5-native wine --version
sudo docker logs --tail 100 mt5-native
```

Describe whether MT5 opens, which optional features were exercised, the number
of charts/EAs, elapsed runtime, and any failures. Remove credentials, account
identifiers, balances, and other private data from logs or screenshots before
sharing.

