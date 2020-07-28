### `gsd192_tools.configure`

Function that allows basic configuration of detector like threshold, gain, and shaping time over ZeroMQ.

```python
from gsd192_tools import configure

configure(gain=0, shaping=2, threshold=215, ip_addr="tcp://10.0.143.160", print_data=False, zc=None)
```

**Parameters:**
 - **gain (int)**: Gain configuration number 0-3. (0:200, 1:100, 2:50, 3:25 keV)
 - **shaping (int)**: The shaping time number 0-3. (0:0.25, 1:1, 2:0.5, 3:2 usec)
 - **threshold (int)**: Threshold number 0-1023.
 - **ip_addr (string)**: IP Address of the detector including protocol (Ex: tcp://10.0.143.160)
 - **print_data (boolean)**: Whether to print the configuration words or not.
 - **zc (object)**: Pass zclient instance to use instead of creating a new one.
