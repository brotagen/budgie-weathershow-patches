# Changelog

All patches and documentation in this repository were drafted with AI assistance and verified locally against budgie-extras 1.8.0-1build3 on Ubuntu 24.04 (noble).

## Patch Revisions

### v2 (current)
- Replaced the static Full Forecast link label with the resolved City, State name and set the panel hover tooltip to the city name only (02-city-state-forecast-link.patch).
- Normalized 01-weathershow-bugfixes.patch headers so both patches apply with -p1 from budgie-extras-1.8.0/.
- Archived the earlier static Full Forecast link patch at archive/02-full-forecast-link-v1.patch.

### v1
- Added 01-weathershow-bugfixes.patch (OpenWeather JSON/network guards and currimages bounds checks).
- Added 02-full-forecast-link.patch (static Full Forecast link in the popover).

## Local Package Builds
- 1.8.0-1build3+1 to 1.8.0-1build3+3: Intermediate local rebuilds while resolving valac ambiguity and testing header vs. bottom link layouts.
- 1.8.0-1build3+4: Current installed build matching 01-weathershow-bugfixes.patch and 02-city-state-forecast-link.patch.
