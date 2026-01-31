## Quick function check
* [ ] Viewer starts
* [ ] Streamer starts
* [ ] Direct connection is working
* [ ] Relay connection is working

## In depth check
Most issues should be caught by the extensive test suite, a manual check should still be performed, especially before major releases.

### Viewer

#### Menu
* [ ] Can open menu
* [ ] Can switch tabs
* [ ] Can close menu (via [ESC] and back button)
* [ ] General: Disabling connection info works
* [ ] General: Fullscreen toggle works via checkbox and [F11] (updates the checkbox correctly)
* [ ] Input: Detects gamepad for calibration
* [ ] Input: Can calibrate Gamepad
* [ ] Input: Saves calibration between restarts
* [ ] Input: Saves calibration for multiple gampepads/wheels
* [ ] Input: Can remap Key-bindings
* [ ] OSD: elements can be enabled/disabled
* [ ] OSD: Setting changes are visible without restart
* [ ] Network: Toggling "Use UDP Relay" checkbox reconnects on "Save" and Back
* [ ] Network: Spectator Mode connects with valid spectator ID
* [ ] Streamer: Can start/stop video
* [ ] Streamer: Can reboot streamer
* [ ] Streamer: Can shutdown streamer
* [ ] Streamer: Can start/stop recording
* [ ] Quit button stops the viewer

#### Main screen
* [ ] Displays direct connection settings
* [ ] Keyboard inputs detected
* [ ] Gamepad inputs detected
* [ ] Throttle widget updates on input
* [ ] Steering widget updates on input
* [ ] Debug widgets are updating correctly
* [ ] Reception widget is updating correctly
* [ ] Battery widget is updating correctly
* [ ] Toggling fullscreen with [F11] works
* [ ] Fullscreen setting remembered between restarts
* [ ] Saving settings is working (settings are reloaded after viewer restart)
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
