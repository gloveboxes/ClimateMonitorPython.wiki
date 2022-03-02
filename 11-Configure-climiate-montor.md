## Configure the Climate monitor Python application

1. Start Visual Studio Code
1. From the **File** menu, select **Open folder**.
1. Navigate to the ClimateMonitorPython folder, and open the **app** folder.

### Configure the environment file

1. From Visual Studio Code, open the **.env** file.
1. Update the .env file with the following information

    1. Your IoT Central ID Scope
    1. Your Device ID
    1. Your Derived device key
    1. Your Open Weather Map API Key
    1. Your Air Visual API Key


    ```text
    idScope=REPLACE_WITH_ID_SCOPE
    deviceId=REPLACE_WITH_DEVICE_ID
    derivedKey=REPLACE_WITH_DERIVED_KEY
    owmKey=REPLACE_WITH_OPEN_WEATHER_MAP_API_KEY
    air_visual_key=REPLACE_WITH_AIR_VISUAL_API_KEY
    ```

## Start the Climate monitor application

1. From Visual Studio Code, press <kbd>F5</kbd> to start the application.

The application will connect to IoT Central, a new device will be created and weather and pollution data will be streamed to IoT Central.

### Visual Studio Code output
 
Visual Studio Code will display the weather and pollution data in the **Terminal** window.

![](media/vs_code_output.png)