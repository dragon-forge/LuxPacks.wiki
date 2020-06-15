To get started, in `/.minecraft/luxpacks/` create a folder for your future lux pack. Let it be `PACK`

## Step 1
In `PACK`, create a new file `pack.json`, and put the following code inside it:
```
{
	"api": 1,
	"name": "Awesome Lux Pack!",
	"authors": [ "CoolDude" ],
	"description": "Awesome pack!",
	"dependencies": [ "forge@[14.23.5.2847,)", "minecraft" ]
}
```
Fill out what you need. The `api` property describes the API this pack was made for. This wiki shows the latest API version in action. (API v1)

## Step 2
The next step is optional, but adds 100% coolness to your pack: the icon! in your `PACK`, put `icon.png`, an image with 1:1 ratio, 128x128 in size.

## Step 3
After that, create `blocks.json` and `entities.json` (both are optional, you may create just one of them) in `PACK`'s folder.
Both jsons follow the deprecated standarts, that can be found here: [blocks](https://gist.github.com/Zeitheron/af88ef85b495532f309f5dd9986760cb) / [entities](https://gist.github.com/Zeitheron/d3da4b5f8891c90106c0dc6535357259).

## Step 4
After you're done with setting up lights, it's time to share your work!
To do that, simply select all files within `PACK`'s folder, and ZIP them. The resulting zip should contain all files in it's root. If that's true, then you can put that zip file in your `/.minecraft/luxpacks/` and enable in-game!



#### Small note: you can also enable the pack as a folder, there is no need to zip if you want to test. Also, if you want to see changes appear without having to re-enable the lux pack, simply run `/lux reload` in chat. All lux packs are going to reload.