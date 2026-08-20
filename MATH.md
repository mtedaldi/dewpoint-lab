# DewPoint Lab — Physics & Math Reference

This document describes the physical model, formulas, numerical methods, and
sources used by DewPoint Lab. It is aimed at anyone who wants to check,
extend, or port the calculation engine.

All internal calculations use SI base units: temperature in kelvin (K),
pressure in pascal (Pa), absolute humidity in kg/m³, relative humidity as a
fraction (0–1). Conversion to display units happens only at input/output time
(see `UNITS` in `index.html`).

---

## 1. State model

The thermodynamic state of moist air at a given total pressure is fully
determined by two independent variables. The app treats six quantities as
interchangeable "faces" of that same state:

| Symbol | Quantity |
|---|---|
| T  | Air (dry-bulb) temperature |
| RH | Relative humidity |
| Td | Dew point temperature |
| e  | Actual (partial) vapor pressure |
| AH | Absolute humidity |
| Tw | Wet-bulb temperature |

Internally, every state is reduced to the canonical pair **(T, e)** —
temperature and actual vapor pressure — from which all other quantities are
derived (Section 3). The UI's "locked" variable and "last edited" variable
are simply the two independent inputs that get resolved into (T, e); see
Section 5 for how that resolution works for every possible pair.

Total atmospheric pressure is a separate **environmental parameter**, not a
seventh independent humidity variable — see Section 4. It affects only the
wet-bulb calculation; everything else in this document is pressure-independent
and unchanged by it.

---

## 2. Saturation vapor pressure `es(T)`

The saturation vapor pressure over a plane surface of liquid water or ice is
approximated with the **Magnus (August–Roche–Magnus) formula**, using the
coefficients recommended by the WMO *Guide to Meteorological Instruments and
Methods of Observation* (CIMO Guide, WMO-No. 8), which in turn are taken from
Sonntag (1990):

**Over liquid water (T ≥ 0 °C):**

```
es(T) = 6.112 · exp( 17.62 · T / (243.12 + T) )   [hPa], T in °C
```

**Over ice (T < 0 °C):**

```
es(T) = 6.112 · exp( 22.46 · T / (272.62 + T) )   [hPa], T in °C
```

The result is converted to pascal (×100) for internal use.

**Validity & accuracy:** this form is accurate to within roughly 0.1–0.4%
against the more rigorous (but much more complex) Goff–Gratch and
Hyland–Wexler formulations, over approximately −45 °C to +60 °C (water
branch) and down to about −65 °C (ice branch) — comfortably covering this
app's supported input range of −80 °C to +100 °C at the edges, where accuracy
degrades gracefully rather than failing.

**Sources:**
- World Meteorological Organization, *Guide to Meteorological Instruments and
  Methods of Observation* (CIMO Guide, WMO-No. 8, 2008), Annex 4.B.
- Sonntag, D. (1990). *Important New Values of the Physical Constants of
  1986, Vapour Pressure Formulations based on the ITS-90, and Psychrometer
  Formulae.* Zeitschrift für Meteorologie, 70(5), 340–344.
- For context on alternative coefficient sets (Alduchov & Eskridge 1996,
  Buck 1981, Goff–Gratch 1946): Vömel, H., *Saturation vapor pressure
  formulations*, NCAR/EOL reference notes.

### Inverse formula (dew point from vapor pressure)

Solving the Magnus formula for T given `es` is algebraically closed-form:

```
T = 243.12 · ln(e/6.112) / (17.62 − ln(e/6.112))   [water branch]
T = 272.62 · ln(e/6.112) / (22.46 − ln(e/6.112))   [ice branch]
```

The app computes the water-branch result first; if it comes out below 0 °C
(inconsistent with the water-branch assumption), it recomputes with the ice
coefficients. This closed-form inversion is what makes the dew point
calculation (and several of the "reverse" solves in Section 5) exact rather
than iterative.

---

## 3. Deriving all quantities from (T, e)

Given the canonical pair (T, e), the remaining four quantities are computed
as follows.

### 3.1 Relative humidity

```
RH = e / es(T)
```
the ratio of actual to saturation vapor pressure at the current temperature.

### 3.2 Absolute humidity

