The basic file format for rule files is [YAML](https://yaml.org/spec/). The following describes the specific data structures in use.

# Top Level Elements

| Element | Purpose | Example |
| --- | --- | --- |
| name | The contest's human-readable name. | `name: CQ World Wide DX Contest CW` |
| identifier | The contest's Cabrillo identifier. You can find a list of identifiers for example in [WA7BNM's contest calendar](https://www.contestcalendar.com/cabnames.php). | `identifier: CQ-WW-CW` |
| official_rules | The URL of the contest's official rules description. | `official_rules: https://www.cqww.com/rules.htm` |
| upload_url | The URL for uploading the final contest log. | `upload_url: https://cqww.com/logcheck/` |
| upload_format | The accepted log file format, currently only `cabrillo` is supported. | `upload_format: cabrillo` |
| duration (optional) | The contest's duration, using [Go's string representation](https://pkg.go.dev/time#ParseDuration) for durations. | `duration: 48h` |
| [duration-constraints](#duration-constraints-and-breaks) (optional, beta) | The constraints regarding operation time. | see below |
| [breaks](#duration-constraints-and-breaks) (optional, beta) | The constraints regarding required breaks. | see below |
| [categories](#categories) (optional) | The contest's competition categories. | see below |
| overlays (optional) | An overlay defines an additional set of restrictions. Common overlays are `classic`, `tb_wires`, `rookie`, or `youth`, but you may use any arbitrary name in this enumeration. The selected overlay is usually put into Cabrillo's `CATEGORY-OVERLAY` field. | `overlays: [classic, tb_wires, rookie, youth]` |
| modes (optional) | The allowed operation modes. | `modes: [cw, ssb]` |
| bands (optional) | The allowed bands for contest operation. | `bands: [160m, 80m, 40m, 20m, 15m, 10m]` |
| [band_change_rules](#band-change-rules) (optional, beta) | The constraints regarding band changes. | see below |
| [properties](#properties) (optional) | The description of contest-specific properties, which are used as exchanged information, or are relevant for the score calculation. | see below |
| [exchange](#exchange) | The description of the exchanged information. | see below |
| [scoring](#scoring) | The rules for calculating the final score. | see below |
| [examples](#examples) (optional) | The example QSO data which may be used to validate the rules. | see below |

*Optional* fields may be omitted or left blank. The data structures used in fields that are marked as *beta* are still under development and subject to change in the future.

## Example: Basic Structure of a Rule File

```yaml
identifier: CQ-WW-CW
name: CQ World Wide DX Contest CW
official_rules: https://www.cqww.com/rules.htm
upload_url: https://cqww.com/logcheck/
upload_format: cabrillo
duration: 48h
duration-constraints:
  ...
breaks:
  ...
categories:
  ...
overlays: [tb_wires, rookie, classic, youth]
modes: [cw]
bands: [160m, 80m, 40m, 20m, 15m, 10m]
exchange:
  ...
scoring:
  ...
examples:
  ...
```

# Categories

| Name | Purpose/Values | Example |
| --- | --- | --- |
| name | The category's human-readable name. | `name: "SO-AB High"` |
| operator_mode (optional) | `single`: single operator<br>`multi`: multi-operator | `operator_mode: "single"` |
| tx (optional) | `one`: one transmitter<br>`two`: two transmitters<br>`multi`: multiple transmitters at the same location<br>`distributed`: multiple transmitters at different locations (see [CQ WPX](https://www.cqwpx.com/rules.htm)) | `tx: "one"` |
| power (optional) | `high`: high power class<br>`low`: low power class<br>`qrp`: qrp power class<br>The exact criteria depend on the contest. | `power: "high"` |
| band_count (optional, requires bands) | The number of allowed bands.<br>`all`: all defined bands are allowed<br>`<number>`: only &lt;number&gt; of the allowed bands may be used<br>`single`: only a single band may be used | `band_count: 3`<br>`bands: [160m, 80m, 40m, 20m, 15m, 10m]` |
| bands (optional) | Defines all bands that may be used in the category. Currently only shortwave contest bands are supported: `all`, `160m`, `80m`, `40m`, `20m`, `15m`, `10m`<br>`all` is a placeholder for all shortwave contest bands. | `bands: [all]` |
| modes | Defines the modes that may be used in the category. Possible values: `all`, `cw`, `ssb`, `fm`, `rtty`, `digital`<br>`all` is a placeholder for all modes. | `modes: [cw, ssb]` |
| assisted (optional) | Indicates if any assisting tools (clusters, cw skimmer, etc.) are allowed in the category. The exact details depend on the contest | `assisted: true` |
| overlay (optional) | The overlay for this category. The available overlays are defined at the top level. | `overlay: youth` |
| score_mode (optional) | Defines how the overall score is calculated:<br>`strict`: only the number of bands defined in `band_count` may be used. If more bands are used, the claimed score is zero.<br>`best`: Any band may be used, best bands according to `band_count` are counted for the overall score. (see [YOTA Contest](https://www.ham-yota.com/contest/))<br>`strict` is the default and may be omitted. | `score_mode: best` |
| duration (optional) | The maximum activity time in this category. | `duration: 6h` |

## Example Categories

*Single Operator, All Band, High Power* from [CQ WPX](https://www.cqwpx.com/rules.htm):
```yaml
categories:
- name SO-AB High
  operator_mode: single
  power: hight
  band_count: all
```

*Single Operator, Three Bands, Mixed Mode, "Open"* from [YOTA Contest](https://www.ham-yota.com/contest/)
```yaml
bands: [80m, 40m, 20m, 15m, 10m]
modes: [cw, ssb]
categories:
- name: SO-3B Mixed (open)
  operator_mode: single
  band_count: 3
  modes: [all]
  score_mode: best
```

*Single Operator, All Bands, Mixed Mode, "YOTA"* from [YOTA Contest](https://www.ham-yota.com/contest/)
```yaml
bands: [80m, 40m, 20m, 15m, 10m]
modes: [cw, ssb]
- name: SO-AB Mixed (YOTA)
  operator_mode: single
  band_count: all
  modes: [all]
  overlay: youth
```

*Single Operator, All Bands, Mixed Mode, "YOTA12H"* from [HA-DX Contest](https://ha-dx.com/en/contest-rules)
```yaml
categories
- name: YOUTH12H
  operator_mode: single
  overlay: youth
```

# Properties
- name
- label (optional)
- values: list of strings (optional, use either values or expression)
- expression: regular expression (optional, use either values or expression)
- source (optional)

# Exchange
- my_continent (optional)
- my_country (optional)
- their_continent (optional)
- their_country (optional)
- their_working_condition (optional)
- additional_weight
- fields: list of list of property names (optional)

# Scoring
- [qsos](#scoring-rules) (optional)
- qso_band_rule: once|once_per_band|once_per_band_and_mode (optional)
- [multis](#scoring-rules) (optional)
- multi_operation: multiply|add (optional)

# Scoring Rules
- my_continent (optional)
- my_country (optional)
- my_prefix (optional)
- my_working_condition (optional)
- their_continent (optional)
- their_country (optional)
- their_prefix (optional)
- their_working_condition (optional)
- bands: [all, 160m, 80m, 40m, 20m, 15m, 10m] (optional)
- property (optional)
- except: list of strings (optional)
- [property_constraints](#property-constraints) (optional)
- band_rule: once|once_per_band|once_per_band_and_mode (optional)
- additional_weight (optional)
- value (optional)

# Property Constraints
- name
- min (optional)
- max (optional)
- my_value (optional)
- their_value (optional)
- their_value_empty: true|false (optional)
- their_value_not_empty: true|false (optional)
- same: true|false (optional)
- other: true|false (optional)

# Examples
- [setup](#example-setup)
- [qsos](#example-qsos)
- [score](#example-score)

# Example Setup
- my_call (optional)
- my_contient: af|as|eu|na|sa|oc (optional)
- my_country (optional)
- grid_locator (optional)
- operators: list of strings (optional)
- operator_mode: single|multi (optional)
- overlay: classic|tb_wires|rookie|youth (optional)
- power: high|low|qrp (optional)
- bands: [all, 160m, 80m, 40m, 20m, 15m, 10m] (optional)
- modes: [all, cw, ssb, fm, rtty, digital] (optional)
- my_exchange: map[property]string

# Example QSOs
- their_call (optional)
- their_continent (optional)
- their_country (optional)
- time (optional)
- band: 160m|80m|40m|20m|15m|10m (optional)
- mode: cw|ssb|fm|rtty|digital (optional)
- their_exchange: list of strings
- [score](#example-qso-score)

# Example QSO Score
- points
- multis
- duplicate: true|false (optional)

# Example Score
- qsos
- points
- multis
- total

# Beta Sections
The data structures for the following sections are still under development and subject to change.

## Duration Constraints and Breaks
- operator_mode: single|multi
- overlay: classic|tb_wires|rookie|youth
- duration
- constraint_mode: total_time|active_time

## Band Change Rules
- operator_mode: single|multi (optional)
- overlay: classic|tb_wires|rookie|youth (optional)
- grace_period
- multiplier_exception: true|false (optional)

