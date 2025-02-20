This guide covers what you'll need to know in order to make a map, up to date as of v1.1.1.

# THIS PAGE IS WIP

## What is a map?

A map in the context of this mod is a folder containing the pngs the game needs, as well as an optional meta.json file. You can find a template map to work off [here](https://github.com/Electric131/Sandustry-CustomMapLoader/releases/latest/download/template.zip) and you can check out [this section]() to see what each file does.

## Basic Map Guidelines


## Map PNGs
### map_blueprint_playtest.png

This is the main image the game uses. It determines what the world will look like through the use of color-coded pixels.

This image can be scaled to any size, however it **must** remain a square. The map will fail to load if it is not a square. The official limit is 3x width and height (3840x3840) however you *technically* can go past this, but it may not load for some people and can result in not being able to see above ground. If your map exceeds this 3x limit, players will be notified and warned of this potential instability.

### fog_playtest.png

This image controls the fog layer the player sees when above ground. This image tends to be 4x the width and height of the map to give it more detail, and it should fade out near the surface. The image must be black with opacity, where the opacity will allow the image to fade out (check out the example if you want a reference).

The game seems to accept this image even if it's not 4x the width and height of the map, and has been tested down to the same size as the map. *This is the lowest size I would recommend going.*

### map_blueprint_lights.png

