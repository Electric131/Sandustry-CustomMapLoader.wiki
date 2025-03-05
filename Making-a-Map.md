# Making a Map

This guide covers what you'll need to know in order to make a map, up to date as of v2.1.0.

## What is a map?

A map, in the context of this mod, is a folder containing the pngs the game needs, as well as an optional meta.json file. You can find a template map to work off [here](https://github.com/Electric131/Sandustry-CustomMapLoader/releases/latest/download/template.zip) and you can check out [this section](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Making-a-Map#map-pngs) to see what each file does.

## Map PNGs
### General Knowledge

All images, must match the dimensions of `map_blueprint_playtest.png` otherwise the game will not load the map.

Maps must have a background of bedrock or other material to prevent moving particles from touching the map border otherwise the game physics will break.

The default/base map (known as a 1x map) is 1280 x 1280 pixels.

All images must be squares otherwise the game will not load them.

It is also **very important** that every image has no anti-aliasing as this will break the singular pixel and specific color nature of the map images. The only exception to this would be the fog image, as it uses the opacity of the pixels to create a fade in/out effect.

### map_blueprint_playtest.png

This is the main image the game uses. It determines what the world will look like through the use of color-coded pixels.

This image can be scaled to any size, however it **must** remain a square. The custom map will fail to load if it is not a square. The official custom map size limit is 3x the width and height of the base map (3840x3840). Although the game will *technically* allow you to go past this limit, it may not load for some people and can result in not being able to see above ground. If your map exceeds this 3x size limit, users will be notified and warned of this potential instability before loading a save with the map.

You can find the list of usable tiles and their colors [here](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Making-a-Map/_edit#colors).

Along with the basic terrain, you also need to place a single red (0xff0000) pixel for the starting collector box. ***It is very important this pixel is aligned to the tile grid otherwise it will not work, the easiest way to check this is to make sure the pixel x and y are multiples of 4.***

### fog_playtest.png

This image controls the fog layer the player sees when above ground. This image tends to be 4x the width and height of the map to give it more detail, and it should fade out near the surface. The image must be black with opacity, where the opacity allows the image to fade out (check out the example map if you need a reference).

The game seems to accept this image even if it's not 4x the width and height of the map, and has been tested down to the same size as the map. *This is the lowest size I would recommend going.* (e.g. if your custom map is 2560 x 2560, the fog at 4x should be 10240 x 10240)

I have not tested it, but I would recommend only scaling the fog image by whole numbers (ie. 4x, 3x, 2x, or 1x). 

### map_blueprint_playtest_lights.png

One of the simpler files, each pixel represents the color of a light.

### map_blueprint_playtest_sensors.png

This file is also very simple, it consists of only two pixels dictating where to spawn the artifacts. The artifact colors are 0xff0000 and 0xffff00 for artifacts 1 and 2 respectively.

### map_blueprint_playtest_authorization.png

This image determines the regions that the player's actions are limited. The colors include 0xff0000, 0xffff00, and 0xffffff. Each color gets less restrictive, with the first (red) blocking `Jetpack, Grabbing, Building, and Flamethrower`, the second (yellow) blocking `Building, Grabbing, and Flamethrower`, and the third one (white) is the least restrictive and only blocks building.

These colors can be painted in any shape and when the player enters the region the corresponding restrictions will be applied.

## meta.json

`meta.json` is a custom file created specifically for the map loader. Unlike every other file, which simply override the original files, meta.json is not used by the base game and it's data is only important to the map loader.

The meta.json allows you to override values such as the player's spawn location or the unstuck teleport location.

As the name would imply, meta.json is in a JSON structure. meta.json is ***NOT*** a required file and if not present will use the default values. Similarly, if any properties of the meta.json are missing, the default values will be used instead. This allows you to only modify certain properties such as only changing the player spawn x but not the y.

*Note that some properties may require all properties to be specified if provided, and will not use defaults if any of their properties is provided. (ie. if you provide one property, you must provide them all)*

Here's an example format of a *modified* meta.json file:

```json
{
	"spawn": {
		"x": 488
	},
	"unstuck": {
		"x": 488,
		"y": 615
	},
	"introSequence": {
		"1500": "boostup",
		"3800": "endboost",
		"4000": "end"
	},
	"parallaxOffset": 100
}
```

### Useful Tips

All properties of the meta.json are loaded when a map is loaded, but after that they can be changed during runtime. Most properties values are read in realtime and you can view the effects in game by running `globalThis.CML_mapData.meta.[property] = [value]` and see the effects. (ex. `globalThis.CML_mapData.meta.parallaxOffset = 100` and you should see the parallax background shift up.

### Properties

#### spawn

The spawn override has two properties, x and y. This modifies where the player is spawned at the beginning of the intro sequence.

Example:
```json
"spawn": {
	"x": 488,
	"y": 300
}
```


#### unstuck

The unstuck override has two properties, x and y. This modifies where the player is teleported when clicking the unstuck button.

Example:
```json
"unstuck": {
	"x": 488,
	"y": 615
}
```


#### introSequence

The introSequence override allows you to change the landing sequence when starting a new save. The sequence is a dictionary (key-value pair) where the keys are the time, in milliseconds, of the event and the value is the event/action itself.

The introSequence has a max time of 8 seconds, after which the sequence will automatically be ended.

***Requires entire table to be specified and will not use the defaults if property is present.***

The valid actions include the following:
- boostup : Sets the players boost to go up
- boostslow : Sets the players boost to slowly descend
- endboost : Disables the players boost
- end : Ends the intro sequence and proceeds to the tutorial

Example:
```json
"introSequence": {
	"1500": "boostup",
	"3800": "endboost",
	"4000": "end"
}
```

#### parallaxOffset

The parallaxOffset overrides allows you to shift the parallax background vertically. You may have to play around with this number and see it's effects in game. (Check out [modifying properties at runtime](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Making-a-Map/#useful-tips))

The offset is a positive number to shift up, and a negative number to shift down.

Example:
```json
"parallaxOffset": 100
```

#### yLimit

The yLimit override allows you to change the max y level the player can go to. This effect may look weird since the map wraps vertically, so I advise against changing it.

This offset has two properties, hard and soft. The hard limit fully restricts the players movement by teleporting them back if they go above it. The soft limit pushes the player back down if they pass it as well as preventing them from using their jetpack.

These values are in player units, which are more precise than pixels. Check out how to [find player y](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Making-a-Map/#finding-player-y).

Example:
```json
"yLimit": {
	"hard": 550,
	"soft": 600,
}
```


#### fog

The fog override allows you to change the fog effect when the player is underground. This override has 4 parameters: startY, endY, max, and min. The startY determines where the linear transition will start, and the endY determines where the transition will end. ([Finding player y](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Making-a-Map/#finding-player-y))

The max and min values determine the max and min light size. (The default is max of 700 and min of 200)

If the player is above the startY, their light will be at max. If the player is below the endY, their light will be at min. If the player is inbetween these values, the light size will linearly transition between the max and min as the player goes deeper.

Example:
```json
"fog": {
	"startY": 2400,
	"endY": 4200,
	"max": 1200,
	"min": 200,
}
```

#### colors

The colors override allows you to change the RGB value of any tile. Most particles cannot be spawned yet, due to a limitation not allowing them to be hidden if covered by the fog.

Each value in the colors override is optional, and any specified tiles will override their default color.

Some general tips:
- Tiles with "Fog" are hidden until revealed, and generally need to be placed next to a basic `Fog` tile to be revealed.
- Tiles with "Cave" have the basic dirt / SandSoil background - most other tiles have no background (minor exceptions, see table below)

You can refer to the table below for more information about each tile, its color, and extra information if applicable.

*Note: I did take some creative liberties since some of the tiles are repeated with different colors, so I named some based on their condition*

| Name | Default Color | Extra Info |
| --- | --- | --- |
| Empty | (255, 255, 255) / 0xffffff | N/A |
| Bedrock | (170, 170, 170) / 0xaaaaaa | N/A |
| SurfaceWater | (102, 0, 255) / 0x6600ff | Spawns water that is always visible |
| Ice | (102, 204, 255) / 0x66ccff | N/A |
| RevealedFog | (153, 0, 0) / 0x990000 | Like a mix between Fog and Empty, has dirt background but is the same as Empty |
| CaveSandsoil | (0, 0, 0) / 0x000000 | The SandSoil you know and love, has the classic dirt background |
| Grass | (0, 255, 0) / 0x00ff00 | N/A |
| Moss | (0, 224, 0) / 0x00e000 | N/A |
| Divider | (0, 102, 0) / 0x006600 | Those strange walls in the artifact rooms that burn |
| SporeSoil | (255, 255, 0) / 0xffff00 | Soil that drops spores.. what else do you want from me? |
| FreezingIce | (204, 255, 255) / 0xccffff | Freezing ice but bedrock background |
| CaveFreezingIce | (153, 255, 255) / 0x99ffff | Regular freezing ice with the dirt background |
| Fog | (153, 51, 0) / 0x993300 | Reveals neighboring fog particles when broken - includes other particles with 'fog' in their name |
| JetpackFog | (255, 0, 153) / 0xff0099 | Just a fancy background used to show jetpack is disabled |
| JetpackFogWater | (102, 102, 255) / 0x6666ff | Same as JetpackFog, just also spawns FogWater |
| BedrockFog | (102, 102, 102) / 0x666666 | Not the best name, but it's just Fog with a dark background |
| FogWater | (153, 102, 255) / 0x9966ff | Spawns water only when revealed |
| FogLava | (255, 102, 0) / 0xff6600 | Spawns lava only when revealed |
| Fluxite | (175, 0, 224) / 0xaf00e0 | N/A |
| RedsandSoil | (255, 85, 0) / 0xff5500 | N/A |
| Crackstone | (205, 139, 139) / 0xcd8b8b | N/A |
| DarkFog | (51, 51, 51) / 0x333333 | Also poorly named, it's BedrockFog .. but lighter ;) |
| SandSoil | (0, 0, 255) / 0x0000ff | SandSoil but no dirt background.. why Lantto |
| Scoria | (38, 0, 0) / 0x260000 | N/A |
| GoldSoil | (127, 127, 0) / 0x7f7f00 | N/A |

Example:
```json
"colors": {
	"Grass": "0, 110, 0",
	"Moss": "0, 0, 0"
}
```

## Map Making Tips and Tricks

### Finding player Y

Manual Method: Fly around then run `gameInstance.state.store.player.y` in the console.

Math Method (Using only the map image): Find the pixel y in your map image, then calculate: `([pixel y]) * 4) - 30` (Note this formula gives the y of the player if they are **standing** on this pixel)

### Creating the fog in fog_playtest.png

To avoid doing work by hand, you can look into my other project [Sandustry Light Spreader](https://github.com/Electric131/Sandustry-LightSpreader) which generates the fog texture from map_blueprint_playtest.png.