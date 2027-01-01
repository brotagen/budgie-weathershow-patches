# budgie-weathershow-applet patches (1.8.0 / Ubuntu 24.04)

Patches for budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble). Code edits, patch diffs, and documentation in this repository were drafted with AI assistance and verified locally.

## Files
- 01-weathershow-bugfixes.patch: Null and node-type guards for OpenWeather JSON/network responses in WeatherShow.vala, plus bounds checking and error fallback for currimages in desktop_weather.vala.
- 02-city-state-forecast-link.patch: Uses WeatherShowFunctions.get_matches (stripping ", US") for the clickable bottom forecast link opening https://openweathermap.org/city/<citycode>, and sets the panel hover tooltip to the City, State.
- archive/02-full-forecast-link-v1.patch: Earlier iteration that added a static Full Forecast link. Kept for reference.

## Apply
From inside budgie-extras-1.8.0/:

    patch -p1 < /path/to/budgie-weathershow-patches/01-weathershow-bugfixes.patch
    patch -p1 < /path/to/budgie-weathershow-patches/02-city-state-forecast-link.patch

## Build & Pin

    dch -v 1.8.0-1build3+4 --distribution noble "Apply weathershow patches"
    dpkg-buildpackage -us -uc -b
    sudo dpkg -i ../budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb

Pin in /etc/apt/preferences.d/budgie-weathershow-applet:

    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+4
    Pin-Priority: 1001

## Upstream & References

These patches apply against `budgie-extras` 1.8.0-1build3 (Ubuntu 24.04 `noble`), originally maintained by Ubuntu Budgie under the GPL-3.0 license:

- Upstream repository: https://github.com/UbuntuBudgie/budgie-extras
- Ubuntu 24.04 source package: https://launchpad.net/ubuntu/noble/+source/budgie-extras

### Attribution
- `01-weathershow-bugfixes.patch` (Backport): I did not discover these bugs. This patch backports null-checking, JSON node-type guards, and `currimages` bounds checks from newer upstream `budgie-extras` releases to 1.8.0.
- `02-city-state-forecast-link.patch` (Optional / Personal Preference): A custom UI tweak adding a clickable City, State forecast link and matching panel hover tooltip. Not an upstream bugfix.