Absolute humidity is defined as mass of water vapor per volume of moist air,
derived from the ideal gas law applied to the water vapor component:

```
AH = e / (Rv · T)          [kg/m³], e in Pa, T in K
```

where `Rv = 461.5 J/(kg·K)` is the specific gas constant for water vapor
(`Rv = R / Mw`, with the universal gas constant R = 8.3145 J/(mol·K) and the
molar mass of water Mw = 18.015 g/mol).

### 3.3 Wet-bulb temperature

The wet-bulb temperature is found from the **psychrometric equation**
(Sprung's form, as used for ventilated/Assmann-type psychrometers):

```
es(Tw) − e = A · p · (T − Tw)
```

where `A` is the psychrometer constant and `p` the total atmospheric
pressure. The app uses `A = 6.62 × 10⁻⁴ K⁻¹`, the value derived for the
ventilated Assmann psychrometer.

This equation is transcendental in Tw (it appears both inside and outside
the exponential `es`), so it is solved **numerically by bisection** over the
bracket `[T − 90 K, T + 0.001 K]` (the small upper offset guarantees a sign
change in the bracket exactly at saturation, where the true root is Tw = T),
iterating until convergence (≈10⁻⁷ K). Bisection was chosen over
Newton–Raphson for robustness: it always converges given a valid bracket and
never diverges or overshoots, at the cost of a few more iterations — cheap
for a UI running at interactive speed.

At saturation (RH = 100%, e = es(T)), the equation reduces to
`es(Tw) = es(T)`, i.e. Tw = T, which the solver reproduces exactly (verified
in testing).

**Sources:**
- Sprung, A. (1888). Original formulation of the psychrometric equation.
- Sonntag, D., Scholz, G., & Schulze, K. (1989). *The Psychrometer Equation
  for the Assmann Aspiration Psychrometer for Use in Meteorological
  Practice.* WMO/TD No. 303, Report No. 35, World Meteorological
  Organization, Geneva. (Source of the A ≈ 6.62×10⁻⁴ K⁻¹ constant used here.)
- Wikipedia, *Psychrometric constant* — general derivation and typical
  values for ventilated vs. unventilated instruments.

### 3.4 Vapor pressure deficit (VPD)

```
VPD = es(T) − e
```
the gap between what the air could hold at saturation and what it actually
holds, at the current temperature.

---

## 4. Atmospheric pressure as an environmental parameter

Atmospheric pressure is **not** one of the six humidity variables and is
never treated as a third independent variable alongside the locked/last-input
pair. It is a separate environmental input, `p`, that only feeds into one
place in the whole model: the wet-bulb equation (Section 3.3). It has no
effect on `es`, `e`, `RH`, `Td`, or `AH` in this model (see the caveat in
Section 7 on higher-order pressure effects that are deliberately neglected).

The moist-air state itself is still fully described by the canonical pair
**(T, e)**, exactly as in Section 1 — adding pressure support did not change
that. Changing the pressure mode or value never touches `T` or `e`; it only
changes what `p` is fed into `solveWetBulb(T, e, p)` at render/derive time.
Concretely, switching pressure mode recomputes the derived values (chiefly
`Tw`) from the *existing* (T, e) — it never re-runs the two-variable solver
of Section 5. This falls directly out of the (T, e) single-source-of-truth
design: `Tw` is always a derived display value, never stored as ground
truth, so there is nothing to reconcile when `p` changes, even if `Tw`
happens to be one of the two currently "independent" fields the user is
looking at.

### 4.1 Pressure modes

The app offers three ways to obtain `p`:

- **Default** — the ICAO standard atmosphere value:
  ```
  P_STD = 101 325 Pa   (1013.25 hPa)
  ```
- **Manual** — the user enters `p` directly, in any of the app's supported
  pressure units (Pa, hPa, kPa, bar, mbar, mmHg, Torr, psi — the same unit
  table used for vapor pressure and VPD).
- **From altitude** — the user enters an altitude above sea level, `h`, in
  meters, and the app computes the *standard* pressure for that altitude
  (Section 4.2). This is explicitly a modeled estimate, not a measurement —
  see the note below.

### 4.2 Standard pressure from altitude

The standard pressure at a given altitude is computed with the **ICAO
Standard Atmosphere** / **U.S. Standard Atmosphere, 1976** troposphere
formula (valid up to ~11 km, which comfortably covers the app's supported
altitude range):

```
p(h) = P_STD · (1 − L·h / T0)^(g·M / (R·L))
```

with:

| Symbol | Meaning | Value |
|---|---|---|
| L  | temperature lapse rate | 0.0065 K/m |
| T0 | sea-level standard temperature | 288.15 K |
| g  | standard gravity | 9.80665 m/s² |
| M  | molar mass of dry air | 0.0289644 kg/mol |
| R  | universal gas constant | 8.31446 J/(mol·K) |

The exponent `g·M/(R·L)` evaluates to ≈ 5.25588, which the app uses as a
precomputed constant.

**Important distinction:** this is the *standard* pressure for that
altitude — a modeled reference value, not a live meteorological
measurement. Actual station pressure at a real location varies with weather
(day-to-day swings of several hPa to a couple dozen hPa are normal) and is
generally slightly different from the standard-atmosphere value for its
altitude. The UI makes this explicit next to the altitude input. Anyone who
knows their actual local station pressure should use "Manual" instead.

**Supported altitude range:** −450 m to +9000 m (roughly Dead Sea depression
to just above Mount Everest), chosen to stay within the formula's tropospheric
validity range with margin, and to reject obviously mistaken inputs.

**Source:**
- International Civil Aviation Organization, *Manual of the ICAO Standard
  Atmosphere*, Doc 7488.
- NOAA, NASA, USAF, *U.S. Standard Atmosphere, 1976* (NOAA-S/T 76-1562) —
  the troposphere layer of this model matches the ICAO standard atmosphere
  and is the commonly cited source for these exact constants.

### 4.3 Why only wet-bulb depends on pressure

Wet-bulb temperature depends on pressure because it is governed by the
psychrometric equation (Section 3.3), which balances the energy of
evaporative cooling against sensible heat transport — and that heat/mass
transport rate is itself pressure-dependent (denser air at higher pressure
transports heat more effectively per unit temperature difference, which
shows up as the `p` factor in `A · p`). Saturation vapor pressure `es(T)`,
actual vapor pressure `e`, dew point `Td`, relative humidity `RH`, and
absolute humidity `AH` are, in this model, purely functions of temperature
and the amount of water vapor present — no atmospheric-pressure term
appears in any of their defining equations (Sections 2 and 3.1–3.2, 3.4).
This is why Section 6 (validation) and the app's lock/last-input logic never
need to know about pressure at all outside of the wet-bulb path.

## 5. From any two independent variables to (T, e)

This is the core of the app's lock/last-input interaction model (see the app
spec, section 4). Given two independent quantities — the "locked" one and
the "last edited" one — the app must recover the canonical pair (T, e).

