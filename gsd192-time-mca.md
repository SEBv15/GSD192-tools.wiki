### `gsd192-time-mca`

Console command that takes data for a specified number of seconds and converts the data to an `.mca` file immediately. The conversion can cause high CPU usage since the calculations are done in python and concurrently with data collection. If it is too slow for the incoming rate of events, use a different way that stores the raw data in a `.dat` file first.

**Usage**
```
gsd192-time-mca <number of seconds> <filename> [connection string]
```

***By default the connection string of the detector is set to `tcp://10.0.143.160`***