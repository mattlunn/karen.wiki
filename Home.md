## How to update parameters of "Fibaro Motion Sensor".

1. Go to the [SmartThings Web UI](https://graph-eu01-euwest1.api.smartthings.com/device/list)
2. Click on the Device you want to change
3. Click "Edit", and change it's "Type" to "Fibaro Motion Sensor" (at the bottom), and set it's "Version" to "Self-Published"
4. Go to "My Device Handlers". Click into the "Fibaro Motion Sensor"
5. Expand "Simulator". Target the device you want to change.
6. Click "listCurrentParams". Press the B button on the device to wake it up, so sync happens.
7. In the script, modify the "test" method to target the parameter you want to change. Click "test", and press the B button
8. Can then click "listCurrentParams". Press the B button on the device to wake it up, to verify change.
9. Go back to "My Devices" -> device -> "Edit", and change "Type" and "Version" back.