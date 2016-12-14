# About

Nielsen helps you `chown`, `chmod`, rename, and organize TV show files from the command line.

A typical filename might be something like:
`The.Glades.S02E01.Family.Matters.HDTV.XviD-FQM.avi`, but a less annoying filename would be
`The Glades -02.01- Family Matters.avi`.

Nielsen endeavors to automatically handle these types of renaming operations, as well as change the owner, group, and file permissions to user specified values (which may be more useful for media streaming scenarios), and move the files into a more hierarchical folder structure that keeps your media directories tidy.

# Requirements
- `python3` ([Python.org](https://www.python.org/))
- `pyxdg` ([PyPI](https://pypi.python.org/pypi/pyxdg))
    - For finding the configuration file.
- `omdb` ([PyPI](https://pypi.python.org/pypi/omdb/))
    - For fetching episode titles.

# Installation

## PyPI

[Nielsen](https://pypi.python.org/pypi/Nielsen/) is available on [PyPI](https://pypi.python.org/) and can be installed with the following command:

`pip install nielsen`

## Source

Nielsen can be installed from source by cloning this repo and running the command:

`./setup.py install`

# Configuration

Most options can be set by passing the options on the command line, but `.ini` style configuration files are supported. See the [Configuration File](https://github.com/IrishPrime/Nielsen/wiki/Configuration-File-(nielsen.ini)) page for more information.