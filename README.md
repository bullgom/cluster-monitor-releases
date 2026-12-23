# Cluster Monitor

A small always-on-top panel for Windows, Linux and macOS that lists your SSH
hosts with their CPU, RAM and GPU load.

It reads the hosts from `~/.ssh/config` and connects with your normal `ssh`, so
there is nothing to install on them. Linux, macOS and Windows hosts all work;
NVIDIA GPUs are read with `nvidia-smi`. The computer it runs on is listed too.

## Install

Download the file for your system from the
[latest release](https://github.com/bullgom/cluster-monitor-releases/releases/latest).

**Ubuntu 22.04 or newer** (`amd64` for PCs, `arm64` for ARM machines):

```sh
sudo apt install ./cluster-monitor-*-linux-amd64.deb
```

Then start *Cluster Monitor* from the applications list. On other
distributions, unpack the `.tar.gz` and run `cluster-monitor`. In a Wayland
session the panel runs through XWayland, because Wayland itself does not let a
program place its window or keep it on top.

**macOS 11 or newer**: unzip and move *Cluster Monitor* to Applications. The
app is not notarized by Apple, so macOS blocks the first start: open
System Settings > Privacy & Security and choose *Open Anyway*. It has no Dock
icon; look for it in the menu bar.

**Windows 10 or 11**: run the `.exe`. It is not signed, so SmartScreen may ask
first: *More info* > *Run anyway*.

SSH has to work without a password prompt, with a key or an agent; the app can
set the key up for you (see below).

## Use

- Hover over a host for details; drag a host to reorder the list.
- Drag the top of the panel to move it.
- **+** adds a host to `~/.ssh/config`; **×** on a hovered host removes it.
- Give the host's password when adding it and the app sets up key login for you:
  it logs in once, puts this computer's public key on the host (making a key
  first if there is none) and forgets the password. For a host already listed,
  enter its name and password in the same form.
- Right-click for *Always on top*, start at login, *Hide to tray* and *Quit*.
- On Windows the hosts also sit on the taskbar, left of the clock: a big ring per
  host (CPU outside, RAM inside) and a small ring per GPU (load outside, memory
  inside). Hover a host for details, click to show or hide the panel, drag to
  slide the strip along the taskbar. *Show on taskbar* in the right-click menu
  turns it off.
- **×** at the top right hides the panel; the app keeps running in the tray.
- The tray icon shows and hides the panel. So does starting the app again if
  your desktop shows no tray icons.

```
cluster-monitor                     run the widget
cluster-monitor --enable-startup    start at login
cluster-monitor --disable-startup   stop starting at login
cluster-monitor --once [HOST...]    print one snapshot and exit
cluster-monitor --licenses          print the licences
```

Settings and the log are in `%APPDATA%\cluster-monitor` (Windows),
`~/.config/cluster-monitor` (Linux) or
`~/Library/Application Support/cluster-monitor` (macOS).

## License

Free to use under the [MIT License](LICENSE). The software comes "as is", without
warranty, and the author is not liable for any damage from using it. The licences
of the libraries it is built with are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
