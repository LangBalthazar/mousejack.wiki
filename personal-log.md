scanner

Pseudo-promiscuous mode device discovery tool, which sweeps a list of channels and prints out decoded Enhanced Shockburst packets.

usage: ./nrf24-scanner.py [-h] [-c N [N ...]] [-v] [-l] [-p PREFIX] [-d DWELL]

optional arguments:
  -h, --help                          show this help message and exit
  -c N [N ...], --channels N [N ...]  RF channels
  -v, --verbose                       Enable verbose output
  -l, --lna                           Enable the LNA (for CrazyRadio PA dongles)
  -p PREFIX, --prefix PREFIX          Promiscuous mode address prefix
  -d DWELL, --dwell DWELL             Dwell time per channel, in milliseconds
Scan for devices on channels 1-5

./nrf24-scanner.py -c {1..5}
[2017-01-02 12:23:34.635]   3  18  43:91:02:BA:55  97:1B:45:E4:EB:DB:05:85:36:D4:F2:AB:95:BA:54:0A:97:A6

[2017-01-02 12:25:48.541]   1  16  65:15:28:B7:62  62:A8:0A:80:28:AD:28:B9:ED:4A:04:91:57:62:B0:28

[2017-01-02 12:45:58.406]   1  16  B3:84:42:65:B7  28:55:2A:80:60:9A:A0:04:55:AA:91:41:1D:6D:54:96

Scan for devices with an address starting in 0xA9 on all channels
./nrf24-scanner.py -p A9

