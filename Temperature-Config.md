# Temperature Config

The temperature config is a simple way of handling the emission values for each block, biome, weather, equipment item and such. The values in here can be an exact name of the subject or a general match to encompass a group of items.

For example in biome `savanna` will also include `savanna_plateau` since they both contain savanna. Where `snowy_mountains` will override `mountains` since it's an exact match to a biome.

Visit the ([Biome List|Biome List]) page to see a list of all biome names.

```
biome:
  base: 13
  ocean: 10
  swamp: 17
  mountains: 0
  snowy_mountains: -5
  snowy: -10
  ice: -10
  savanna: 20

weather:
  clear: 0
  rain: -5
  thunder: -8
  
blocks:
  ice: -2
  torch: 40

armor:
  leather_helmet: 1
  leather_chestplate: 3
```