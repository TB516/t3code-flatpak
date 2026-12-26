# T3 Code Flatpak

An unofficial Flatpak package for [T3 Code](https://github.com/pingdotgg/t3code)
on x86_64 Linux.

## Install

[Install T3 Code](https://t3code.thomasberrios.com/com.t3tools.t3code.flatpakref)
with your software store. Accept the prompt to add the T3 Code repository so
the app receives updates and stays available to reinstall after uninstalling.

To install system-wide from a terminal:

```sh
flatpak install --system https://t3code.thomasberrios.com/com.t3tools.t3code.flatpakref
```

Launch T3 Code from your app menu. Updates are available through your software
store or `flatpak update --system`.

If you installed the previous `io.github.TB516.T3Code` package, uninstall it
and install this package using the link above. Flatpak treats the new ID as a
separate app, so it does not move the previous app's settings or history from
`~/.var/app/io.github.TB516.T3Code/`.

## Host integration

The Electron desktop runs inside Flatpak and starts its matching server on the
host directly from the installed package, without copying the bundled runtime.
Agents, terminals, Git, and project processes use the normal host environment.
Telemetry settings (`T3CODE_TELEMETRY_ENABLED`, `T3CODE_TELEMETRY_TIER`, and
`DO_NOT_TRACK`) in your shell config apply to the app as well as its server.
T3 Code's settings, history, and cache stay in
`~/.var/app/com.t3tools.t3code/`.

The app has access to your files, the same as an editor installed without
Flatpak. Files you pick or drop and custom frontend build folders work at their
usual paths.

Remote environments use the host's OpenSSH client, configuration, and agent.

Preview tab downloads save to your Downloads folder. Preview pages that ask
for your camera go through your desktop's camera permission prompt, which needs
PipeWire and a desktop portal with camera support. On KDE, T3 Code can store
its secrets in KWallet. Keep running in tray uses the desktop's system tray
(`StatusNotifierWatcher`), and low-power mode detection reads the host's power
profile. With Network access on, Settings shows the host's Tailscale HTTPS
address. A managed policy at `/etc/t3code/policy.json` applies to both the app
and its host server.

For local builds, see [Building](docs/building.md). Maintainers can find update
and release instructions in [Publishing](docs/publishing.md).
