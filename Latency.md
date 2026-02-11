# Latency

This flow chart illustrates where latency occurs in the system. We consider two chains:

- Streamer → Viewer (video path)
- Viewer → Streamer (control path)

There are multiple stages where latency is introduced, and only some of them are under our control.

## Video Path (Streamer → Viewer)

```
------------
| Streamer |
------------
| Camera   | 25–45 ms  (sensor exposure up to 32ms + libcamerasrc ISP processing)
| Encoder  | 20–30 ms  (v4l2h264enc hardware, 1280x720@30fps, no B-frames)
| UDP      | 1.0–2.5 ms (rtph264pay + udpsink, sync=false)
------------
| Network  | 5–40 ms   (WiFi to 4G, variable; occasional spikes possible)
------------
| Viewer   |
------------
| UDP      | 0.5–1.5 ms
| Decoder  | 1.5–15 ms  (software FFmpeg H.264)
| Buffer   | 0–33 ms   (frame buffer, render_ratio dependent)
------------
| Display  | 8–16 ms   (pygame-ce at 60fps, vsync, monitor refresh)
------------
```

From capturing a frame to displaying it on-screen, the average latency is roughly **65–190 ms**, with typical values around **180–210 ms** depending on network conditions.

## Control Path (Viewer → Streamer)

```
------------
| Viewer   |
------------
| Control  | 0.1–0.3 ms (input event handling, message queueing)
| UDP      | 0.5–1.5 ms (kernel stack, NIC buffer)
------------
| Network  | 5–40 ms   (WiFi to 4G, variable)
------------
| Streamer |
------------
| UDP      | 0.5–1.5 ms (receive, buffer copy)
| Process  | 0.5–2 ms  (command parsing & execution)
------------
| Actuator | 1–5 ms    (GPIO/PWM write, motor driver response time)
------------
```

From reacting to a video frame and sending a control packet back to the streamer, the control latency is typically **8–50 ms**.

## Total End-to-End Latency

Combined latency (video + control round-trip) is therefore in the range of **75–240 ms** under normal conditions, with typical values around **190–230 ms**.

> End-to-end latency below ~250 ms is generally considered acceptable for responsive remote control, though lower is better for fast maneuvers.
> The **largest contributor** to latency is the **cellular network**. Choosing a strong, low-congestion 4G provider is crucial for good performance.

## UDP Relay

When using a UDP Relay instead of a direct connection, expect **additional latency of 6–8 ms** due to extra packet processing and routing through the relay server. The increase is typically negligible compared to total pipeline latency but may add up if the relay server is geographically distant.

## Measured Glass-to-Glass Video Latency

100 measurements are taken with random delays of 0.5-1 seconds between them. Minimum and maximum are captured and the average of all measurements is calculated.

Benchmarks are done with all the OSD elements disabled and either direct connection within the local WiFi or 4G via direct connection and relay.

On the streamer, default settings are being used:

* iFrame interval 15
* 30FPS
* 1.8Mbps

### WiFi (Direct)
Comparison via local WiFi and direct connections. Tests for different receivers repeated back to back with the streamer in the exact same position, only changing the receiver.

> **NOTE:** When tests are repeated, repeat them all together so the results are always valid relative to each other.

|     | PyAV | Gst |
|-----|--------|-----|
| Min | 156 ms | 139ms |
| Max | 450 ms | 195ms |
| **Avg** | **184 ms** | **166ms** |

### 4G

|     | PyAV | PyAV (Relay) |
|-----|--------|-------|
| Min | 165 ms | 167 ms |
| Max | 259 ms | 566 ms |
| **Avg** | **210 ms** | **216 ms** |


## Pushing latency

> **NOTE:** When testing settings on the streamer and watching the logs, it is important to compare a consistent image, for this it makes sense to put something over the camera to have a black image. This obviously simulates a "best case" for the pipeline since the image is not changing at all, but also allows comparisons.

### Force wide FOV / HDR enable
Using either of thos options will increase the FOV significantly, but will also increase the time consumed to fetch the image from the camera - this option adds 15ms - 20ms of latency.

### Change encoder profile
Changing the encoder profile from "High" to "Constrained Baseline" saves about 5ms during the encoding step.

### Overclocking streamer
To decrease latency more, you can overclock the GPU frequency to 450MHz instead of the default 400MHz, this will give you an additional improvement of around 15ms. But keep an eye on the thermals. In order to overclock the GPU add the following line to `/boot/firmware/config.txt`:

```
gpu_freq=450
```

> **NOTE:** When overclocking you will need some additional cooling, either a heatsink or a small fan, otherwise the RPi will overheat and start thermal throttling, resulting in jitter from the camera and ultimately, lots of dropped frames.

### Uncapping viewer
You can let the viewer run in uncapped mode - setting "_Main Loop FPS_" to 0, this will increase the loop to whatever the system can handle, resulting in frames being displayed significantly quicker if they are available. This can improve latency by about 10ms.