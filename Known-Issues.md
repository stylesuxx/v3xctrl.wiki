The following issues are known and can not be easily fixed due to 3rd party dependencies:

* Frame-rate drops when window is being moved on Windows: This is a pygame(-ce) limitation - or rather intended behavior - caused by windows.

### Micro stutter
Sometimes micro stutter might happen in the viewer, this can be fixed by adjusting encoder settings. This usually happens in high detail environments like forests.

#### How to identify
This stutter occurs before an iFrame is received on the viewer, so it will happen in the iFrame interval (1sec per default). You can verify this by looking for jitter in the viewers log. If the max jitter is consistently above the length of a frame (33.3ms) then chances are that you are running into this issue.

#### Reason
The reason for this issue is that i-frames are bigger than p-frames and will take longer to be transmitted to the viewer. The size of an i-frame depends on how heavily it can be compressed. 

#### Mitigation
There is a couple ways of mitigationg this issue, which one is the right one for you really depends on your circumstances:

1. Decrease framerate: Often time this is fixed by simply decreasing framerate to 24FPS. Lower framerate means that frames have more time to arrive, since less have to arrive per second
2. Decrease QP range, increase min QP - this will make i-frames smaller

#### Verification
When stutter stops, you have mitigated the issue. For better debugging you can monitor the INFO debug output of the video service, it will show you i-frame size. You can use this as an indicator to find an i-frame size at which the stutter stops.

### Purple lines in the video feed / Camera jitter in the video service log

#### Reason
This issue may be caused by EMI (electromagnetic interference). It can be induced by power cables, BECs, the modem, or antennas.

#### Solution
The easiest solution is to move the source of EMI away from the camera cable or the camera itself. If this is not possible, shielding the cable with copper tape may help. You can also connect the tape to GND to improve the shielding effectiveness.



