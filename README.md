# budgie-weathershow-applet patches (1.8.0 / Ubuntu 24.04)

Patches for budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble). Code edits, patch diffs, and documentation in this repository were drafted with AI assistance and verified locally.

**Note:** This repository is a work in progress. If you run into any issues, use the [Revert to Stock](#revert-to-stock) section below to return to the official Ubuntu package.

## Files
- 01-weathershow-bugfixes.patch: Null and node-type guards for OpenWeather JSON/network responses in WeatherShow.vala, plus bounds checking and error fallback for currimages in desktop_weather.vala.
- 02-city-state-forecast-link.patch: Uses WeatherShowFunctions.get_matches (stripping ", US") for the clickable bottom forecast link opening `https://openweathermap.org/city/<citycode>`, and sets the panel hover tooltip to the City, State.
- archive/02-full-forecast-link-v1.patch: Earlier iteration that added a static Full Forecast link. Kept for reference.

## Quick Install (Pre-built .deb)

For Ubuntu 24.04 (noble, amd64) users who do not want to build from source, download `budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb` from the [Releases](https://github.com/brotagen/budgie-weathershow-patches/releases/tag/v1.8.0-1build3%2B4) page. This build includes both `01-weathershow-bugfixes.patch` and `02-city-state-forecast-link.patch`.

1. **Install** (GUI via GDebi, or terminal):
   `sudo apt install ./budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb`
2. **Pin:** follow [Pinning (Prevent Updates)](#pinning-prevent-updates).
3. **Reload:** log out and back in, or run `nohup budgie-panel --replace >/dev/null 2>&1 &`.

## Apply from Source

Clone this repository and download the Ubuntu 24.04 source package (requires `deb-src` enabled in apt; on Ubuntu 24.04, check **Software & Updates** or add `deb-src` to `Types:` in `/etc/apt/sources.list.d/ubuntu.sources`, then run `sudo apt update`):

    git clone https://github.com/brotagen/budgie-weathershow-patches.git
    apt source budgie-extras
    cd budgie-extras-1.8.0

Apply either or both patches:

    patch -p1 < ../budgie-weathershow-patches/01-weathershow-bugfixes.patch
    patch -p1 < ../budgie-weathershow-patches/02-city-state-forecast-link.patch

## Build & Install

Install build dependencies (`dch` comes from `devscripts`):

    sudo apt install devscripts
    sudo apt build-dep budgie-extras

Version, build, and install:

    dch -v 1.8.0-1build3+4 --distribution noble "Apply weathershow patches"
    dpkg-buildpackage -us -uc -b
    sudo apt install ../budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb

Pin the package (see [Pinning (Prevent Updates)](#pinning-prevent-updates)), then reload the panel (or log out and back in):

    nohup budgie-panel --replace >/dev/null 2>&1 &

## Pinning (Prevent Updates)

Create the pin **file** `/etc/apt/preferences.d/budgie-weathershow-applet` (not a folder, and no file extension):

    sudo tee /etc/apt/preferences.d/budgie-weathershow-applet >/dev/null <<'EOF'
    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+4
    Pin-Priority: 1001
    EOF

Verify the pin is active:

    apt-cache policy budgie-weathershow-applet

Look for `1001` next to `1.8.0-1build3+4` (and `Candidate: 1.8.0-1build3+4`).

GUI / mouse alternative: Open `/etc/apt/preferences.d` with administrator permissions in your file manager (for example, `admin:///etc/apt/preferences.d` where supported), create a new text file named `budgie-weathershow-applet` (no extension), paste only these three lines, and save:

    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+4
    Pin-Priority: 1001

## Revert to Stock

Check for an active pin first (a priority `1001` pin blocks downgrades), then remove it before reverting:

    ls -la /etc/apt/preferences.d/budgie-weathershow-applet*
    sudo rm -f /etc/apt/preferences.d/budgie-weathershow-applet
    sudo apt update
    sudo apt install --allow-downgrades budgie-weathershow-applet=1.8.0-1build3
    nohup budgie-panel --replace >/dev/null 2>&1 &

## Upstream & References

These patches apply against `budgie-extras` 1.8.0-1build3 (Ubuntu 24.04 `noble`), originally maintained by Ubuntu Budgie under the GPL-3.0 license:

- Upstream repository: https://github.com/UbuntuBudgie/budgie-extras
- Ubuntu 24.04 source package: https://launchpad.net/ubuntu/noble/+source/budgie-extras

### Attribution
- `01-weathershow-bugfixes.patch` (Backport): I did not discover these bugs. This patch backports null-checking, JSON node-type guards, and `currimages` bounds checks from newer upstream `budgie-extras` releases to 1.8.0.
- `02-city-state-forecast-link.patch` (Optional / Personal Preference): A custom UI tweak adding a clickable City, State forecast link and matching panel hover tooltip. Not an upstream bugfix.
