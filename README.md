# budgie-weathershow-applet patches (1.8.0 / Ubuntu 24.04)

Patches for budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble). Code edits, patch diffs, and documentation in this repository were drafted with AI assistance and verified locally.

## Layout
- patches/01-json-and-bounds-guards.patch: Null and node-type guards for OpenWeather JSON/network responses in WeatherShow.vala, plus bounds checking and error fallback for currimages in desktop_weather.vala.
- patches/02-city-state-forecast-link.patch: Replaces the static Full Forecast link label with the resolved City, State name (via WeatherShowFunctions.get_matches, stripping ", US") opening https://openweathermap.org/city/<citycode>, and sets the panel hover tooltip to the city name only.
- archive/02-full-forecast-link-v1.patch: Earlier iteration that added a static Full Forecast link. Kept for reference.

## Apply
From inside budgie-extras-1.8.0/:

    patch -p1 < /path/to/budgie-weathershow-patches/patches/01-json-and-bounds-guards.patch
    patch -p1 < /path/to/budgie-weathershow-patches/patches/02-city-state-forecast-link.patch

## Build & Pin

    dch -v 1.8.0-1build3+4 --distribution noble "Apply weathershow patches"
    dpkg-buildpackage -us -uc -b
    sudo dpkg -i ../budgie-weathershow-applet_1.8.0-1build3+4_amd64.deb

Pin in /etc/apt/preferences.d/budgie-weathershow-applet:

    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+4
    Pin-Priority: 1001
