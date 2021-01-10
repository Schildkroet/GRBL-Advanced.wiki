# GRBL-Advanced Tool Change Basics

Currently GRBL-Advanced supports several different modes for manual tool change, which are selected by paramater $14 (default $14=0):
* **Mode 0**: Ignore M6: M6 command is just ignored and program moves on to next command.
* **Mode 1**: Z-axis moves to home position. Swap your tool manually. Programm continous. (All tools must have same length!)
* **Mode 2**: Z-axis moves to home position. Swap your tool manually. Machine moves to position of TLS(Tool Length Sensor) and probes length of new tool. Dynamic TLO is set to match new tool length.
* **Mode 3**: Z-axis moves to home position. Swap your tool manually. Dynamic TLO is set accordingly to tool table in memory.


When using Mode 1-3, your machine MUST be homed, otherwise an error is thrown!
For Mode 2, you have to set up a TLS.

For Mode 3, you have to save tool length offset in tool table in memory

### After a manual tool change, send `$T` to confirm the tool change.

***

# Set up TLS (Tool Length Sensor)

# Set up Tool Table