# Tests

## Single Node Roaming Tests

### RAW DATA TABLES

STATIC TESTS NO INTERFERENCE RAW DATA

| GPS Coordinates     | Interval (sec) | Size (MB) | Bandwidth (Kbits/ sec)  |
|---------------------|----------------|-----------|-------------------------|
| 33.650119,-117.8340 | 0.0-10.2       | 23.9      | 19,700                  |
| 33.650389,-117.8337 | 0.0-12.8       | 0.896     | 575                     |
| 33.650543,-1178337  | 0.0-20.8       | 0.181     | 71.4                    |
| 33.650670,-1178835  | 0.0-22.1       | 0.271     | 100                     |
| 33.650663,-1178336  | 0.0-15.2       | 0.375     | 202                     |
| 33.651008,-117.8333 | 0.0-390.2      | 0.0691    | 1.45                    |

MOVING TESTS SIMULATED AERIAL INTERFERENCE RAW DATA

| GPS Coordinates     | Interval (sec) | Size (MB) | Bandwidth (Kbits/ sec)  |
|---------------------|----------------|-----------|-------------------------|
| 33.650119,-117.8341 | 0.0-10.8       | 3.0       | 2320                    |
| 33.650438,-117.8337 | 0.0-10.6       | 0.896     | 692                     |
| 33.650319,-117.8337 | 0.0-11.0       | 1.380     | 1050                    |
| 33.650565,-117.8337 | 0.0-10.9       | 2.880     | 2200                    |
| 33.650657,-117.8336 | 0.0-10.5       | 0.640     | 502                     |
| 33.650663,-117.8336 | 0.0-11.9       | 0.181     | 124                     |
| 33.650872,-117.8334 | 0.0-608.7      | 0.102     | 1.38                    |

### PROCESSED DATA IN TABLES

STATIC TESTS NO INTERFERENCE PROCESSED DATA

| Distance (m) | Bandwidth (Kbits/ sec)  |
|--------------|-------------------------|
| 0            | 19700                   |
| 45.61        | 575                     |
| 58.33        | 71.4                    |
| 74.56        | 202                     |
| 80.92        | 100                     |
| 130.43       | 1.45                    |

MOVING TESTS SIMULATED AERIAL INTERFERENCE PROCESSED DATA

| Distance (m) | Bandwidth (Kbits/ sec)  |
|--------------|-------------------------|
| 0            | 2320                    |
| 40.91        | 1050                    |
| 49.37        | 692                     |
| 66.03        | 2200                    |
| 73.05        | 502                     |
| 74.56        | 124                     |
| 130.43       | 1.38                    |

### PROCESSED DATA IN FIGURES 

Single Node Static Test (No Interference)

Bandwidth versus Distance

<img src="https://github.com/ericcai9907/Dynamic-Network-Project-Documentation/blob/master/Testing-Pics/betterstaticnodetest.jpg" width ="370" height="240">

This is the test results from the tests that were conducted in a no interference manner. The tests were done in a line of sight manner and the Iperf results were taken every 10 steps from the last point. 

<img src="https://github.com/ericcai9907/Dynamic-Network-Project-Documentation/blob/master/Testing-Pics/betterstaticnodetestnozero.jpg" width ="370" height="240">

This is a figure without the zero distance outlier that allows for a better understanding of the rest of the data.  


Single Node Moving Test (Simulated Aerial Interference)
Bandwidth versus Distance

<img src="https://github.com/ericcai9907/Dynamic-Network-Project-Documentation/blob/master/Testing-Pics/betteraerialnodetest.jpg" width ="370" height="240">

This is the test results from the tests that were conducted in a no interference manner. The tests were done in a line of sight manner and the Iperf results were taken every 10 steps from the last point. At every point the Raspberry Pi was gently shaken to mimic aerial interference.

Summary and Conclusions

These tests were rather rudimentary and not the most accurate but from the collected data there are some conclusions that can be made. For example, the range of interest for the effective distance seems to be between 0 and approximately 50 to 60 meters for both the Static Node Test and the Aerial Node Test. There is a sharp decrease in the bandwidth of the node after the first 70 to 80 meters. From the graphs and data it appears that the network performed better during simulated aerial interference than for the static node. At the 130.43 meter mark, the results for the bandwidth were 1.45 kbits/sec and 1.38 kbits/sec for the static node test and aerial node test respectively. From this metric, we know that 130.43 meters is still within the one-hop distance for the BATMAN adv routing protocol but it is not necessarily a useful distance. This helps us to conclude that approximately 130 meters is the maximum range for one hop routing for BATMAN adv implemented on Raspberry Pi's without supplemental enhancers like a WiFi Antenna or Adapter. 

## 1 Hop Image Transfer Delay Tests