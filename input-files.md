There are 2 required input files. Both are provided as examples in the `example-defaults.zip` with every release.

- `repeater.csv`
- `talkgroup.csv`

Those files have specific column names and delimiters.

- Decimal delimiter is `.`
- column delimiter is `,`

**Remark: This version is created specifically for ÖVSV repeater list. Future versions could include file handlers for other official lists.**

## `repeater.csv`

This file is used to create zones, channels, an analog address book and scan lists.

Below is an example for the `repeater.csv` file. Any input `repeater.csv`-file must have exactly the same column names as the example file.

These headers (column names) are identical with the column names of the [repeater XLSX list](https://repeater.oevsv.at/static/lists_raw_data.xlsx) from the [ÖVSV repeater page](https://www.oevsv.at/funkbetrieb/amateurfunkfrequenzen/ukw-referat/maps/).

Download the repeater XLSX list, convert it to csv and use it as `repeater.csv`.

| band | ch | ch_new | uid | type_of_station | frequency_tx | frequency_rx | callsign | antenna_heigth | site_name | sysop | url | hardware | mmdvm | solar_power | battery_power | status | fm | fm_wakeup | ctcss_tx | ctcss_rx | echolink | echolink_id | digital_id | dmr | cc | ipsc2 | brandmeister | network_registered | c4fm | c4fm_groups | dstar | dstar_rpt1 | dstar_rpt2 | tetra | other_mode | other_mode_name | comment | created_at | city | longitude | latitude | sea_level | locator_short | locator_long | geo_prefix | bev_gid | geom | name_address | gkz | bkz | kg | pg | bl |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 70cm | R64 | RU680 | 2118 | repeater_voice | 438.5 | 430.9 | OE5XKL |  | Krippenstein | OE5VFM |  |  | 1 |  |  | active |  |  |  |  |  |  | 232504 | 1 | 1 | 1 | 1 | 1 |  |  | 1 | B | G |  |  |  |  | 16/10/21 14:40 | Obertraun | 13.69208 | 47.524287 | 2106 | JN67UM | JN67UM35BT18VW63XL07 | OE5 | 7284 | 0101000020110F000004BF9D5FE3413741C7D0DAB9CAFE5641 | Oberösterreichischer Amateurfunkverband OAFV 4831 Obertraun Krippenstein | 40712 | 407 | Obertraun | Obertraun | Oberösterreich |
| 2m | R0 | RV48 | 2119 | repeater_voice | 145.6 | 145 | OE5XLL |  | Lichtenberg | OE5RNL |  |  |  |  |  | active | 1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Coupling 70cm | 16/10/21 14:40 | Linz | 14.25445 | 48.38515 | 927 | JN78DJ | JN78DJ02MK84DP83JO54 | OE5 | 7346 | 0101000020110F0000FAE8931D6E363841F51A11BC888A5741 | Österreichischer Versuchssenderverband Ortsstel 4040 Lichtenberg Giselawarte | 41614 | 416 | Lichtenberg | Lichtenberg | Oberösterreich |
| 2m | R1 | RV50 | 2030 | repeater_voice | 145.625 | 145.025 | OE1XFW |  | Laaerberg Turm | OE3NSC |  |  |  |  | 1 | active | 1 |  |  |  | 1 | 3302 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Coupling 70cm | 16/10/21 14:40 | Wien | 16.396717 | 48.157173 | 252 | JN88ED | JN88ED77OR53KD79VN62 | OE1 | 4375 | 0101000020110F00005A30E72FFAD93B41DC6D1AB14C655741 | LANDESVERBAND WIEN IM ÖSTERREICHISCH 1100 Wien Fischhofg 2 / Verbundturm | 90001 | 900 | Oberlaa Stadt | Wien | Wien |

Only some of the columns are actually used and expect data in a specific format. Again data comes with the repeater XLSX list is already in the correct format.

- band
- type_of_station
- frequency_tx
- frequency_rx
- callsign
- site_name
- status
- fm
- ctcss_tx
- ctcss_rx
- echolink
- echolink_id
- digital_id
- dmr
- cc
- ipsc2
- brandmeister
- c4fm
- dstar
- tetra

## `talkgroups.csv`

This file is used to create channels.

Use the `talkgroups.csv` from `example-defaults.zip` to create a file tailored to your needs.

Any input `talkgroups.csv`-file must have exactly the same column names as the example file.

All of the columns are used and expect data in a specific format as shown in the example below.

| Radio ID | Name | Call Type | Call Alert | CreateChannel | AddToList | Network | TimeSlot | AddToScanList |
|---|---|---|---|---|---|---|---|---| 
| 1 | TG1 WW | Group Call | None | TRUE | TRUE | I2 | 1 | TRUE |
| 2 | TG2 EU | Group Call | None | TRUE | TRUE | I2 | 1 | FALSE |
| 9 | TG9 lokal | Group Call | None | TRUE | TRUE | I2 | 2 | TRUE |
| 91 | TG91 WW BM | Group Call | None | TRUE | TRUE | BM | 1 | FALSE |
| 920 | TG920 DACH BM | Group Call | None | TRUE | TRUE | BM | 1 | FALSE |
| 400 | TG400 UA trennen | Group Call | None | FALSE | TRUE | I2 | 1 | FALSE |

Those columns have the following effect:

- `Radio ID`: DMR ID of the talk group (i.e. `91` for Brandmeister World Wide)
- `Name`: Display name of the talk group
- `Call Type`: Group Call or Private Call
- `Call Alert`: None
- `CreateChannel`: Should a channel be created with this talk group if the repeater is part of the talk group's network? (`TRUE` or `FALSE`)
- `AddToList`: Should the talk group be in the list of talk groups on the device in the menu? (`TRUE` or `FALSE`)
- `Network`: Which network is this talk group from? (`BM` for Brandmeister or `I2` for IPSC2)
- `TimeSlot`: Which time slot is this talk group on? (`1` or `2`)
- `AddToScanList`: ATR2C creates a scan list for every locator (i.e. `OE3`). Should the channel that's created for this talk group be part of the locator's scan list? (`TRUE` or `FALSE`)

**Caution:** If there are talkgroups mentioned in [[defaults-file|defaults files]] `/defaults/AnyTone AT-D878UVII Plus/Channel.csv`, then those talkgroups must be present in `/input/talkgroups.csv`. The Program creates a talk group name that consists of the rows `{Network}-{Radio ID}-{Name}`.

i.e. "I2-9-LOKAL" in `/defaults/Channel.csv` requires this line in `/input/talkgroups.csv`:

`9,LOKAL,Group Call,None,TRUE,TRUE,I2,2,TRUE`