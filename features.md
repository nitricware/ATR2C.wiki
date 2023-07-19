ATR2C takes two [[input files]] and creates several [[export files]] automatically. These files contain:

- a zone for every locator (i.e. `OE3`) containing all analog repeater as channels
- a zone for every repeater (i.e. `OE1XUU`) containing all specified talk groups (see [[input files]]) as channels
- an analog address book containing all EchoLink codes for all repeaters in the [[input file|input files]]
- a scan list for every locator containing
  - all analog repeaters
  - all specified talk groups of the digital repeaters
- a list of talk groups

Those files are then merged with [[default|defaults files]] data provided by the user.

## Extras

ATR2C can also create a digital contact list containing all entries of the Radio ID database.

## Common features

- all strings are cleared from diacritics
- all strings are truncated to 16 characters