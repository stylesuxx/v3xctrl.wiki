The default settings should work reliable in most cases, but they are not the optimum in all cases.

The perfect settings depend on a lot of factors:
* Available Bandwidth
* Lightning situation indoor/outdoor/day/night
* Quickly changing image (crawler vs. racecar)

To find the optimum for your situation, follow these steps:

1. Measure your bandwidth by running the [maximum Bandwidth test](https://github.com/stylesuxx/v3xctrl/wiki/Network-Testing#maximum-bandwidth-test) and adjust your bitrate in the configurator accordingly - do not forget to leave some headroom.
2. Set log level to `DEBUG`
3. Enable auto adjusting I-frame size
4. Lower `Min QP` to for example 10
5. Increase `Maximum I-frame bytes`: if you increased bandwidth from 1.8Mbps to 3Mbps for example, you can try increasing this value by the same factor (~1.5). 
6. Go use your rig for a couple of minutes. Watch for stutters
7. Check the video service log - look for dropped packets here
8. Check your viewer log - max jitter is a good indicator: if it is too high, it is a confirmation for stutter

If you did not see stutters and the log does not show any dropped frames, you can repeat steps 4-7, going lower with `Min QP` und higher with `Maximum I-frame bytes`.