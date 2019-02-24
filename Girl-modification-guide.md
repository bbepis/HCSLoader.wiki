HCSLoader girl modification guide
===

If you haven't already, read the addition guide as it covers a lot of concepts used here.

Currently, only changing outfits and hairstyles are supported with modifications. If you want to change the icon, you can use the same icon naming scheme (`icon{index}.png`) to replace existing icons.

Instead of using `addgirl.json`, we use `editgirl.json` to signify a modification.

## JSON Template

```json
{
	"CharacterName": "Tiffany",
	
	"ReplacementOutfits" : {
		"1" : {
			"name": "Cool Dude",
			"file": "part_OUTFIT_15.png",
			"x": 944,
			"y": 498
		}
	},
	
	"ReplacementHairstyles" : {
		"2" : {
			"name": "Red Dead Redemption",
			"front": {
				"file": "part_FRONTHAIR_0.png",
				"x": 925,
				"y": 200
			},
			"back": {
				"file": "part_BACKHAIR_28.png",
				"x": 949,
				"y": 322
			},
			"shadow": {
				"file": "part_HAIRSHADOW_22.png",
				"x": 955,
				"y": 255
			}
		}
	}
}
```

The structure for a modification json is much simpler than an addition one, and mainly makes use of parts.

#### CharacterName
The name of the character you are replacing parts on. Must match a girl that already exists, or has been added in a prior addition mod.

#### ReplacementOutfits
This is a dictionary, with the key being the outfit number you are replacing (1 to 5).

The values are the same as a part from an addition mod, with the `name` key specifying the outfit name. The name key is not required, if it's not specified it will just retain the original outfit name.

#### ReplacementHairstyles
Almost identical to `ReplacementOutfits`, however there are multiple parts available for replacement (`front`, `back` and `shadow`). 

These correspond to the `FRONTHAIR`, `BACKHAIR` and `HAIRSHADOW` part types respectively. None are required, but the structure must be adhered to if you wish to override any of them.