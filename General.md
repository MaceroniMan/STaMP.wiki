# Install

To install/update STaMP, download the .zip file and extract it. Make sure python and pip are both installed.

 - Open a terminal
 - Navigate to the folder with the extracted zip
 - Then run `python(3) install.py`
 - Delete all extra files

# Command Line Interface

The STaMP command line interface allows the user to supply special arguments to the STaMP interpreter.

## Commands

The commands for the STaMP CLI are as follows:

 - `-h` `--help` displays the help menu
 - `-c` `--config` `<CONFIGURATION FILE>` loads a configuration file 'see Configuration'
 - `-l` `--loadstr` `<VARIABLE NAME>` `<FILE>` loads a string into the STaMP interpreter
 - `-v` `--version` displays the current version

## Config

There are several configuration points that are available for the STaMP interpreter:

 - `merge.char` the default character for the `MERGE` command