Sometimes it might be required to test the network for debugging purposes.

## Performance
On the streamer, install `iperf3`:
```bash
sudo apt install iperf3
```

On the machine you are running the viewer on, also install `iperf3`. This will only work in direct mode with a fixed IP (or DynDNS for that matter).

> **NOTE:** Preferably test on the same port that you are using for your video stream. In the example this will be `9999`.

### Server
On the server run:
```
iperf3 -s -p 9999
```

Make sure that port `9999` is forwarded on your router.

### Streamer

#### Maximum bandwidth test

On the streamer run:
```bash
iperf3 -c <server-ip> -u -b 100M -t 60 -p 9999 -l 1400 --get-server-output
```

This will saturate your connection and show the actual maximum throughput. Look at the final "receiver" line to see the peak bitrate achieved. Your video stream target should be around 3/4 to 2/3 of this value to account for the control channel and leave headroom for reliability.

```
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-60.19  sec  28.7 MBytes  3.99 Mbits/sec  3.183 ms  2/21464 (0.0093%)  receiver
```

This test tells us that we had an average bitrate of 3.99Mbps for a duration of 60 seconds. This test makes me confident enough to choose the 3.0Mbps setting (realistic maximum for 4G, Cat-1)

> **NOTE:** We are testing up to 100Mbps, but since the video encoder uses h264 encoding level 4.1 which caps out at 50Mbps we would not be able to use the max bandwith anyway.

#### Constant bitrate jitter and reliability test

On the streamer run:
```
iperf3 -c <server-ip> -u -b 2M -t 60 -p 9999 -l 1400 --get-server-output
```

