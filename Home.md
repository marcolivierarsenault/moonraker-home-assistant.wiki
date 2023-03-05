**Welcome to the moonraker-home-assistant wiki!**

Couple of specific item to help us assist you.

## Get a copy of your HA logs

We might want a copy of your HA logs to see issue with moonraker. 

Here is how to do it:
1. Open your Home Assistant
1. Click **Settings**
1. Click **Device & Services**
1. On the **Moonraker** tile, click **the 3 little dots (...)**
1. Click **Enable debug logging**
1. At this point Home Assistant it run for 5 min
1. (repeat up to step 5 (to go in the moonraker integration settings) 
1. Click **reload** (This should download your log file on your computer)
  * If not, Click **Disable debug logging**

Send the log back to us

## Go full debug Log
We might need advance logs, if so:
1. Change your home assistant configuration file. You have to open `configuration.yaml` and find the section about logger (if it exist, add the detail about moonraker, if it does not exist, create it. Make sure you set moonraker to `debug`
```yaml
# Example configuration.yaml entry
logger:
  default: info
  logs:
    custom_components.moonraker: debug
```
1. Restart Home Assistant.
1. Let it run for 5-10 min
1. Download logs. **Home Assistant** -> **Settings** -> **System** -> **Logs**
1. At the bottom of the page **Download Full Logs**
1. Send them to us


## Download the latest version of the code
We might ask you to confirm or update your Moonraker version
1. Open your Home Assistant
1. Click **Settings**
1. Click **HACS**
1. Click **Integration**
1. Select **Moonraker** integration
1. Top corner (left) you should see the version (either `0.2.0` or a series of letter and number)
![image](https://user-images.githubusercontent.com/2634090/222960004-7118651a-e5be-4991-8241-269f3520a924.png)
1. Click 3 little dots top right corner
1. Click **Redownload**
1. Select a specific version or `main` for the latest possible code
1. Click **Download**
1. Restart **HACS** (`HA Main Menu` -> `Developer Tools` -> `Restart`)


## Full reload of the integration
After some update, you need to completely delete the moonraker integration and reload your devices.
1. Open your Home Assistant
1. Click **Settings**
1. Click **HACS**
1. Click **Integration**
1. Select **Moonraker** integration
1. Select **Delete** 
1. Restart Home Assistant
1. After Reload, go back to **Integration** and re add all your printers

