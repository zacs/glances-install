# Glances install (Ubuntu + macOS)

Run Glances in **web mode** so Home Assistant (or a browser) can reach it at `http://<host>:61208/`.

## What you get
- Ubuntu: a `systemd` service that auto-starts at boot and restarts on failure.
- macOS: LaunchAgent (user) or LaunchDaemon (system) plists that keep Glances running persistently.

## Prereqs
- Home network allows TCP 61208 (adjustable).
- Home Assistant will use the **Glances** integration and the host IP/port.

## One-liner installer
On either Ubuntu or macOS, run:

```bash
# Using curl
bash -c "$(curl -fsSL https://raw.githubusercontent.com/zacs/glances-install/main/scripts/install_glances.sh)" -- \
  --bind 0.0.0.0 --port 61208 --interval 10 --disable-plugins docker,raid,amps,ip,smart

# Or if you cloned the repo
./scripts/install_glances.sh --bind 0.0.0.0 --port 61208 --interval 10 --disable-plugins docker,raid,amps,ip,smart
````

Flags: `--bind`, `--port`, `--interval`, `--disable-plugins`, `--system` (macOS daemon), `--uninstall`.

### Verify (macOS)

```bash
curl http://<IP_ADDRESS>:61208/api/3/all | head
```

## Home Assistant hookup

1. **Settings → Devices & Services → Add Integration → Glances**
2. Host: the machine's IP; Port: `61208`
3. Done. Sensors will populate (CPU, memory, disk, network, etc.).

## Tuning (both OSes)

* **Refresh interval**: add `--time 10` (default 3s) to reduce CPU load.
* **Disable heavy plugins**: `--disable-plugin docker,raid,amps,ip,smart`.
* **Bind address**: `-B 0.0.0.0` to listen on all interfaces (LAN). Use a reverse proxy or firewall for access control.
* **Port**: change with `-p 61208`.

## Troubleshooting

* **Service active but no web UI** → ensure `-w` (web mode), not `-s` (server mode), and not bound to `127.0.0.1` if you want LAN access.
* **Port closed** → firewall or `-B` binding.
* **Wrong binary path** → `which glances` then update the service/plist.
* **macOS not starting at boot** → use LaunchDaemon variant (system), not LaunchAgent (user).
