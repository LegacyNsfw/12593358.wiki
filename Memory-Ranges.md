See also: https://pcmhacking.net/forums/viewtopic.php?f=42&t=6240

### Flash Memory Ranges

The 512kb flash memory chip is split into the following segments:

|Start |End |Name |Notes
|---:|----:|---:|---:|
|20000|7FFFF|Operating System 3|
|40000|5FFFF|Operating System 2|
|20000|3FFFF|Operating System 1|
|8000|1FFFF|Calibration| See the segment information below
|6000|7FFF|Parameter 2| See the not about parameter blocks below
|4000|5FFF|Parameter 1| 
|0|3FFF|Boot|See boot block notes below

The calibration block is what most folks think of as the "tune." This is where most of the tables defined in the XDF file are located.

Right after the ignition is turned off, the PCM will erase and rewrite one of the parameter blocks, storing information about OBD2 diagnostics, among other things. One of these blocks is typically populated with information, the other is typically empty (all bytes 0xFF).

The boot block contains code for OBD2 communications. In theory, if the other blocks are corrupted by a bad flash (or a perfect flash for a corrupted .bin file) the PCM will execute just the boot code, which is enough to enable you to recover the PCM.

### Calibration Segmentation

|Start |End |Checksum location |Purpose
|---:|----:|---:|---:|
| 0x1EEA0|0x1EF9F|0x1EEA2|Speedometer
| 0x1E520|0x1EE9F|0x1E522|System
| 0x1C800|0x1E51F|0x1C802|Fuel System
| 0x1BE00|0x1C7FF|0x1BE02|Transmmission diagnostics
| 0x16E00|0x1BDFF|0x16E02|Transmission calibration
| 0x14000|0x16DFF|0x14002|Engine diagnostics
|0x8000|0x13FFF|0x8002|Engine calibration

If you sum up all of the 16-bit words in a segment, including the checksum, the resulting sum must be zero. So the checksum is the twos-complement negative of the sum of all of the other bytes.

### Operating System Checksum

The operating system is checksummed by adding these ranges...

|Start|End
|----|----
|0x200000|0x07FFFF
|0x000502|0x003FFF
|0x000000|0x004FFF

...with the checksum saved in 16 bits at 0x500