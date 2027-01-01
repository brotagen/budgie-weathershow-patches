# Changelog

All patches and documentation in this repository were drafted with AI assistance and verified locally against budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble).

## Patch Revisions

### v2 (current)
- Renamed 02-full-forecast-link.patch to patches/02-city-state-forecast-link.patch to match behavior: removes the separate header label, displays City, State on the bottom forecast link, and sets the panel hover tooltip to the city name only.
- Normalized patches/01-json-and-bounds-guards.patch headers so both active patches apply with -p1 from budgie-extras-1.8.0/.
- Removed the temporary comment header from patch 01.
- Moved the earlier label-only link patch to archive/02-full-forecast-link-v1.patch.

### v1
- Added 01-weathershow-bugfixes.patch (OpenWeather JSON/network guards and currimages bounds checks).
- Added 02-full-forecast-link.patch (static Full Forecast link in the popover).

## Local Package Builds
- 1.8.0-1build3+1 to 1.8.0-1build3+3: Intermediate local rebuilds while resolving valac ambiguity and testing header vs. bottom link layouts.
- 1.8.0-1build3+4: Current installed build matching patches/01 and patches/02.
