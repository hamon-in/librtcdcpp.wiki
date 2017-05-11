

| Payload size | Data Rate | Total transferred |
---------------|-----------|-------------------|
| 8 kB         | 8.22 MB/s | 15 MB             |
| 16 kB        | 9.23 MB/s | 31 MB             |
| 32 kB        | 9.32 MB/s | 62.5 MB           |
| 64 kB        | 9.10 MB/s | 125 MB            |
| 128 kB       | 3.30 MB/s | 250 MB            |

* Peak data rates of 9.32 MB/s was recorded for 32 kB fixed payloads. (32 kB * 2000)
* Each payload was sent 2000 times.
* All of the above was recorded with retransmission wait times modified to (15 + n) milliseconds (n >= 0) which was found to be the optimal value.
* The performance test was carried between Chrome and testclient.cpp locally.
* CPU usage would spike to about 50-80% for each Chrome and the Cpp testclient process possibly during each retransmission.