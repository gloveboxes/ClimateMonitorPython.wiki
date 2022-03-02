In this exercise, you'll follow detailed steps to customize your Azure IoT Central application.

## Open the Azure IoT Central web portal

1. Go to [Azure IoT Central](https://azure.microsoft.com/services/iot-central?azure-portal=true).

## Import the Climate monitor template

1. On the left pane, select **Device templates**, then select **Climate monitor**.
1. Select **+ New**
1. Select **IoT Device**
1. Select **Next: Customize**
1. Name the device template: **Climate Monitor**
1. Select **Next: Review**
1. Select **Create**
1. Select **Import a model**
1. Navigate to the **ClimateMonitorPython** folder, then select the **iot_central** folder.
1. Select the climate-monitor-1.json file. This file describes the telemetry and properties for the Climate montor application.

## Add a weather data visualization view

1. On the left pane, select **Device templates**, then select **Climate monitor**.
1. On the left pane, select **Views**, and then select the **Visualizing the device** tile.

    ![](media/iot-central-visualize-create.png)

    <!-- :::image type="content" source="../media/iot-central-visualize-create.png" alt-text="Screenshot that shows the tile for visualizing the device."::: -->

1. Name the view **Weather**.
1. In the **Start with a visual** list, select **Line chart**, and then select **Add tile**.
1. Select the **Edit** icon on the tile.
1. Name the chart **Weather**.
1. Select **Capability**.
1. In the capability list, select **temperature**.
1. Select **Capability**.
1. In the capability list, select **pressure**.
1. Select **Capability**.
1. In the capability list, select **humidity**.
1. Select **Capability**.
1. In the capability list, select **Wind speed**.

    ![](media/iot-central-visualize-tile-capabilities.png)

    <!-- :::image type="content" source="../media/iot-central-visualize-tile-capabilities.png" alt-text="Screenshot that the Telemetry section for selecting capabilities."::: -->

1. Select **Update**.
1. Select **Save**.
1. Select **Back**.

## Add a pollution data visualization view

1. On the left pane, select **Views**, and then select the **Visualizing the device** tile.

    ![](media/iot-central-visualize-create.png)

    <!-- :::image type="content" source="../media/iot-central-visualize-create.png" alt-text="Screenshot that shows the tile for visualizing the device."::: -->

1. Name the view **pollution**.
1. In the **Start with a visual** list, select **Line chart**, and then select **Add tile**.
1. Select the **Edit** icon on the tile.
1. Name the chart **Pollution**.
1. Select **Capability**.
1. In the capability list, select **aqi**.
1. Repeat adding capabilites, and add the following capabilities.
    1. co (carbon monoxide)
    1. nh3 (ammonia)
    1. no (nitrous oxide)
    1. no2 (nitrous dioxide)
    1. o3 (ozone)
    1. pm10 (particulate matter 10)
    1. pm2_5 (particulate matter 2.5)
    1. so2 (sulphur dioxide)

1. Select **Update**.
1. Select **Save**.
1. Select **Back**.

## Publish the template

1. Select the **Publish** button to make the template avilable for devices.

    ![](media/iot-central-template-publish.png)

<!-- :::image type="content" source="../media/iot-central-template-publish.png" alt-text="Screenshot of the pane for customizing an interface, with the Publish button."::: -->

## View your climate monitor device

1. On the left pane, select **Devices**, select the **Climate monitor** template, and then select your device.

1. To explore the device views, select the weather and pollution tabs.

    ![](media/iot-central-device-tabs.png)


## Notes on pollution

Pollutants produced by vehicle exhausts include carbon monoxide, hydrocarbons, nitrogen oxides, particles, volatile organic compounds and sulfur dioxide. Hydrocarbons and nitrogen oxides react with sunlight and warm temperatures to form ground-level ozone. Ground-level ozone, a main ingredient in smog, can cause upper respiratory problems and lung damage.