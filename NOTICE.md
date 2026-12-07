# Attribution and third-party software

This repository adapts the deployment approach documented by
[gmag11/MetaTrader5-Docker](https://github.com/gmag11/MetaTrader5-Docker)
and the ARM64 Hangover work in
[pmcenery/MetaTrader5-Docker-Image](https://github.com/pmcenery/MetaTrader5-Docker-Image/tree/arm64-wine-hangover).

The upstream MIT license and its copyright notice are retained in
[LICENSE.md](LICENSE.md).

## Pinned runtime inputs

| Input | Reference |
|---|---|
| MT5 startup script and desktop defaults | `pmcenery/MetaTrader5-Docker-Image` commit `54893b7a7de005a9c1916c78c22dfd9efd1f64d3` |
| Hangover release | `hangover-11.16` |
| Hangover Debian 12 ARM64 archive | `hangover_11.16_debian12_bookworm_arm64.tar` |
| Archive SHA-256 | `dd7373202a168b7200cc36627a25b588511f3783756c2661bf4c022be8380aa8` |
| Base image tag | `ghcr.io/linuxserver/baseimage-kasmvnc:debianbookworm` |

The base-image tag is mutable. MT5 updates itself, and some Python dependencies
are resolved during installation. This configuration is therefore not a fully
reproducible binary image.

The Compose files download the pinned startup files at container bootstrap.
They do not vendor those source files or redistribute the Hangover archive.

## Projects used

- [MetaTrader 5](https://www.metatrader5.com/) by MetaQuotes.
- [Hangover](https://github.com/AndreRH/hangover) and [Wine](https://www.winehq.org/).
- [FEX](https://github.com/FEX-Emu/FEX) and [Box64](https://github.com/ptitSeb/box64).
- [LinuxServer KasmVNC base image](https://github.com/linuxserver/docker-baseimage-kasmvnc).
- [KasmVNC](https://github.com/kasmtech/KasmVNC).
- [mt5linux](https://github.com/lucas-campagna/mt5linux).
- [Python](https://www.python.org/).

The repository license applies to its configuration and documentation.
Dependencies remain subject to their respective licenses. MetaTrader 5 is
proprietary software; this repository does not relicense it or provide an
official ARM64 build.

This is an independent community deployment project. It does not imply
endorsement by MetaQuotes, Raspberry Pi, LinuxServer, or the upstream authors.

