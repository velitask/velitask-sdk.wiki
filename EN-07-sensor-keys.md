[Русский](RU-07-sensor-keys)

# Sensor quantity keys

## Why

Every measured quantity has one key that already contains the unit of measurement: `heart_rate_bpm`, `wheel_speed_kmh`, `geo_alt_m`. From the key, a `.tmg` file, the API, and any future input understand the sensor type, the atom field, and the conversion of the unit to the storage unit. A third-party developer looks at one table (the "All keys" section) instead of guessing names.

The keys follow the column scheme of the TMG format, so old `.tmg` files stay valid: the 21 TMG columns enter the canon as they are, together with their former synonym names.

## Key format

A key has the form `<group>[_<field>]_<unit>[:<channel>]`. A key is composed only of words from the three closed tables on this page: groups, fields, and units.

| Part | What it means | Where it comes from | Example |
|---|---|---|---|
| group | the physical sensor or source of the quantity | the "Groups" table | `geo`, `wheel`, `electric`, `pressure` |
| field | the quantity within the group | the "Group fields" table | `lat`, `speed`, `voltage` |
| unit | the unit of measurement of the quantity | the "Units" table, only those allowed for the field | `deg`, `kmh`, `v` |
| channel | an instance of a sensor of the same type, optional | set by the data source | `:motor`, `:battery` |

Rules R1–R10:

1. **R1. Key format:** `<group>[_<field>]_<unit>[:<channel>]`.
2. **R2. The field may be omitted if the unit unambiguously identifies the quantity within the group.** Examples: `cadence_rpm`, `pressure_pa`, `wheel_rpm`. In the "Group fields" table such a field is written as "—". Omitting it is not required: in `wheel_speed_kmh` the field is written, although `kmh` is also unambiguous for a wheel.
3. **R3. Groups, fields, and units are closed vocabularies** (the tables below). A key with a word not from the tables is not allowed. A new word appears only by editing a table.
4. **R4. A dimensionless quantity is written without a unit:** `orient_w`, `gps_dop`, `gps_fix`.
5. **R5. Characters.** Only lowercase Latin letters, digits, and `_`. The first character is a letter. No double `__`. A group or field word may consist of several parts joined by `_` (`balance_right`). A channel is Latin letters, digits, `_`.
6. **R6. A channel** is separated by `:` and does not change the base name of the key. The channel `geo` is reserved for computed sensors. The pedal legs are the channels `left` and `right`. Whether a channel may be set is indicated in the field tables and in the "Channels" section.
7. **R7. A key is matched as a whole.** A program that receives data does not parse the key into group, field, and unit: it separates the channel by `:` and looks the remainder up in the list of keys. Therefore multi-word words (`heart_rate_bpm`, `pedal_smoothness_combined_pct`) do not create ambiguity. The tables exist so that a key is composed unambiguously.
8. **R8. Synonyms exist only for the old TMG columns.** They are read-only and may not follow the format (`ga_angleX`, `cadenc_rpm`, `time`). New keys have no synonyms.
9. **R9. An integer or fractional value** is specified for the field (the "Group fields" table) and in the key row (the "All keys" table), not in the key name.
10. **R10. Only a measured quantity has a key.** Computed sensors and calculated fields have no key.

The following have no keys:

- computed sensors: slope (`slope`), g-force (`gforce`), distance and speed from geo with the channel `geo`, laps from geo;
- calculated and service fields of atoms: `elevationFull`, `zoom`, `distanceSlope`, `slopeType`, `slopePercent`, `eleUp`, `eleDown`, `charLength`, all `*Delta`;
- subtitles (`subtitle`): this is the text of a `.srt` file, not sensor telemetry.

`electric_power_w` stays: it is a TMG column, and the "voltage × current" calculation is performed only if power is not supplied.

## Groups

