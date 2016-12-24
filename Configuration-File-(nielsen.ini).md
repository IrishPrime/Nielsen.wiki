While Nielsen can have all of its options provided on the command line and has
some reasonable defaults, a configuration file is much simpler.

# File Locations
- `/etc/xdg/nielsen/nielsen.ini`
- `/etc/nielsen/nielsen.ini`
- `~/.config/nielsen/nielsen.ini`
- `%APPDATA%\nielsen\nielsen.ini` (Windows)

Nielsen will attempt to load files from the following locations in the order
listed above. Any option set in a file that is loaded later will override any
option set in a file loaded earlier, and a command line option will override
any option from any file.

The configuration file can also be specified on the command line with the
`--config` (or `-c`) option.

# Sections
## Options
### User
The username the files should be owned by. Passed to `chown`. This does nothing
on Windows.

*Command line option:* `--user <USER_NAME>` or `-u`

### Group
The group the files should be owned by. Passed to `chown`. This does nothing on
Windows.

*Command line option:* `--group <GROUP_NAME>` or `-g`

### Mode
The octal representation of the permissions the file should be changed to.
Passed to `chmod`.
If you're unfamiliar with these permissions, [this
site](http://permissions-calculator.org/decode/) may be helpful. This does
nothing on Windows.

*Default:* 644

*Command line option:* `--mode <MODE>` or `-m`

### LogLevel
Specifies how verbose the logging should be. This value can be one of:
- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

*Default:* `WARNING`

*Command line option:* `--log <LOG_LEVEL>` or `-l`

### MediaPath
The root directory under which processed files will be organized. Directories
will be created for the series and season.

`<MediaPath>/<SERIES_NAME>/Season <SEASON_NUMBER>/`

*Note:* Be sure to escape slashes on Windows (`D:\\Videos\\TV`).

### OrganizeFiles
Whether to organize the files under the `MediaPath`.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--organize` or `-o`

Can be disabled with `--no-organize`.

### IMDB
Fetch episode titles from IMDB if no title found in the original filename.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--imdb` or `-i`

Can be disabled with `--no-imdb`.

### DryRun
Process the files without renaming them. Instead, print the would-be new filenames.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--dry-run` or `-n`

## Filters
This section is used to replace series names with user specified preferences.
Replacements can be configured by adding options in the form of:

`poorly formatted series name = Preferred Series Name`

## IMDB
This section is used to ensure the proper IMDB entry is used when fetching
episode titles. The series name is first run through the `Filters` section, and
the result is used to match against an IMDB ID. Entries should be in the form of:

`Preferred Series Name = <IMDB ID>`

If an IMDB ID isn't found in the config, search results will be displayed and
the user will be asked to select one. The ID will be added to the config for
the remainder of the instance, but the config file itself will need to be
updated manually.

# Example File
```
[Options]
User = irish
Group = sambashare
Mode = 664
LogLevel = DEBUG
MediaPath = /srv/tv/
OrganizeFiles = True

[Filters]
Castle (2009) = Castle
DC's Legends of Tomorrow = Legends of Tomorrow
Game Of Thrones = Game of Thrones
It's Always Sunny In Philadelphia = It's Always Sunny in Philadelphia
Its Always Sunny In Philadelphia = It's Always Sunny in Philadelphia
Marvel's Agents of S.H.I.E.L.D. = Agents of SHIELD
Marvel's Agents of SHIELD = Agents of SHIELD
Mr Robot = Mr. Robot
Person Of Interest = Person of Interest
The Flash (2014) = The Flash
The Flash 2014 = The Flash

[IMDB]
Archer = tt1486217
Arrow = tt2193021
Castle = tt1219024
Game of Thrones = tt0944947
House = tt0412142
Lucifer = tt4052886
Preacher = tt5016504
Supernatural = tt0460681
The Flash = tt3107288
Top Gear = tt1628033
Westworld = tt0475784
```
