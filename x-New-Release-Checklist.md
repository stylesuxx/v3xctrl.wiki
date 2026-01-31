## Quick function check
* [ ] Viewer starts
* [ ] Streamer starts
* [ ] Direct connection is working
* [ ] Relay connection is working

## In depth check
Most issues should be caught by the extensive test suite, a manual check should still be performed, especially before major releases.

### Viewer
* [ ] Can open menu
* [ ] Can switch tabs
* [ ] OSD elements can be enabled/disabled
* [ ] Input tab detects gamepad for calibration
* [ ] Can calibrate Gamepad
* [ ] Saves calibration
* [ ] Saves calibration for multiple gampepads/wheels
* [ ] Can remap Key-bindings
* [ ] Can start/stop video from Streamer tab
* [ ] Can close menu
* [ ] OSD settings visible without restart
* [ ] Gamepad inputs detected
* [ ] Keyboard inputs detected
* [ ] Throttle widget updates on input
* [ ] Steering widget updates on input
* [ ] Debug widgets are updating correctly
* [ ] Reception widget is updating correctly
* [ ] Battery widget is updating correctly
* [ ] Saving settings is working
* [ ] Can quit through menu
* [ ] Debug flag shows additional output

### Viewer & Streamer
* [ ] Viewer displays video from streamer
* [ ] Streamer receives commands from viewer
* [ ] Viewer can turn on/off video from menu
* [ ] Viewer can shutdown streamer from menu

### Streamer

* [ ] Web interface is accessible in Client mode
* [ ] Streamer starts in AP mode when no known Host WiFi is nearby
* [ ] Web interface is accessible in AP mode
* [ ] Services Autostart when configured to do so

### UDP Relay
* [ ] Discord Bot replies to ID requests
* [ ] Streamer can connect with valid ID
* [ ] Viewer can connect with valid ID
* [ ] Streamer is rejected with invalid ID
* [ ] Viewer is rejected with invalid ID

#### Edge Cases
* [ ] Reboot streamer while viewer is running, make sure viewer will re-connect


#### UDP Relay (checked on server)
* [ ] Session does not time out as long as either streamer or viewer are still connected
* [ ] Mapping times out after Viewer disconnects
* [ ] Viewer can re-connect after mapping timed out
* [ ] Session times out after both, viewer and streamer disconnect
* [ ] New session can be established

#### Discord bot
* [ ] Requesting ID works (session ID & spectator id)
* [ ] Reewing ID works (session ID & spectator id are both changed)
* [ ] Stats are displayed
* [ ] Stats are only displayed to users with `stats` role