| No. | Group | What it is | Sensor types | Source |
|---|---|---|---|---|
| G1 | `time` | row time (not a sensor) | — | TMG |
| G2 | `geo` | coordinates and altitude from GPS | `geo`, `elevation` | TMG |
| G3 | `wheel` | wheel sensor | `speed`, `distance`, `wheel` | TMG |
| G4 | `cadence` | cadence sensor | `cadenc` | TMG |
| G5 | `pressure` | barometer | `pressure` | TMG |
| G6 | `temperature` | thermometer | `temperature` | TMG |
| G7 | `tilt` | tilt | `tilt` | TMG |
| G8 | `electric` | electric circuit | `electric` | TMG |
| G9 | `heart` | heart rate monitor | `heart` | new |
| G10 | `cycling` | cyclist power meter | `cyclingpower` | new |
| G11 | `pedal` | pedals: balance, effectiveness, smoothness, dynamics | `powerbalance`, `pedalefficiency`, `pedalsmoothness`, `pedaldynamics` | new |
| G12 | `gears` | gears | `gears` | new |
| G13 | `grade` | slope reported by the device | `grade` | new |
| G14 | `accel` | accelerometer | `accel` | new |
| G15 | `gyro` | gyroscope | `gyro` | new |
| G16 | `orient` | orientation, quaternion | `orient` | new |
| G17 | `attitude` | orientation angles | `attitude` | new |
| G18 | `gps` | GPS reception quality | `gpsquality` | new |
| G19 | `lap` | lap | `lap` | new |

The computed types `slope` and `gforce`, and `subtitle`, have no groups.

## Group fields

A field number is the group number and the field number within it: `F2.3` is the third field of group G2. "—" means the field is omitted (R2). The "Keys" column is what results from the group, field, and unit.

**G1 `time`** — no channel is set.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F1.1 | `raw` | row time, UTC | `ms`, `sec` | `ms` is an integer, `sec` is fractional | `time_raw_ms`, `time_raw_sec` |

**G2 `geo`** — no channel is set in TMG; in the API, for altitude.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F2.1 | `lat` | latitude | `deg` | fractional | `geo_lat_deg` |
| F2.2 | `lon` | longitude | `deg` | fractional | `geo_lon_deg` |
| F2.3 | `alt` | altitude above sea level | `m` | fractional | `geo_alt_m` |

**G3 `wheel`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F3.1 | `speed` | speed from the wheel | `kmh` | fractional | `wheel_speed_kmh` |
| F3.2 | `distance` | cumulative distance | `m` | fractional | `wheel_distance_m` |
| F3.3 | `counter` | cumulative wheel revolutions | `count` | integer | `wheel_counter_count` |
| F3.4 | — | wheel rotation rate | `rpm` | fractional | `wheel_rpm` |

**G4 `cadence`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F4.1 | `counter` | cumulative pedal revolutions | `count` | integer | `cadence_counter_count` |
| F4.2 | — | cadence | `rpm` | fractional | `cadence_rpm` |

**G5 `pressure`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F5.1 | — | atmospheric pressure | `pa`, `hpa`, `mbar`, `mmhg` | `pa` is an integer, the others are fractional | `pressure_pa`, `pressure_hpa`, `pressure_mbar`, `pressure_mmhg` |

**G6 `temperature`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F6.1 | — | temperature | `c` | fractional | `temperature_c` |

**G7 `tilt`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F7.1 | `x` | tilt around the X axis | `deg` | fractional | `tilt_x_deg` |
| F7.2 | `y` | tilt around the Y axis | `deg` | fractional | `tilt_y_deg` |

**G8 `electric`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F8.1 | `voltage` | voltage | `v` | fractional | `electric_voltage_v` |
| F8.2 | `current` | current | `a` | fractional | `electric_current_a` |
| F8.3 | `power` | circuit power | `w` | fractional | `electric_power_w` |

**G9 `heart`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F9.1 | `rate` | heart rate | `bpm` | integer | `heart_rate_bpm` |

**G10 `cycling`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F10.1 | `power` | cyclist power | `w` | integer | `cycling_power_w` |

**G11 `pedal`** — a channel is allowed; for the fields of one leg, the channels are `left` / `right`.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F11.1 | `balance_right` | share of power from the right leg | `pct` | fractional | `pedal_balance_right_pct` |
| F11.2 | `effectiveness` | force effectiveness of one leg | `pct` | fractional | `pedal_effectiveness_pct` |
| F11.3 | `smoothness` | pedaling smoothness of one leg | `pct` | fractional | `pedal_smoothness_pct` |
| F11.4 | `smoothness_combined` | combined pedaling smoothness | `pct` | fractional | `pedal_smoothness_combined_pct` |
| F11.5 | `pco` | platform center offset (PCO) of one leg | `mm` | integer | `pedal_pco_mm` |
| F11.6 | `phase_start` | start of the power phase of one leg | `deg` | fractional | `pedal_phase_start_deg` |
| F11.7 | `phase_end` | end of the power phase of one leg | `deg` | fractional | `pedal_phase_end_deg` |
| F11.8 | `peak_start` | start of the power peak of one leg | `deg` | fractional | `pedal_peak_start_deg` |
| F11.9 | `peak_end` | end of the power peak of one leg | `deg` | fractional | `pedal_peak_end_deg` |

