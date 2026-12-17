# PicoRX-memory-loader-csv
Python script to extract pre-set frequency/band info from PicoRX but in CSV format if the filename ends in .csv
If the filename doesn't end in .csv then the format is left 'as is'.

Forked from Jon Dawson's PicoRX/memory_loader/download_memory.py

Uses the Pico's USB link to upload and download frequency tables.
The CSV setting is handy for use with a spreadsheet program.
Here are the first few dozen lines of the 512 memory locations, 
but note that 198kHz is no longer active. 

Title           , Frequency, Band Start, Band End, Mode, AGC Speed, Frequency Step, bandwdth
All Bands       , 198000, 0, 30000000, AM, VERY SLOW, 1kHz, Normal
MW Broadcast    , 1413000, 531000, 1602000, AM, VERY SLOW, 9kHz, Normal
LW Broadcast    , 198000, 153000, 279000, AM, VERY SLOW, 1kHz, Normal
SW 120m         , 2300000, 2300000, 2495000, AM, VERY SLOW, 1kHz, Normal
SW 90m          , 3200000, 3200000, 3400000, AM, VERY SLOW, 1kHz, Normal
SW 75m          , 3900000, 3900000, 4000000, AM, VERY SLOW, 1kHz, Normal
SW 60m          , 4750000, 4750000, 4995000, AM, VERY SLOW, 1kHz, Normal
SW 49m          , 5900000, 5900000, 6200000, AM, VERY SLOW, 1kHz, Normal
SW 41m          , 7200000, 7200000, 7450000, AM, VERY SLOW, 1kHz, Normal
SW 31m          , 9400000, 9400000, 9900000, AM, VERY SLOW, 1kHz, Normal
SW 25m          , 11600000, 11600000, 12100000, AM, VERY SLOW, 1kHz, Normal
SW 22m          , 13570000, 13570000, 13870000, AM, VERY SLOW, 1kHz, Normal
SW 19m          , 15100000, 15100000, 15800000, AM, VERY SLOW, 1kHz, Normal
SW 16m          , 17480000, 17480000, 17900000, AM, VERY SLOW, 1kHz, Normal
SW 15m          , 18900000, 18900000, 19020000, AM, VERY SLOW, 1kHz, Normal
SW 13m          , 21450000, 21450000, 21850000, AM, VERY SLOW, 1kHz, Normal
SW 11m          , 25670000, 25670000, 26100000, AM, VERY SLOW, 1kHz, Normal
10m SSB         , 28300000, 28300000, 29000000, USB, SLOW, 100Hz, Normal
12m SSB         , 24931000, 24931000, 24990000, USB, SLOW, 100Hz, Normal
15m SSB         , 21151000, 21151000, 21450000, USB, SLOW, 100Hz, Normal
17m SSB         , 18111000, 18111000, 18168000, USB, SLOW, 100Hz, Normal
20m SSB         , 14101000, 14101000, 14350000, USB, SLOW, 100Hz, Normal
40m SSB         , 7060000, 7060000, 7200000, LSB, SLOW, 100Hz, Normal
80m SSB         , 3620000, 3620000, 3800000, LSB, SLOW, 100Hz, Normal
160m SSB        , 1843000, 1843000, 2000000, LSB, SLOW, 100Hz, Normal
10m CW          , 28000000, 28000000, 28070000, CW, SLOW, 10Hz, Normal
12m CW          , 24890000, 24890000, 24915000, CW, SLOW, 10Hz, Normal
15m CW          , 21000000, 21000000, 21070000, CW, SLOW, 10Hz, Normal
17m CW          , 18068000, 18068000, 18095000, CW, SLOW, 10Hz, Normal
20m CW          , 14000000, 14000000, 14099000, CW, SLOW, 10Hz, Normal
30m CW          , 10100000, 10100000, 10130000, CW, SLOW, 10Hz, Normal
40m CW          , 7000000, 7000000, 7060000, CW, SLOW, 10Hz, Normal
80m CW          , 3500000, 3500000, 3620000, CW, SLOW, 10Hz, Normal
160m CW         , 1810000, 1810000, 1843000, CW, SLOW, 10Hz, Normal
20m SSTV        , 14230000, 14101000, 14350000, USB, SLOW, 100Hz, Normal
etc...
