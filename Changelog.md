Apologies for the lack of prior release/patch notes. I'll try to maintain this page going forward.

3.7 (December 3, 2013)
======================

- Added Sphinx autodoc configs used in the pythonhosted docs
- Updated urls in setup.py
- Added support for outputting to a specified file instead of stdout
- From lib, can specify a dictionary of {hostname: [commands]} to send different commands to hosts in the same parallel .run()
- Added support for supplied CIDR networks as hostname arguments. Works from lib entry as well
- Added support for reading hostnames out of a file from command line entry
- Full support for Python 3.x if using the new pexpect 3.x beta
- Support for non-standard SSH ports (thanks to [zylad](https://github.com/zylad))
- Progress bar can be used with left or right static padding, also added incrementing more than 1 per update. Python3 support added/confirmed as well
- Added some initial unittests (many more are needed still) for the CIDR functionality