**G12 `gears`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F12.1 | `front` | front chainring: number or tooth count | `num`, `teeth` | integer | `gears_front_num`, `gears_front_teeth` |
| F12.2 | `rear` | rear sprocket: number or tooth count | `num`, `teeth` | integer | `gears_rear_num`, `gears_rear_teeth` |

**G13 `grade`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F13.1 | — | slope reported by the device | `pct` | fractional | `grade_pct` |

**G14 `accel`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F14.1 | `x` | acceleration along the X axis | `ms2` | fractional | `accel_x_ms2` |
| F14.2 | `y` | acceleration along the Y axis | `ms2` | fractional | `accel_y_ms2` |
| F14.3 | `z` | acceleration along the Z axis | `ms2` | fractional | `accel_z_ms2` |

**G15 `gyro`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F15.1 | `x` | angular velocity around the X axis | `dps` | fractional | `gyro_x_dps` |
| F15.2 | `y` | angular velocity around the Y axis | `dps` | fractional | `gyro_y_dps` |
| F15.3 | `z` | angular velocity around the Z axis | `dps` | fractional | `gyro_z_dps` |

**G16 `orient`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F16.1 | `w` | quaternion component W | dimensionless | fractional | `orient_w` |
| F16.2 | `x` | quaternion component X | dimensionless | fractional | `orient_x` |
| F16.3 | `y` | quaternion component Y | dimensionless | fractional | `orient_y` |
| F16.4 | `z` | quaternion component Z | dimensionless | fractional | `orient_z` |

**G17 `attitude`** — a channel is allowed.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F17.1 | `yaw` | yaw | `deg` | fractional | `attitude_yaw_deg` |
| F17.2 | `pitch` | pitch | `deg` | fractional | `attitude_pitch_deg` |
| F17.3 | `roll` | roll | `deg` | fractional | `attitude_roll_deg` |

**G18 `gps`** — no channel is set.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F18.1 | `accuracy` | position accuracy | `m` | fractional | `gps_accuracy_m` |
| F18.2 | `dop` | geometric dilution of precision (DOP) | dimensionless | fractional | `gps_dop` |
| F18.3 | `fix` | fix type: 2 is 2D, 3 is 3D | dimensionless (code) | integer | `gps_fix` |
| F18.4 | `satellites` | number of satellites | `count` | integer | `gps_satellites_count` |

**G19 `lap`** — no channel is set.

| No. | Field | What it measures | Units | Value | Keys |
|---|---|---|---|---|---|
| F19.1 | — | lap number | `num` | integer | `lap_num` |

## Units

The conversion to the storage unit of the atom depends on the field, not on the unit, so it is given in the "All keys" table.

| No. | Designation | Unit | Where it applies | Source |
|---|---|---|---|---|
| U1 | `ms` | milliseconds | `time` | TMG |
| U2 | `sec` | seconds | `time` | TMG |
| U3 | `deg` | degrees | `geo`, `tilt`, `pedal`, `attitude` | TMG |
| U4 | `m` | meters | `geo`, `wheel`, `gps` | TMG |
| U5 | `kmh` | km/h | `wheel` | TMG |
| U6 | `rpm` | rpm | `wheel`, `cadence` | TMG |
| U7 | `count` | count, integer | `wheel`, `cadence`, `gps` | TMG |
| U8 | `pa` | pascals | `pressure` | TMG |
| U9 | `hpa` | hectopascals | `pressure` | TMG |
| U10 | `mbar` | millibars | `pressure` | TMG |
| U11 | `mmhg` | mmHg | `pressure` | TMG |
| U12 | `c` | °C | `temperature` | TMG |
| U13 | `v` | volts | `electric` | TMG |
| U14 | `a` | amperes | `electric` | TMG |
| U15 | `w` | watts | `electric`, `cycling` | TMG |
| U16 | `bpm` | beats per minute | `heart` | new; FIT, BLE — bpm |
| U17 | `pct` | percent | `pedal`, `grade` | new; FIT — % |
| U18 | `mm` | millimeters | `pedal` | new; FIT `pco` — mm |
| U19 | `ms2` | m/s² | `accel` | new, ⚖: Android m/s²; iOS, FIT g |
| U20 | `dps` | degrees per second | `gyro` | new, ⚖: FIT °/s; Android, iOS rad/s |
| U21 | `num` | ordinal number, integer | `gears`, `lap` | new; FIT `*_gear_num` |
| U22 | `teeth` | tooth count, integer | `gears` | new; FIT `front_gear`, `rear_gear` |

