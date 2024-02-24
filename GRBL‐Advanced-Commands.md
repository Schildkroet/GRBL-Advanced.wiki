Most Commands are identical to [Vanilla GRBL 1.1](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)


## GRBL-Advanced '$' Commands
GRBL-Advanced provides additional commands:

#### `$T` - Confirm Tool Change

#### `$P` - Save TLS Position

#### `$Tx` - Print parameters of Tool Nr x (Supports Tool Nr 0-19)

#### `$Tx=[0.0:0.0:0.0:0.0]` - Save new parameters of Tool x: X, Y, Z, Reserved

#### `$RST=T` - Reset all tool tables saved in EEPROM

#### `$RST=C` - Reset coord system G54-G59

#### `$RST=N` - Reset all startup lines