# DewPoint Lab

*Explore the physics of moist air.*

An interactive humidity explorer, delivered as a single self-contained HTML
file — no install, no server, no internet connection needed. Just open
`index.html`, or visit it live at
[mtedaldi.github.io/dewpoint-lab](https://mtedaldi.github.io/dewpoint-lab/).

## Features

- Six physical quantities treated as interchangeable, mutually linked
  variables: temperature, relative humidity, dew point, vapor pressure,
  absolute humidity, wet-bulb temperature
- Lock/last-input interaction model: one variable is locked, the last one
  you edited becomes the second independent variable — everything else
  updates live
- Physically consistent calculations (Magnus approximation for saturation
  vapor pressure, numerical wet-bulb solve via the psychrometric equation —
  see [`MATH.md`](MATH.md) for the full derivation and sources)
- Detail values: saturation vapor pressure, vapor pressure deficit (VPD)
- Dew point comfort assessment, with a slightly humorous edge
  ("complaining permitted")
- Condensation risk check against a given surface temperature
- Explorer slider for any parameter
- Chart: dew point vs. relative humidity at the current temperature (plain
  Canvas, no library)
- Multilingual: German, French, Italian, English, with automatic language
  detection
- Freely selectable units (temperature: °C/°F/K/°R, pressure:
  Pa/hPa/kPa/bar/mbar/mmHg/Torr/psi, absolute humidity: g/m³/kg/m³), plus
  Metric/SI/Imperial presets
- Dark mode (follows system preference, manually switchable)
- Last state saved to `localStorage`, but the app works fine without it too
- State shareable via URL parameters (`?T=20&RH=60`) and the Web Share API
- Basic keyboard operability and screen-reader labels

**Not included in this version (v1):** the second, optional psychrometric
overview chart (spec section 13.2) — intentionally left out for now, and can
be added later without touching the calculation engine.

## Physics & math

See [`MATH.md`](MATH.md) for the full derivation of every formula used,
including sources (WMO CIMO Guide, Sonntag 1990, Sonntag/Scholz/Schulze
1989), the numerical methods (bisection for the wet-bulb and generic
two-variable solves), and known simplifications.

The core formulas were tested in isolation against the reference values from
the specification (e.g. 20 °C / 50% RH → dew point ≈ 9.3 °C; 100% RH → dew
point = wet-bulb = air temperature), and all 15 possible variable-pair
combinations of the lock solver were verified to correctly recover a known
ground-truth temperature.

## Transparency note on how this was built

This application was built largely with the help of Claude (Anthropic),
based on a detailed technical specification. The core calculations
(saturation vapor pressure, lock solver, wet-bulb solve) were tested in
isolation; a full manual review — in particular of edge cases,
accessibility, and translations — has not yet been carried out. Feedback and
corrections are welcome.

## License

Not yet specified — to be added by the repository owner.
