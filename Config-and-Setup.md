# Config and Setup
Configuration has been designed to be made easy to understand and handle with plenty of options to change and alter. Most settings are able to be changed in game with the settings menu that can be opened with **/en settings**.

## General
`check-for-updates` If true the plugin will check to see if there is a newer version available.

`notify-update-join` If true players with the permission _eternalnature.admnin_ or is op will receive a message if the current version is out of date.

## Global Settings
These are the core settings that are applied for all worlds on the server. 
```
global:
  auto-plant-saplings: true
  waterfalls: true
  falling-leaves: true
  hydration:
    enabled: true
    lose-from-walking: true
    cause-damage: true
  temperature:
    enabled: true
    cause-damage: true
    sprinting: true
    catch-fire: true
    sweat: true
    save-data: false
```

`auto-plant-saplings` If true saplings will have a chance to auto plant them self if left long enough.

`waterfalls` If true waterfall effects will be shown around waterfall like drops.

`falling-leaves` If true leaves will randomly spawn leaf particles, these particles do not affect interaction with blocks or entities.

### Hydration
`enabled` Sets if hydration is enabled.

`lose-from-walking` If true players will slowly lose hydration from walking around.

`cause-damage` If true players who have no hydration left will slowly be damaged.

### Temperature
`enabled` Sets if temperature is enabled. If disabled chunks will also not be calculated reducing server load.

`cause-damage` If true players who are really hot or cold will be slowly damaged.

`sprinting` If true players temperature will increase slightly when sprinting making them dehydrate slightly faster.

`catch-fire` If true players who are really hot will catch on fire.

`sweat` If true players will randomly sweat, increasing in frequency the hotter they become.

`save-data` If true chunk data will be saved to disk. Saving chunk data decreases processing time reducing the load on the server dramatically if players have already explored the area around them.