Sometimes it might be required to test the network for debugging purposes.

On the streamer, install `iperf3`:
```bash
sudo apt install iperf3
```

On the machine you are running the viewer on, also install `iperf3`. This will only work in direct mode with a fixed IP (or DynDNS for that matter).

> **NOTE:** Preferably test on the same port that you are using for your video stream. In the example this will be `9999`.

### On the server, run
```
iperf3 -s -p 9999
```

Make sure that port `9999` is forwarded on your router.

### On the streamer, run
```
iperf3 -c <server-ip> -u -b 10M -t 30 -p 9999 --get-server-output
```

The interesting output is the "server output" section. It will look something like this:
```
Accepted connection from <streamer-ip>, port 34356
[  5] local <server-ip> port 9999 connected to <streamer-ip> port 54751
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-1.00   sec  1.15 MBytes  9.67 Mbits/sec  0.685 ms  0/835 (0%)  
[  5]   1.00-2.00   sec  1.20 MBytes  10.0 Mbits/sec  0.845 ms  0/866 (0%)  
[  5]   2.00-3.00   sec  1.19 MBytes  10.0 Mbits/sec  0.802 ms  0/865 (0%)  
[  5]   3.00-4.00   sec  1.19 MBytes  9.97 Mbits/sec  0.412 ms  1/862 (0.12%)  
[  5]   4.00-5.00   sec  1.19 MBytes  10.0 Mbits/sec  0.874 ms  0/863 (0%)  
[  5]   5.00-6.00   sec  1.19 MBytes  9.97 Mbits/sec  0.939 ms  0/861 (0%)  
[  5]   6.00-7.00   sec  1.20 MBytes  10.0 Mbits/sec  0.260 ms  0/867 (0%)  
[  5]   7.00-8.00   sec  1.19 MBytes  10.0 Mbits/sec  0.428 ms  0/864 (0%)  
[  5]   8.00-9.00   sec  1.19 MBytes  10.0 Mbits/sec  0.685 ms  0/863 (0%)  
[  5]   9.00-10.00  sec  1.19 MBytes  9.96 Mbits/sec  0.760 ms  1/861 (0.12%)  
[  5]  10.00-11.00  sec  1.19 MBytes  9.95 Mbits/sec  0.471 ms  2/861 (0.23%)  
[  5]  11.00-12.00  sec  1.20 MBytes  10.1 Mbits/sec  0.275 ms  0/868 (0%)  
[  5]  12.00-13.00  sec  1.19 MBytes  10.0 Mbits/sec  0.529 ms  0/863 (0%)  
[  5]  13.00-14.00  sec  1.19 MBytes  9.95 Mbits/sec  0.545 ms  1/860 (0.12%)  
[  5]  14.00-15.00  sec  1.19 MBytes  10.0 Mbits/sec  0.610 ms  0/865 (0%)  
[  5]  15.00-16.00  sec  1.19 MBytes  9.97 Mbits/sec  0.582 ms  4/865 (0.46%)  
[  5]  16.00-17.00  sec  1.19 MBytes  9.97 Mbits/sec  1.104 ms  0/861 (0%)  
[  5]  17.00-18.00  sec  1.17 MBytes  9.85 Mbits/sec  0.967 ms  0/850 (0%)  
[  5]  18.00-19.00  sec  1.21 MBytes  10.2 Mbits/sec  0.406 ms  0/878 (0%)  
[  5]  19.00-20.00  sec  1.18 MBytes  9.88 Mbits/sec  0.423 ms  8/861 (0.93%)  
[  5]  20.00-21.00  sec  1.19 MBytes  10.0 Mbits/sec  0.476 ms  1/866 (0.12%)  
[  5]  21.00-22.00  sec  1.19 MBytes  9.97 Mbits/sec  0.983 ms  1/862 (0.12%)  
[  5]  22.00-23.00  sec  1.17 MBytes  9.85 Mbits/sec  1.557 ms  0/850 (0%)  
[  5]  23.00-24.00  sec  1.21 MBytes  10.1 Mbits/sec  0.656 ms  3/878 (0.34%)  
[  5]  24.00-25.00  sec  1.18 MBytes  9.92 Mbits/sec  0.491 ms  2/858 (0.23%)  
[  5]  25.00-26.00  sec  1.20 MBytes  10.0 Mbits/sec  0.943 ms  0/867 (0%)  
[  5]  26.00-27.00  sec  1.19 MBytes  9.95 Mbits/sec  0.714 ms  2/861 (0.23%)  
[  5]  27.00-28.00  sec  1.20 MBytes  10.1 Mbits/sec  0.372 ms  0/868 (0%)  
[  5]  28.00-29.00  sec  1.19 MBytes  9.96 Mbits/sec  0.320 ms  0/860 (0%)  
[  5]  29.00-30.00  sec  1.19 MBytes  10.0 Mbits/sec  0.940 ms  1/865 (0.12%)  
[  5]  30.00-30.03  sec  33.9 KBytes  9.98 Mbits/sec  0.804 ms  0/24 (0%)  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-30.03  sec  35.7 MBytes  9.98 Mbits/sec  0.804 ms  27/25898 (0.1%)  receiver
```

### Interpreting the results
The last line shows us the average jitter: **0.804 ms**.
The last line also shows us packet loss: 0.1%.
Looking at the jitter column, we want to find the maximum jitter, which is **1.557 ms** - this happened during seconds 22-23.

When looking at the values, the weight is as follows, from most important to least important:
* Lowest possible max jitter
* Lowest possible packet loss
* Lowest possible average jitter

These metrics should be used when evaluating carriers, modems and antennas. Keep in mind that those tests need to be run under the same conditions to be comparable. Streamer needs to be in the same position, and server has to be the same one. So basically keep everything the same apart from the one thing you are trying to compare.