The trick: for any of the five non-temperature quantities `X ∈ {RH, Td, e,
AH, Tw}`, vapor pressure can be written as an explicit function of T for a
*fixed* value of X:

```
e(RH, T) = RH · es(T)
e(Td, T) = es(Td)                       — independent of T
e(e,  T) = e                            — independent of T (trivially)
e(AH, T) = AH · Rv · T
e(Tw, T) = es(Tw) − A · p · (T − Tw)
```

Given the two independent variables (varA, valA) and (varB, valB):

- **If one of them is T** — the other's `e(·, T)` formula above gives `e`
  directly. No search needed. (Covers T+RH, T+Td, T+e, T+AH, T+Tw.)
- **If neither is T, and both are T-independent** (i.e. both are Td or e) —
  this pair is degenerate: Td and e carry the *same* information and don't
  constrain T at all. The app keeps the previously known temperature
  unchanged in this case (documented in the app spec, §4.6) rather than
  guessing.
- **Otherwise** — solve `e(varA, T) = e(varB, T)` for T. This is generally
  transcendental (because `es(T)` is nonlinear), so it is solved numerically
  by bisection over T ∈ [193.15 K, 393.15 K] (−80 °C to +120 °C, a safety
  margin around the app's supported input range).

This approach means all 15 possible unordered pairs among the six variables
are handled by a single, generic solver rather than 15 hand-written special
cases — reducing both code size and the chance of an inconsistency between
cases. All 15 pairs were numerically tested against a known ground-truth
state (25 °C / 60% RH) and correctly recover T to within numerical tolerance;
see the project's test notes.

---

## 6. Validation & error handling

After deriving a candidate state, the app checks:

- `0 ≤ RH ≤ ~1.02` (small tolerance for floating-point/near-saturation
  edge cases; a hard violation — e.g. a requested dew point above the air
  temperature — is rejected rather than silently clamped)
- `e ≥ 0`
- T within the supported range (roughly 150–420 K)
- Tw resolves to a finite value

Separately, the atmospheric pressure input (Section 4) is validated on its
own, independent of the humidity-state validation above, since it can be
edited without touching T or e at all:

- manual pressure: must be finite and at least 1000 Pa (a generous lower
  bound — far below any realistic atmospheric value, just enough to catch
  stray zero/negative input)
- altitude: must be finite and within [−450 m, +9000 m] (Section 4.2)

Both reject with a translated error message rather than silently clamping or
falling back to the default, consistent with how humidity-field validation
works.

If the bisection solver in Section 5 finds no sign change in its search
bracket, it returns "no solution" rather than an extrapolated or clamped
guess, and the UI surfaces a translated error message instead of displaying
a number.

---

## 7. Known simplifications (v1)

- The psychrometer constant `A` is treated as a fixed value for a ventilated
  instrument; it is known to vary slightly with humidity and construction
  (see Sonntag et al. 1989 for the more complete formulation), which is not
  modeled here.
- Atmospheric pressure is treated as affecting only the wet-bulb calculation.
  Strictly, real moist air deviates slightly from an ideal mixture of dry
  air and water vapor, which introduces a small pressure-dependent
  "enhancement factor" (typically on the order of 0.1–0.5%) on `es` and,
  through it, on `RH`. This is smaller than the accuracy of the Magnus
  approximation itself (see Section 2), so it is deliberately neglected
  here, consistent with this app's chosen accuracy tier — it would only be
  worth modeling if the saturation-vapor-pressure formula were also
  upgraded to a higher-precision one (e.g. Hyland–Wexler).
- The "from altitude" pressure mode returns the *standard* pressure for
  that altitude, not real, weather-dependent station pressure. This is
  intentional (see Section 4.2) and is surfaced in the UI, not a
  limitation to fix.
- The Magnus approximation, while accurate for the supported range, is not
  the most precise formulation available (Goff–Gratch and Hyland–Wexler are
  more accurate but substantially more complex); this is a deliberate
  simplicity/accuracy trade-off appropriate for an educational/practical
  tool rather than a metrological reference instrument.

---

## 8. Reference list

1. World Meteorological Organization. *Guide to Meteorological Instruments
   and Methods of Observation* (CIMO Guide, WMO-No. 8), 2008 edition, Annex
   4.B.
2. Sonntag, D. (1990). Important New Values of the Physical Constants of
   1986, Vapour Pressure Formulations based on the ITS-90, and Psychrometer
   Formulae. *Zeitschrift für Meteorologie*, 70(5), 340–344.
3. Sonntag, D., Scholz, G., & Schulze, K. (1989). The Psychrometer Equation
   for the Assmann Aspiration Psychrometer for Use in Meteorological
   Practice. WMO/TD No. 303, Report No. 35. World Meteorological
   Organization, Geneva.
4. Alduchov, O. A., & Eskridge, R. E. (1996). Improved Magnus Form
   Approximation of Saturation Vapor Pressure. *Journal of Applied
   Meteorology*, 35(4), 601–609. (Consulted for context on alternative
   Magnus-form coefficient sets.)
5. Vömel, H. *Saturation vapor pressure formulations.* NCAR Earth
   Observing Laboratory reference notes.
6. Wikipedia contributors. *Psychrometric constant.*
7. International Civil Aviation Organization. *Manual of the ICAO Standard
   Atmosphere*, Doc 7488.
8. NOAA, NASA, U.S. Air Force (1976). *U.S. Standard Atmosphere, 1976.*
   NOAA-S/T 76-1562. (Source of the troposphere barometric formula and
   constants used in Section 4.2.)
