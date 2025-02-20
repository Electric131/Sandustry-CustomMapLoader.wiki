# Mod API
***Note: This page is for people intending to create a mod that uses data from the custom map loader***

## Globals

Globals are the best and only form you should use to access data. The globals can be accessed via `globalThis` and all of them are prefixed with `CML_`. (e.g. `globalThis.CML_mapData`)

### mapData

This object contains all of the data for the loaded map.

## Internal API

This API should be used sparingly, as it could cause issues with the mod.

### mapData

This API should ***never*** be called unless absolutely necessary. Such situations include if you need the mapData and it's for some reason unavailable through `globalThis`.