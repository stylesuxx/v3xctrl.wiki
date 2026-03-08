## Quick function check
* [ ] Viewer starts
* [ ] Streamer starts
* [ ] Direct connection is working
* [ ] Relay connection is working

## In depth check
Most issues should be caught by the extensive test suite, a manual check should still be performed, especially before major releases.

### Viewer (Desktop)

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
* [ ] Input: can map buttons on gamepad
* [ ] Input: can set deadband on gamepad
* [ ] Input: can invert axis on gamepad
* [ ] Input: Can remap Key-bindings
* [ ] Input: Shows axis input for calibrated gamepad
* [ ] OSD: elements can be enabled/disabled
* [ ] OSD: Setting changes are visible without restart
* [ ] Network: Toggling "Use UDP Relay" checkbox reconnects on "Save" and Back
* [ ] Network: Spectator Mode connects with valid spectator ID
* [ ] Streamer: Can start/stop video
* [ ] Streamer: Can reboot streamer
* [ ] Streamer: Can shutdown streamer
* [ ] Streamer: Can start/stop recording via hotkey
* [ ] Streamer: Can start/stop recording via button on gamepad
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
* [ ] Video from streamer is correctly displayed in viewer
* [ ] Viewer shows recording indicator when recording has been triggered from viewer
* [ ] Viewer shows recording indicator when auto recording is enabled on the streamer
* [ ] Trimming with hotkeys works
* [ ] Toggling recording works with hotkey

#### Edge Cases
* [ ] Reboot streamer while viewer is running, make sure viewer will re-connect

### Viewer (Android)
* [ ] Can open app
* [ ] Shows warning without session ID
* [ ] Connects with valid session ID
* [ ] Shows error with invalid session ID
* [ ] Allows starting/stopping video from portrait mode
* [ ] Allows starting/stopping recording from portrait mode
* [ ] Shuts down from portrait mode
* [ ] Reboots from portrait mode
* [ ] Shows latency mode in portrait mode
* [ ] Shows battery voltage in portrait mode
* [ ] Shows signal reception in portrait mode
* [ ] Shows image in landscape mode
* [ ] Shows battery info in landscape mode
* [ ] Shows signal info in landscape mode
* [ ] Touch control works
* [ ] Motion control works
* [ ] Pairing gamepad works
* [ ] Control via gamepad works
* [ ] OSD elements are shown based on toggled settings
* [ ] No signal/video is shown when control/video channel are lost
* [ ] Disconnect works

### Streamer

* [ ] Web interface is accessible in Client mode
* [ ] Streamer starts in AP mode when no known Host WiFi is nearby
* [ ] Web interface is accessible in AP mode
* [ ] Control service auto starts by default
* [ ] Video service autostarts when configured to do so
* [ ] Settings are saved between reboots
* [ ] Remounting to RW works (disables overlay FS and remounts /root/firmeare as RW)
* [ ] Remounting to RO works (reverse from above)
* [ ] Shows RO state on login via SSH
* [ ] Shows connection info on login via SSH

### UDP Relay
* [ ] Streamer can connect with valid ID
* [ ] Viewer can connect with valid ID
* [ ] Streamer is rejected with invalid ID
* [ ] Viewer is rejected with invalid ID
* [ ] Spectator can connect with valid ID
* [ ] Spectator is rejected with invalid ID

#### UDP Detailed testing
Verify with the stats dashboard if needed.
* [ ] Establish session between viewer and streamer via UDP, wait for connection. Restart viewer, make sure session is picked up again.
* [ ] Establish session between viewer and streamer via UDP, wait for connection. Restart streamer, make sure session is picked up again.
* [ ] Establish session between viewer and streamer via UDP, wait for connection. Stop viewer, wait for the session to time out. Make sure session is picked up again when starting the viewer.
* [ ] Establish session between viewer and streamer via UDP, wait for connection. Stop Streamer, wait for the session to time out. Make sure session is picked up again when starting the streamer.

#### UDP Relay (checked on server by admin)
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