Dimensionless fields (`orient`, `gps_dop`, `gps_fix`) are written without a unit (R4) and are not included in the table.

The ⚖ mark means that device standards differ, and the unit of the key is chosen from the same family as the storage unit of the atom or the TMG column: then the conversion reduces to a multiplier.

## All keys

Legend: **TMG** — a column of the TMG format, taken as is; **new** — a key composed by the rules above; **⚖** — standards differ, the unit is chosen by the storage unit. The "Key unit → atom" column shows what the atom records the value as.

The two reference columns are for a developer whose data is already in the SenML or FIT standard. The application has no SenML or UCUM support: the only keys are the keys of this page.

- **SenML/UCUM unit** — the unit designation from the IANA "SenML Units" registry: [https://www.iana.org/assignments/senml/senml.xhtml](https://www.iana.org/assignments/senml/senml.xhtml) (RFC 8428, extended by RFC 8798). The designation is given only if it exists in the registry; otherwise "not in the registry" is shown. Notes on the registry: "deg" is marked there as not recommended for new implementations; "%" in the registry is an absolute fraction 0..1, not percent 0..100, so there is no designation for percent in the registry; "1/min" is the registry unit for revolutions and events per minute ("rpm").
- **FIT field** — a field of the FIT (Garmin) profile from device parsing; "—" means no mapping is given.

| No. | Key | Synonyms | Sensor type | Atom field | Key unit → atom | Channel | SenML/UCUM unit | FIT field | Basis |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `time_raw_ms` | — | row time | `timeRaw` | ms UTC | — | not in the registry | — | TMG |
| 2 | `time_raw_sec` | `time` | row time | `timeRaw` | s UTC (fractional) → ms | — | `s` | — | TMG |
| 3 | `geo_lat_deg` | `geo_latitude` | `geo` | `lat` | degrees | no | `lat` | — | TMG |
| 4 | `geo_lon_deg` | `geo_longitude` | `geo` | `lon` | degrees | no | `lon` | — | TMG |
| 5 | `geo_alt_m` | `geo_altitude` | `elevation` | `elevation` | m → mm × 1000 | no in TMG; yes in the API | `m` | — | TMG |
| 6 | `wheel_speed_kmh` | `wheel_speed` | `speed` | `speed` | km/h → × 1000 | yes | not in the registry | — | TMG |
| 7 | `wheel_distance_m` | `wheel_distance` | `distance` | `distance` | m (cumulative) → mm × 1000 | yes | `m` | — | TMG |
| 8 | `wheel_rpm` | — | `wheel` | `rpm` | rpm | yes | `1/min` | — | TMG |
| 9 | `wheel_counter_count` | `wheel_counter` | `wheel` | `counter` | revolutions, integer | yes | `count` | — | TMG |
| 10 | `cadence_rpm` | `cadenc_rpm` | `cadenc` | `rpm` | rpm | yes | `1/min` | — | TMG |
| 11 | `cadence_counter_count` | `cadenc_counter` | `cadenc` | `counter` | revolutions, integer | yes | `count` | — | TMG |
| 12 | `pressure_pa` | `meteo_pressure` | `pressure` | `pressure` | Pa, integer | yes | `Pa` | — | TMG |
| 13 | `pressure_hpa` | — | `pressure` | `pressure` | hPa → Pa × 100 | yes | not in the registry | — | TMG |
| 14 | `pressure_mbar` | — | `pressure` | `pressure` | mbar → Pa × 100 | yes | not in the registry | — | TMG |
| 15 | `pressure_mmhg` | — | `pressure` | `pressure` | mmHg → Pa × 133.322387415 | yes | not in the registry | — | TMG |
| 16 | `temperature_c` | `meteo_temperature` | `temperature` | `temperature` | °C | yes | `Cel` | — | TMG |
| 17 | `tilt_x_deg` | `ga_angleX` | `tilt` | `tiltX` | degrees | yes | `deg` | — | TMG |
| 18 | `tilt_y_deg` | `ga_angleY` | `tilt` | `tiltY` | degrees | yes | `deg` | — | TMG |
| 19 | `electric_voltage_v` | `watt_voltage` | `electric` | `voltage` | V | yes | `V` | — | TMG |
| 20 | `electric_current_a` | `watt_amperage` | `electric` | `current` | A | yes | `A` | — | TMG |
| 21 | `electric_power_w` | — | `electric` | `power` | W | yes | `W` | — | TMG |
| 22 | `heart_rate_bpm` | — | `heart` | `hr` | bpm, integer | yes | `beat/min` | `heart_rate` | new; FIT `heart_rate` bpm, BLE 0x2A37 bpm |
| 23 | `cycling_power_w` | — | `cyclingpower` | `power` | W, integer | yes | `W` | `power` | new; FIT `power` W, BLE 0x2A63 W. The prefix `cycling_` is to avoid confusion with `electric_power_w` |
| 24 | `pedal_balance_right_pct` | — | `powerbalance` | `rightPercent` | % of the right leg | yes | not in the registry | — | new; the atom stores the right-leg share; FIT and BLE — %, the side is in the flags |
| 25 | `pedal_effectiveness_pct` | — | `pedalefficiency` | `effectivenessPercent` | % | `left` / `right` | not in the registry | `left_torque_effectiveness`, `right_torque_effectiveness` | new; FIT `left_/right_torque_effectiveness` % |
| 26 | `pedal_smoothness_pct` | — | `pedalefficiency` | `smoothnessPercent` | % | `left` / `right` | not in the registry | `left_pedal_smoothness`, `right_pedal_smoothness` | new; FIT `left_/right_pedal_smoothness` % |
| 27 | `pedal_smoothness_combined_pct` | — | `pedalsmoothness` | `smoothnessPercent` | % | yes | not in the registry | `combined_pedal_smoothness` | new; FIT `combined_pedal_smoothness` % |
| 28 | `pedal_pco_mm` | — | `pedaldynamics` | `pcoMm` | mm, integer | `left` / `right` | not in the registry | `left_pco`, `right_pco` | new; FIT `left_/right_pco` mm |
| 29 | `pedal_phase_start_deg` | — | `pedaldynamics` | `phaseStartDeg` | degrees | `left` / `right` | `deg` | `left_power_phase[0]` | new; FIT `left_power_phase[0]` degrees |
| 30 | `pedal_phase_end_deg` | — | `pedaldynamics` | `phaseEndDeg` | degrees | `left` / `right` | `deg` | `left_power_phase[1]` | new; FIT `left_power_phase[1]` |
| 31 | `pedal_peak_start_deg` | — | `pedaldynamics` | `peakStartDeg` | degrees | `left` / `right` | `deg` | `left_power_phase_peak[0]` | new; FIT `left_power_phase_peak[0]` |
| 32 | `pedal_peak_end_deg` | — | `pedaldynamics` | `peakEndDeg` | degrees | `left` / `right` | `deg` | `left_power_phase_peak[1]` | new; FIT `left_power_phase_peak[1]` |
| 33 | `gears_front_num` | — | `gears` | `frontGearNum` | number, integer | yes | not in the registry | `front_gear_num` | new; FIT `front_gear_num` |
| 34 | `gears_front_teeth` | — | `gears` | `frontGear` | teeth, integer | yes | not in the registry | `front_gear` | new; FIT `front_gear` (tooth count) |
| 35 | `gears_rear_num` | — | `gears` | `rearGearNum` | number, integer | yes | not in the registry | `rear_gear_num` | new; FIT `rear_gear_num` |
| 36 | `gears_rear_teeth` | — | `gears` | `rearGear` | teeth, integer | yes | not in the registry | `rear_gear` | new; FIT `rear_gear` |
| 37 | `grade_pct` | — | `grade` | `gradePercent` | % | yes | not in the registry | `grade` | new; FIT `grade` % |
| 38 | `accel_x_ms2` | — | `accel` | `x` | m/s² → mm/s² × 1000 | yes | `m/s2` | — | new ⚖: Android m/s²; iOS, FIT g; the atom is in mm/s² |
| 39 | `accel_y_ms2` | — | `accel` | `y` | same | yes | `m/s2` | — | same |
| 40 | `accel_z_ms2` | — | `accel` | `z` | same | yes | `m/s2` | — | same |
| 41 | `gyro_x_dps` | — | `gyro` | `x` | °/s | yes | not in the registry | — | new ⚖: FIT °/s; Android, iOS rad/s; the atom is in °/s |
| 42 | `gyro_y_dps` | — | `gyro` | `y` | °/s | yes | not in the registry | — | same |
| 43 | `gyro_z_dps` | — | `gyro` | `z` | °/s | yes | not in the registry | — | same |
| 44 | `orient_w` | — | `orient` | `w` | dimensionless | yes | not in the registry | — | new; components by name, independent of the Android/iOS order |
| 45 | `orient_x` | — | `orient` | `x` | dimensionless | yes | not in the registry | — | same |
| 46 | `orient_y` | — | `orient` | `y` | dimensionless | yes | not in the registry | — | same |
| 47 | `orient_z` | — | `orient` | `z` | dimensionless | yes | not in the registry | — | same |
| 48 | `attitude_yaw_deg` | — | `attitude` | `yaw` | degrees | yes | `deg` | — | new ⚖: iOS, FIT radians; Android and TMG `tilt_*_deg` — degrees; the atom is in degrees |
| 49 | `attitude_pitch_deg` | — | `attitude` | `pitch` | degrees | yes | `deg` | — | same |
| 50 | `attitude_roll_deg` | — | `attitude` | `roll` | degrees | yes | `deg` | — | same |
| 51 | `gps_accuracy_m` | — | `gpsquality` | `accuracy` | m → mm × 1000 | no | `m` | `gps_accuracy` | new; FIT `gps_accuracy` m, Android `getAccuracy` m |
| 52 | `gps_dop` | — | `gpsquality` | `dop` | dimensionless → × 100 | no | not in the registry | — | new; NMEA HDOP |
| 53 | `gps_fix` | — | `gpsquality` | `fix` | code 2 (2D) / 3 (3D) | no | not in the registry | — | new; NMEA GSA |
| 54 | `gps_satellites_count` | — | `gpsquality` | `satellites` | pieces, integer | no | `count` | — | new; NMEA GGA |
| 55 | `lap_num` | — | `lap` | `lapIndex` | lap number, integer | no | not in the registry | `lap` message (message index) | new; FIT `lap` (message index) |

The synonym `meteo_pressure` (row 12) is read as `pressure_pa`: integer, pascals.

## Channels

The suffix `:name` after a key separates sensors of the same type: `electric_voltage_v:motor`, `electric_voltage_v:battery`. A channel does not change the base name of the key; a program separates it at the first `:` and looks the remainder up in the table of keys.

- **The channel `geo` is reserved** for computed sensors (distance and speed from geo, laps from geo). It is not set for measured quantities.
- **The pedal legs** are the channels `left` and `right`. They are carried by the keys marked `left` / `right` in the table: `pedal_effectiveness_pct`, `pedal_smoothness_pct`, `pedal_pco_mm`, `pedal_phase_start_deg`, `pedal_phase_end_deg`, `pedal_peak_start_deg`, `pedal_peak_end_deg`.
- **No channel is set** for the group `time`, for the keys `geo_lat_deg` and `geo_lon_deg`, for the group `gps` (`gps_accuracy_m`, `gps_dop`, `gps_fix`, `gps_satellites_count`), and for `lap_num`.
- **`geo_alt_m`:** in a TMG file the channel is ignored; in the API a channel is allowed for altitude.
- **All other keys** allow a channel (the "Channel" column says "yes").

## A new sensor

A new sensor type or a new measured atom field gets a key by the format of this page: the key is composed from the group, field, and unit tables (R1–R10). If the needed group, field, or unit word is not in the table, it is added to the table with a basis. The key is added to this page and to the SDK key constants reference in the same change as the sensor. Inputs take the key only from the reference.

## In code

The key reference is two SDK classes:

- `com.velitask.sdk.SensorKey` — constants of all keys: `https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/<version>/javadoc/com/velitask/sdk/SensorKey.html`
- `com.velitask.sdk.data.SensorKeys` — the table "key → sensor type, atom field, multiplier, integer, channel", the synonyms of the old TMG columns, parsing a column name with a channel: `https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/<version>/javadoc/com/velitask/sdk/data/SensorKeys.html`

Substitute `<version>` with the number of the SDK release that contains these classes.