The interesting output is the "server output" section. It will look something like this:
```
Accepted connection from <streamer-ip>, port 34356
[  5] local <server-ip> port 9999 connected to <streamer-ip> port 54751
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-1.00   sec   242 KBytes  1.98 Mbits/sec  1.092 ms  0/171 (0%)  
[  5]   1.00-2.00   sec   245 KBytes  2.00 Mbits/sec  1.463 ms  0/173 (0%)  
[  5]   2.00-3.00   sec   246 KBytes  2.02 Mbits/sec  1.514 ms  0/174 (0%)  
[  5]   3.00-4.00   sec   243 KBytes  1.99 Mbits/sec  1.469 ms  0/172 (0%)  
[  5]   4.00-5.00   sec   245 KBytes  2.00 Mbits/sec  1.481 ms  0/173 (0%)  
[  5]   5.00-6.00   sec   245 KBytes  2.00 Mbits/sec  1.189 ms  0/173 (0%)  
[  5]   6.00-7.00   sec   242 KBytes  1.98 Mbits/sec  1.516 ms  1/172 (0.58%)  
[  5]   7.00-8.00   sec   245 KBytes  2.00 Mbits/sec  1.431 ms  0/173 (0%)  
[  5]   8.00-9.00   sec   245 KBytes  2.00 Mbits/sec  2.454 ms  0/173 (0%)  
[  5]   9.00-10.00  sec   243 KBytes  1.99 Mbits/sec  1.962 ms  0/172 (0%)  
[  5]  10.00-11.00  sec   245 KBytes  2.00 Mbits/sec  3.146 ms  0/173 (0%)  
[  5]  11.00-12.00  sec   245 KBytes  2.00 Mbits/sec  1.809 ms  0/173 (0%)  
[  5]  12.00-13.00  sec   243 KBytes  1.99 Mbits/sec  2.192 ms  0/172 (0%)  
[  5]  13.00-14.00  sec   245 KBytes  2.00 Mbits/sec  0.901 ms  0/173 (0%)  
[  5]  14.00-15.00  sec   242 KBytes  1.98 Mbits/sec  0.758 ms  1/172 (0.58%)  
[  5]  15.00-16.00  sec   245 KBytes  2.00 Mbits/sec  2.244 ms  0/173 (0%)  
[  5]  16.00-17.00  sec   245 KBytes  2.00 Mbits/sec  0.587 ms  0/173 (0%)  
[  5]  17.00-18.00  sec   242 KBytes  1.98 Mbits/sec  1.495 ms  0/171 (0%)  
[  5]  18.00-19.00  sec   245 KBytes  2.00 Mbits/sec  1.407 ms  1/174 (0.57%)  
[  5]  19.00-20.00  sec   245 KBytes  2.00 Mbits/sec  2.603 ms  0/173 (0%)  
[  5]  20.00-21.00  sec   243 KBytes  1.99 Mbits/sec  1.016 ms  0/172 (0%)  
[  5]  21.00-22.00  sec   245 KBytes  2.00 Mbits/sec  1.290 ms  0/173 (0%)  
[  5]  22.00-23.00  sec   245 KBytes  2.00 Mbits/sec  1.011 ms  0/173 (0%)  
[  5]  23.00-24.00  sec   243 KBytes  1.99 Mbits/sec  0.691 ms  0/172 (0%)  
[  5]  24.00-25.00  sec   245 KBytes  2.00 Mbits/sec  1.268 ms  0/173 (0%)  
[  5]  25.00-26.00  sec   245 KBytes  2.00 Mbits/sec  2.551 ms  0/173 (0%)  
[  5]  26.00-27.00  sec   243 KBytes  1.99 Mbits/sec  1.510 ms  0/172 (0%)  
[  5]  27.00-28.00  sec   245 KBytes  2.00 Mbits/sec  1.103 ms  0/173 (0%)  
[  5]  28.00-29.00  sec   245 KBytes  2.00 Mbits/sec  1.283 ms  0/173 (0%)  
[  5]  29.00-30.00  sec   243 KBytes  1.99 Mbits/sec  1.469 ms  0/172 (0%)  
[  5]  30.00-31.00  sec   243 KBytes  1.99 Mbits/sec  0.882 ms  0/172 (0%)  
[  5]  31.00-32.00  sec   245 KBytes  2.00 Mbits/sec  0.595 ms  0/173 (0%)  
[  5]  32.00-33.00  sec   245 KBytes  2.00 Mbits/sec  1.181 ms  0/173 (0%)  
[  5]  33.00-34.00  sec   245 KBytes  2.00 Mbits/sec  1.283 ms  0/173 (0%)  
[  5]  34.00-35.00  sec   245 KBytes  2.00 Mbits/sec  1.313 ms  0/173 (0%)  
[  5]  35.00-36.00  sec   242 KBytes  1.98 Mbits/sec  1.023 ms  1/172 (0.58%)  
[  5]  36.00-37.00  sec   245 KBytes  2.00 Mbits/sec  1.355 ms  0/173 (0%)  
[  5]  37.00-38.00  sec   228 KBytes  1.87 Mbits/sec  1.487 ms  12/173 (6.9%)  
[  5]  38.00-39.00  sec   243 KBytes  1.99 Mbits/sec  6.699 ms  0/172 (0%)  
[  5]  39.00-40.00  sec   245 KBytes  2.00 Mbits/sec  1.390 ms  0/173 (0%)  
[  5]  40.00-41.00  sec   245 KBytes  2.00 Mbits/sec  0.744 ms  0/173 (0%)  
[  5]  41.00-42.00  sec   235 KBytes  1.92 Mbits/sec  6.339 ms  4/170 (2.4%)  
[  5]  42.00-43.00  sec   247 KBytes  2.03 Mbits/sec  2.109 ms  0/175 (0%)  
[  5]  43.00-44.00  sec   245 KBytes  2.00 Mbits/sec  1.451 ms  0/173 (0%)  
[  5]  44.00-45.00  sec   243 KBytes  1.99 Mbits/sec  0.678 ms  0/172 (0%)  
[  5]  45.00-46.00  sec   245 KBytes  2.00 Mbits/sec  1.730 ms  0/173 (0%)  
[  5]  46.00-47.00  sec   243 KBytes  1.99 Mbits/sec  1.291 ms  0/172 (0%)  
[  5]  47.00-48.00  sec   243 KBytes  1.99 Mbits/sec  1.777 ms  0/172 (0%)  
[  5]  48.00-49.00  sec   245 KBytes  2.00 Mbits/sec  0.597 ms  0/173 (0%)  
[  5]  49.00-50.00  sec   243 KBytes  1.99 Mbits/sec  1.951 ms  1/173 (0.58%)  
[  5]  50.00-51.00  sec   245 KBytes  2.00 Mbits/sec  1.422 ms  0/173 (0%)  
[  5]  51.00-52.00  sec   245 KBytes  2.00 Mbits/sec  1.482 ms  0/173 (0%)  
[  5]  52.00-53.00  sec   243 KBytes  1.99 Mbits/sec  0.826 ms  0/172 (0%)  
[  5]  53.00-54.00  sec   245 KBytes  2.00 Mbits/sec  0.762 ms  0/173 (0%)  
[  5]  54.00-55.00  sec   245 KBytes  2.00 Mbits/sec  0.788 ms  0/173 (0%)  
[  5]  55.00-56.00  sec   243 KBytes  1.99 Mbits/sec  0.737 ms  0/172 (0%)  
[  5]  56.00-57.00  sec   245 KBytes  2.00 Mbits/sec  1.516 ms  0/173 (0%)  
[  5]  57.00-58.00  sec   245 KBytes  2.00 Mbits/sec  0.496 ms  0/173 (0%)  
[  5]  58.00-59.00  sec   243 KBytes  1.99 Mbits/sec  1.351 ms  0/172 (0%)  
[  5]  59.00-60.00  sec   245 KBytes  2.00 Mbits/sec  1.809 ms  0/173 (0%)  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-60.00  sec  14.3 MBytes  2.00 Mbits/sec  1.809 ms  21/10359 (0.2%)  receiver
```

### Interpreting the results
The last line shows us the average jitter: **1.809 ms**.
The last line also shows us packet loss: 0.2%.
Looking at the jitter column, we want to find the maximum jitter, which is **6.699 ms** - this happened during seconds 38-39.

When looking at the values, the weight is as follows, from most important to least important:
* Lowest possible max jitter
* Lowest possible average jitter
* Lowest possible packet loss

These metrics should be used when evaluating carriers, modems and antennas. Keep in mind that those tests need to be run under the same conditions to be comparable. Streamer needs to be in the same position, and server has to be the same one. So basically keep everything the same apart from the one thing you are trying to compare.

### Considerations
* The above test is only running for 60 seconds, consider it running for a longer time-frame to catch thermal throttling, congestion patterns or periodic interference.
* Run a couple tests and average result.
* Matching stream bitrate - the test runs at 2Mbps, close to the default 1.8Mbps - adapt this to your actual bitrate for results closest to reality
* the `-l` parameter is payload size, match this to your MTU value in the `gstreamer` transmitter
* Data usage - Just because you _can_ go with a higher bandwidth, doesn't mean you _should_. Also consider your data limits.

## Routing
To get a feeling of how your packages are routed, run:
```
mtr --udp redezvous.websium.at
```

Or even better - use the IP address of your Viewer machine if you are using a direct connection. This will show you if there is a particular hop that might be causing issues.