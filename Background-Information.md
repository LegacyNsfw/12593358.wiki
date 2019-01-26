### Memory ranges

The 512kb flash memory chip is split into the following segments:'
|Start |End |Name |Notes
|---:|----:|---:|---:|
|20000|7FFFF|Operating System 3|
|40000|5FFFF|Operating System 2|
|20000|3FFFF|Operating System 1|
|8000|1FFFF|Calibration| See the segment information below
|6000|7FFF|Parameter 2| See the not about parameter blocks below
|4000|5FFF|Parameter 1| 
|0|3FFF|Boot|See boot block notes below