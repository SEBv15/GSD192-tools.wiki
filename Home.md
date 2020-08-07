GSD192-tools contains a variety of primarily python scripts that concern the Germanium Strip detector

## Console commands

- `gsd192-monitor` - Opens a matplotlib graph that display the data being collected live
- `gsd192-configure` - Configure threshold, gain, and shaping time of detector
- [`gsd192-time-mca`](gsd192-time-mca) - Take data for a specified amount of seconds and save directly to a `.mca` file

## Python library

- [`gsd192_tools.bluesky.GSD192`](gsd192_tools.bluesky.GSD192) - A bluesky compatible interface for taking data with the detector
- [`gsd192_tools.calibration`](gsd192_tools.calibration) - A variety of functions and classes used to calibrate data based on known energy peaks
- [`gsd192_tools.calibration_v1`](gsd192_tools.calibration_v1) - Legacy calibration classes and functions
- [`gsd192_tools.configure`](gsd192_tools.configure) - Function to configure threshold, gain, and shaping time of detector
- `gsd192_tools.zclient` - Class to interact with the detector over ZeroMQ
- `gsd192_tools.zclient_time_mca` - Code for the gsd192-time-mca command
