## connectToDevice() 

Method used to connect to the desired Bluetooth device.

### Syntax

```c#
int connectionState = androidBluetooth.connectToDevice();
```

### Return value

This returns an `int` indicating the result of the attempt to connect. 
- 0: The phone does not support Bluetooth communications.
- 1: The Bluetooth service is disabled, you must enable it.
- 2: You need to pair the device you want to connect to through the phone's system settings before trying to connect to it. 
- 3: Device unavailable.
- 4: Connection successful. 

## getData() 

Method used to obtain the data the Bluetooth device is sending.

### Syntax

```c#
string btData = androidBluetooth.getData();
```

### Return value

This returns a `string` containing whatever the Bluetooth device sent. This value is always being sent, so if the Arduino isn't sending anything, you will get an empty `string`. 

## disconnectFromDevice() 

Method used to disconnect from the device and stop listening for incoming messages.

### Syntax

```c#
androidBluetooth.disconnectFromDevice();
```