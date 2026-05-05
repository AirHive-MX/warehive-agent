# WareHive Print Agent — Releases

This repository hosts the **download binaries** for the WareHive Print
Agent. The agent itself is a small daemon that lets the
[WareHive WMS](https://warehouse.airhivemx.com) talk to USB or LAN
Zebra printers on an operator's machine.

**Source code lives in the private [`AirHive-MX/warehive`](https://github.com/AirHive-MX/warehive) repository.** This public repo only exists to serve binary releases without exposing the
private source.

## Download the latest agent

Pick the build for your operating system from the
[**latest release**](https://github.com/AirHive-MX/warehive-agent/releases/latest):

| OS                       | File                                             |
| ------------------------ | ------------------------------------------------ |
| Linux x64                | `warehive-print-agent-linux-x64`                 |
| macOS Apple Silicon (M-series) | `warehive-print-agent-macos-arm64`         |
| macOS Intel              | `warehive-print-agent-macos-x64`                 |
| Windows x64              | `warehive-print-agent-win-x64.exe`               |

## Install

```bash
# Linux / macOS
chmod +x warehive-print-agent-*
./warehive-print-agent-* --install

# Windows (cmd.exe / PowerShell)
warehive-print-agent-win-x64.exe --install
```

After `--install` the agent runs in the background and starts
automatically when you log in.

To remove it: same binary with `--uninstall`.

## Why this exists

A web page running at `https://warehouse.airhivemx.com` cannot
directly open TCP sockets to a Zebra printer (browsers don't allow
raw sockets), and our cloud backend cannot reach printers on a
customer LAN. The agent bridges that gap: the web app posts ZPL
to `http://localhost:9100/write` and the agent forwards it to the
printer via USB or TCP.

Loopback HTTP (`127.0.0.1`) means no certificate, no `https://`
warnings, no `mkcert`. CORS is locked to the WareHive production
origin by default.

## Security notes

- Listens only on `127.0.0.1` — never reachable from another machine.
- LAN forwarding restricted to RFC1918 IPs and ports `9100` / `6101`.
- Builds are currently unsigned — Windows SmartScreen and macOS
  Gatekeeper will warn on first run. Adding code signing is on the
  roadmap.

## Contact

[`AirHive-MX/warehive` issue tracker](https://github.com/AirHive-MX/warehive/issues) (private — open from the WareHive team).
