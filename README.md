# budgie-weathershow-applet patches (1.8.0 / Ubuntu noble)

Reusable patches for budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble).

## Patches
1. 01-weathershow-bugfixes.patch
   - Adds null and node-type guards for OpenWeather JSON/network responses in WeatherShow.vala.
   - Adds bounds checking and erro fallback when indexing currimages in desktop_weather.vala.
2. 02-full-forecast-link.patch (optional)
   - Adds a clickable Full Forecast link in the popover opening [https://openweathermap.org/city/](https://openweathermap.org/city/)<citycode>.

## Apply
From inside budgie-extras-1.8.0/budgie-weathershow:
    patch -p1 < /path/to/01-weathershow-bugfixes.patch
    patch -p1 < /path/to/02-full-forecast-link.patch

## Build & Pin
    dch -v 1.8.0-1build3+1 --distribution noble "Apply weathershow patches"
    dpkg-buildpackage -us -uc -b
    sudo dpkg -i ../budgie-weathershow-applet_1.8.0-1build3+1_amd64.deb

Pin in /etc/apt/preferences.d/budgie-weathershow-applet:
    Package: budgie-weathershow-applet
    Pin: version 1.8.0-1build3+1
    Pin-Priority: 1001
