# rBiometeo (development version)

* `wbgt_outdoor()` (`wbgt_sun` in `biometeo.js`): arguments were passed in the wrong order to
  `tglob_sphere` and `natural_wetbulb`, so the globe temperature never exceeded air temperature + 0.8 degC.
  **WBGT in the sun is now higher** (e.g. 30.1 instead of 28.2 degC at 32 degC, 50%, 1 m/s, 850 W/m2).
* `wbgt_outdoor()`: `solar` and `zenith` were never passed to JavaScript (error, or values left by a
  previous call).
* `wbgt_outdoor()`: vector input returns all values (only the first before) and scalar inputs are recycled.
* Documentation of `wbgt_outdoor()`, `tglob_sphere()` and `wetbulb()`: `zenith` is in radians, not degrees
  (the calculation has always used radians).
* `tglob_sphere()`: no more NaN with strong wind and no sun.

# rBiometeo 0.4.2 (2026-11-23)

* `C2F()`, `F2C()` and therefore `heat_index()`: no more rounding to integer degrees (Math.round with a
  second argument rounds to an integer in JavaScript).
* `mrt_solar_proj()`: the atmospheric emissivity was computed with degC and percent instead of K and a
  fraction (results were infinite or meaningless); default values for `alb_sfc` (0.3), `fdir` (0.8) and
  `emis_sfc` (0.97), with the albedo used as a single value like the other parameters.

# rBiometeo 0.4.1 (2026-11-23)

* Updated author e-mail addresses to the `@cnr.it` domain (Alfonso Crisci, Marco Morabito) and added
  the e-mail address of Alessandro Messeri.

# rBiometeo 0.4 (2026-11-23)

## Licence

* The package and `inst/js/biometeo.js` are now released under the GNU GPL (>= 3), with the agreement of
  all authors (Alfonso Crisci, Marco Morabito, Alessandro Messeri). Third-party code in `biometeo.js`:
  pnorm/qnorm (S. Dorai-Raj, GPL >= 2), PET_Hoppe (PALM-4U / DWD, GPL >= 3), PET_Walther and SET_ASHRAE
  (pythermalcomfort, MIT).

## New functions

* `PET_Hoppe()`, `PET_Walther()`, `SET_ASHRAE()`, `ET_Missenard()`, `CET()`, `perceived_temperature()`.
* Classes and Italian/English labels: `net_class()`, `net_class_text()`, `utci_class_text()`,
  `utci_class7_text()`, `windchill_class_text()`, `sharlau_class()`, `humidex_class()`,
  `humidex_class_text()`, `heatindex_class()`, `heatindex_class_text()`, `pet_class()`, `pet_class_text()`,
  `pmv_class()`, `pmv_class_text()`, `discomfort_index_class()`, `discomfort_index_class_text()`,
  `thi_class()`, `thi_class_text()`, `thom_class()`, `thom_class_text()`, `thi_kibler_class()`,
  `thi_kibler_class_text()`, `heat_risk_text()`.

## Changed results

* `THI()`: now Thom's discomfort index in the Giles et al. (1990) form, in degC. The previous formula
  decreased with humidity. For cattle use `THI_kibler()`.
* `mdi_index()`: coefficients of Moran et al. (1998), 0.75 Tw + 0.38 Ta.
* `frostime()`: wind in m/s is converted to km/h as required by the equation (shorter frostbite times).
* `mrt_globe()`: convection coefficient as the larger of forced and natural convection (ISO 7726);
  `diam` is in meters (default 0.05, 0.15 for `mrt_thorsson()`).
* `windchill_cla()`: classes on the rounded wind chill, as in the ECCC table.
* `utci_class()`, `utci_class7()`: NA (instead of the hottest class) when UTCI is out of range.
* `sharlau_index_state()`: the "Unpleasant" class is now assigned; new `lang` argument.
* `perceived_temperature`, `spvol`, `rad_direct_tilted`, `heatindex` (RH < 13 percent), `reducewind`,
  `ta_comfort`, `wbdt`, `clomax_7730`/`clomin_7730` defaults: bugs fixed in the JavaScript library.

## Fixed R wrappers (they stopped with an error)

* `HSI_index()`, `PVS()`, `knots2fts()`, `knots2ms()`, `RT()` (now calls `recovery_time`), `dayname_IT()`,
  `radtheoricR()`, `radtodeg()`, `viscosity()`, `wbgt_stull()`, `wetbulb()`, `wetbulb_stull()`,
  `hi_index()` and `twetbulb_j()` (functions restored in `biometeo.js`).

## Removed

* `pierceSET` (JavaScript only): replaced by `SET_ASHRAE()`.
