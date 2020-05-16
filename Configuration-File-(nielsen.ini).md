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

### Format
The format to use when naming files.

Supports the following tokens:
- `{series}`
- `{season}`
- `{episode}`
- `{title}`
- `{extension}`

*Default:* `{series} -{season}.{episode}- {title}.{extension}`

### Interactive
Prompt the user as needed for things such as picking the correct series name
from search results.

This value can be one of:
- True
- False

*Default:* True

*Command line option:* `--interactive` or `-i`

Can be disabled with `--no-interactive`.

### LogLevel
Specifies how verbose the logging should be. This value can be one of:
- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

*Default:* `WARNING`

*Command line option:* `--log <LOG_LEVEL>` or `-l`

### LogFile
The location to which to write the log file.

*Default:* `nielsen.log`

### MediaPath
The root directory under which processed files will be organized. Directories
will be created for the series and season.

`<MediaPath>/<SERIES_NAME>/Season <SEASON_NUMBER>/`

*Command line option:* `--path <MEDIA_PATH>` or `-p`

*Note:* Be sure to escape slashes on Windows (`D:\\Videos\\TV`).

### OrganizeFiles
Whether to organize the files under the `MediaPath`.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--organize` or `-o`

Can be disabled with `--no-organize`.

### FetchTitles
Fetch episode titles from the web if no title found in the original filename.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--fetch` or `-f`

Can be disabled with `--no-fetch`.

### DryRun
Process the files without renaming them. Instead, print the would-be new filenames.

This value can be one of:
- True
- False

*Default:* False

*Command line option:* `--dry-run` or `-n`

### ServiceURI
The base URI of the web-service to be utilized for setting show IDs and fetching
episode titles.

This value can be anything that implements the TVmaze API.

*Default:* `http://api.tvmaze.com/`

## Filters
This section is used to replace series names with user specified preferences.
Replacements can be configured by adding options in the form of:

`poorly formatted series name = Preferred Series Name`

## IDs
This section is used to ensure the proper series ID is used when fetching
episode titles. The series name is first run through the `Filters` section, and
the result is used to match against a TVmaze ID. Entries should be in the form of:

`Preferred Series Name = <TVmaze ID>`

If an ID isn't found in the config, search results will be displayed and
the user will be asked to select one. If only one search result is found, that
result will be used without a prompt. If no result is found, episode titles will
not be fetched.

# Example File
```
[Options]
User = irish
Group = sambashare
Mode = 664
Interactive = True
LogLevel = DEBUG
LogFile = /var/log/nielsen.log
MediaPath = /srv/tv/
DryRun = False
FetchTitles = True
OrganizeFiles = True
ServiceURI = http://api.tvmaze.com/
Format = {series} -{season}.{episode}- {title}.{extension}

[Filters]
Archer (2009) = Archer
Archer 2009 = Archer
Castle (2009) = Castle
DC's Legends of Tomorrow = Legends of Tomorrow
DCs Legends of Tomorrow = Legends of Tomorrow
Dirk Gentlys Holistic Detective Agency = Dirk Gently's Holistic Detective Agency
Game Of Thrones = Game of Thrones
It's Always Sunny In Philadelphia = It's Always Sunny in Philadelphia
Its Always Sunny In Philadelphia = It's Always Sunny in Philadelphia
Marvel's Agents of S.H.I.E.L.D. = Agents of SHIELD
Marvel's Agents of SHIELD = Agents of SHIELD
Agents of S.H.I.E.L.D. = Agents of SHIELD
Mr Robot = Mr. Robot
Person Of Interest = Person of Interest
The Flash (2014) = The Flash
The Flash 2014 = The Flash

[IDs]
Agents of SHIELD = 31
American Gods = 3182
Archer = 315
Arrow = 4
Castle = 68
Dirk Gently's Holistic Detective Agency = 11405
Game of Thrones = 82
House = 118
Legends of Tomorrow = 1851
Legion = 6393
Lucifer = 1859
Preacher = 3144
Supernatural = 19
The Flash = 13
Top Gear = 522
Westworld = 1371
```