# In this unit, you'll install the software required for the Climate monitor

The following list outlines the steps you'll need to complete.

1. Install Visual Studio Code.
1. Install Python
1. Clone the Climate monitor repository.
1. Install required Python libraries
1. Generate API keys for Open Weather Map and Air Visual

## Install Visual Studio Code

Install the version of Visual Studio Code from the [download page](https://code.visualstudio.com/Download) that matches your computers operating system.

## Install Python

Download and install Python from the [Python download page](https://www.python.org/downloads/).

## Install the Git client

Download and install the [Git client](https://git-scm.com/downloads) application on your computer.

## Clone the Climate monitor Python solution

From a terminal window, clone the Climate monitor repo with the following command.

```bash
git clone https://github.com/gloveboxes/ClimateMonitorPython.git
```

## Install the Python library requirements

From a terminal window, go to the ClimateMonitorPython folder you cloned from GitHub. Run the following command to install the required Python libraries.

```bash
pip3 install -r requirements.txt
```

## Generate an Open Weather Map API Key

1. From your browswer navigate to [https://openweathermap.org/api](https://openweathermap.org/api)
1. Sign into Open Weather Map
1. Select **API** from the Open Weather Map main menu.
1. Subscribe to the Current Weather Data. Select the **Free** option, and select **Get API key**.
1. Repeat and subscribe to the Air Pollution API. Select the **Free** option, and select **Get API key**.
1. Select **API Keys** from the Open Weather Map site.
1. Cope the Open Weather Map API key somewhere safe as you will need this data when you start the Climate monitor.

## Generate an Air Visual API Key

1. From your browswer navigate to [https://www.iqair.com/au/air-pollution-data-api](https://www.iqair.com/au/air-pollution-data-api)
1. Login to the web site. 
1. Select **Get started**
1. Select **Community free**, **Start now**.
1. Cope the Air Visual API key somewhere safe as you will need this data when you start the Climate monitor.