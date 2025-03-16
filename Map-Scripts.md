This page is up to date as of v3.0.3

# Map Scripts

Map scripts allow you to do incredible things with your map that simple image editing can't.

Scripts give you the power of javascript, similar to mods, to make changes to your map based on events.

_At least a basic understanding of Javascript, or the ability to use Google/ChatGPT, is highly recommended_

## helpers

`helpers` contains a few helper functions to simplify basic calculations.

### lerp

`lerp` takes 3 parameters: `amount`, `a`, and `b`.

`amount` must be a number between 0 and 1, and `lerp` will return a value, based on the percentage `amount`, between `a` and `b`.

### map

`map` takes 5 parameters: `number`, `inMin`, `inMax`, `outMin`, `outMax`.

This function maps `number` (from `inMin` to `inMax`) to the new range of `outMin` to `outMax`.

e.g. mapping 5, with `inMin` being 0 and `inMax` being 10, to the new range of outMin 0, outMax 100 would give 50.

### round

`round` takes 2 parameters: `number` and `precision`

This simply returns the number rounded to the specified precision.

`precision` should be a power of 10. e.g 10.527 rounded with precision 100 would give 10.53.

## spawnBlock

The `spawnBlock` method spawns a block such as a launcher or conveyor.

This function takes in an `x` and `y` in the form of pixel units and should be aligned to the 4x4 grid to work properly.

The function takes the `type` as the final argument, which accepts the name of the block in the form of its internal name.

_Tip: You can find the stored table by using `CML.internals.spawnBlockData.blocks` in the console_

## spawnParticle

The `spawnParticle` function allows you to spawn _particles_ such as water, gold, sand, etc.

It takes in the `x` and `y` of the pixel as well as the type.

_Tip: You can find the list of types by using `CML.internals.particles` in the console_

## spawnMovingParticle

The `spawnMovingParticle` function is very similar to `spawnParticle` but it spawns the particle with a set velocity.

This function takes in `x`, `y`, `velX`, `velY`, as well as the `type` as defined in `spawnParticle`.

_Note that velocity has to be suprisingly high to notice any effect, experiment starting with a velocity of 50 or 100_

## setElement

`setElement` is the internal function that spawning a particle uses, but it can also be used to set solid elements.

This function takes in the `x` and `y` as well as the `type` of the element.

If you want to spawn solid elements, `type` is just the name of the element.

_Tip: You can find the list of solids by using `CML.internals.solids` in the console_

## isPlaceable

`isPlaceable` simply returns true if a given pixel has no buildings or other particles and can be used if you don't want to override existing elements when spawning anything.

This function just takes in the `x` and `y` and returns true/false based on if that pixel is empty or not.

## revealFog

This function allows you to forcefully start the fog reveal process at a given x and y.

This function takes in only `x` and `y` and can be set on _ANY_ fog particle, even fog water or fog lava!

## playCinematic

`playCinematic` is one of the more advanced scriptAPI features, as it has a somewhat complex data structure.

For simplicity, I will give you a template of the datastructure as used with `playCinematic` and describe how to expand upon it.

```js
CML.scriptAPI.playCinematic({
	start: {
		x: 100,
		y: 320,
	},
	path: [
		{
			x: 1000,
			y: 320,
			easing: CML.scriptAPI.basicEasing.in_out,
			duration: 8000,
		},
	],
});
```

This example cinematic moves between the pixel coordinates `100, 320` and `1000, 320`. (A horizontal camera pan)

The `start` determines where the cinematic starts, and it will transition between each point after that. (i.e. Start -> Point1 -> Point2 -> etc)

Each `path` point has a duration which specifies how long it takes to transition from the previous point to the new point.

The `easing` function also allows you to write complicated easing behavior, but for simplicity you can check out the [basicEasing functions](https://github.com/Electric131/Sandustry-CustomMapLoader/wiki/Map-Scripts#basicEasing).

If you want more advanced behavior, you can write your own functions such as arrow functions. The only parameter given to easing functions is `t` which is the percent representing how far into the path it is. (e.g. if duration is 8s then t will be `1` after 8s)

## basicEasing

`basicEasing` is a collection of simple easing functions if you don't want to write your own.

### linear

Moves between two points at a _set speed_

Internal Expression: `(t) => t`

### in_out

Uses quadratic ease in out to transition between two points.

Internal Expression: `(t) => t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;`

### in_out_custom

Unlike the other easings, this is a function that must be called first before passing the result as an easing function.

This function allows you to change what parts of the transition are ease in or out respectively. (e.g. you can do first 25% ease in, 75% ease out)

This function takes in the percent that easeIn should take, and the rest will be ease out
