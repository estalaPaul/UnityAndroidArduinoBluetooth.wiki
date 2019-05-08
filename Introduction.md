This plugin is concentrated into one c# source code file. That file is the AndroidBluetooth.cs file in the Assets directory. This file is a class containing all the possible functions for communicating with your Arduino through Bluetooth. To access this, you must first make an instance of this class like so: 

```c#
AndroidBluetooth androidBluetooth = new AndroidBluetooth("name-of-bt-device-to-connect-to");
```

After this, you may now call the available functions.

```c#
int connectionState = androidBluetooth.connectToDevice();
```

To see the available functions in detail, go the next [section](https://github.com/estalaPaul/UnityAndroidArduinoBluetooth/wiki/functions).