No defaults files are required but if they exist they are merged with the created [[export files]].

They must have the exact same structure as the [[export files]] but must not have a header row.

Those defaults files are:

- `Channels.csv`
- `Zone.csv`
- `TalkGroups.csv
- `ScanList.csv`
- `DigitalContactList.csv`

**Caution:** If there are talkgroups mentioned in `/defaults/AnyTone AT-D878UVII Plus/Channel.csv`, then those talkgroups must be present in [[input-file|input files]] `/input/talkgroups.csv`. The Program creates a talk group name that consists of the rows `{Network}-{Radio ID}-{Name}`.