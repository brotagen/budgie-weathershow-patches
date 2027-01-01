# budgie-weathershow-applet patches (1.8.0 / Ubuntu noble)

Patches for budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble). Code edits, patch diffs, and documentation in this repository were generated with AI assistance.

## Patches
1. 01-weathershow-bugfixes.patch
  - Adds null and node-type guards for OpenWeather JSON/network responses in WeatherShow.vala.
  - Adds bounds checking and error fallback when indexing currimages in desktop_weather.vala.
2. 02-full-forecast-link.patch (optional, v2)
  - Uses WeatherShowFunctions.get_matches (stripping ", US") for the bottom link label opening https://openweathermap.org/city/<citycode>.
  - Sets the panel hover tooltip to the city name without temperature.
  - Prior v1 snapshot: history/02-full-forecast-link.v1-label-only.patch

## Apply
From inside budgie-extras-1.8.0:
    patch -d budgie-weathershow -p1 < /path/to/01-weathershow-bugfixes.patch
    patch -p1 < /path/to/02-full-forecast-link.patch

## Build & Pin
    dch -v 1.8.0-1build3+4 --distribution noble "Apply weathershow patches"
    dpkg-buildpackage -us -uc -b
    sudo dpkg -i ../budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb

Pin in /etc/apt/preferences.d/budgie-weathershow-applet:
    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+4
    Pin-Priority: 1001
