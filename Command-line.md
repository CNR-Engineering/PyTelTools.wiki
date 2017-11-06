Available **command line** scripts are:
* [pyteltools_gui.py](#pyteltools_guipy)
* [slf_base.py](#slf_basepy)
* [slf_last.py](#slf_lastpy)

A **help message** is provided for each script with the argument `-h` (e.g. `slf_base.py -h`).
Help messages are gathered below for each script (and this file was in fact automatically generated).

# pyteltools_gui.py
```
usage: write_cli_usage.py [-c {classic,workflow}]

________________________________________________________________________________

Run PyTelTools GUI: classic or workflow interface
________________________________________________________________________________

~> Optional arguments:
  -c {classic,workflow}, --interface {classic,workflow}
                        select and open corresponding GUI (default: None)
```

# slf_base.py
```
usage: write_cli_usage.py [--to_single_precision] [--toggle_endianness]
                          [--lang LANG] [--shift X Y] [--var2del V1 [V2 ...]]
                          [--var2add V1 [V2 ...]] [--ech ECH] [--start START]
                          [--end END] [-f--force] [-v] [-h]
                          in_slf out_slf

________________________________________________________________________________

Performs multiple operations on a Serafin file:
- compute and/or remove variables
- mesh transformations (coordinates)
- select frames
________________________________________________________________________________

~> Positional and compulsory arguments:
  in_slf                Serafin input filename
  out_slf               Serafin output filename

~> Optional arguments:
  --to_single_precision
                        force Serafin output to be single precision (default:
                        False)
  --toggle_endianness   toggle output file endianness (between big/little
                        endian) (default: False)
  --lang LANG           Serafin language for variables detection (`fr` or
                        `en`) (default: fr)
  --shift X Y           translation (x_distance, y_distance) (default: None)

~> Serafin variables (optional):
  See variables abbrevations on https://github.com/CNR-Engineering/PyTelTools/wiki/Notations-of-variables

  --var2del V1 [V2 ...]
                        variable(s) to delete (default: [])
  --var2add V1 [V2 ...]
                        variable(s) to add (default: [])

~> Temporal operations (optional):
  --ech ECH             frequency sampling of input (default: 1)
  --start START         minimum time (in seconds) (default: -inf)
  --end END             maximum time (in seconds) (default: inf)

~> General optional arguments:
  -f--force             force output overwrite (default: False)
  -v, --verbose         increase output verbosity (default: False)
  -h, --help            show this help message and exit
```

# slf_last.py
```
usage: write_cli_usage.py [--to_single_precision] [--toggle_endianness]
                          [--lang LANG] [--shift X Y] [--time TIME]
                          [-f--force] [-v] [-h]
                          in_slf out_slf

________________________________________________________________________________

Extract last temporal frame of a 2D/3D Serafin file
________________________________________________________________________________

~> Positional and compulsory arguments:
  in_slf                Serafin input filename
  out_slf               Serafin output filename

~> Optional arguments:
  --to_single_precision
                        force Serafin output to be single precision (default:
                        False)
  --toggle_endianness   toggle output file endianness (between big/little
                        endian) (default: False)
  --lang LANG           Serafin language for variables detection (`fr` or
                        `en`) (default: fr)
  --shift X Y           translation (x_distance, y_distance) (default: None)
  --time TIME           time in seconds to write last frame (set to frame time
                        by default) (default: None)

~> General optional arguments:
  -f--force             force output overwrite (default: False)
  -v, --verbose         increase output verbosity (default: False)
  -h, --help            show this help message and exit
```

