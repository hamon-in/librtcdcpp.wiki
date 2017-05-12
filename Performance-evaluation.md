# Simple throughput test

Commit: https://github.com/hamon-in/librtcdcpp/commit/b57943f7c2e07567d102b95dc637bbff866b75ad

*Each payload was sent 2000 times.*

| Payload size | Data Rate | Total transferred |
---------------|-----------|-------------------|
| 2 kB         | 5.49 MB/s | 3 MB              |
| 4 kB         | 7.72 MB/s | 7 MB              |
| 8 kB         | 8.22 MB/s | 15 MB             |
| 16 kB        | 9.23 MB/s | 31 MB             |
| 32 kB        | 9.32 MB/s | 62.5 MB           |
| 64 kB        | 9.10 MB/s | 125 MB            |
| 128 kB       | 3.30 MB/s | 250 MB            |
| 150 kB       | 1.10 MB/s | 292 MB            |

* Peak data rates of 9.32 MB/s was recorded for 32 kB fixed payloads. (32 kB * 2000)
* Peak data rate exceeds the throughput measured in [a study](http://cse.aalto.fi/en/midcom-serveattachmentguid-1e5c98ab0819a0cc98a11e59ec1ad6153cbd4ebd4eb/eskola_webrtc.pdf) (for 10ms RTT)
* All of the above was recorded with retransmission wait times modified to (15 + n) milliseconds (n >= 0) which was found to be the optimal value.
* The performance test was carried between Chrome and testclient.cpp locally.
* CPU usage would spike to about 50-80% for each Chrome and the Cpp testclient process possibly during each retransmission.