To get started, in `/.minecraft/luxpacks/` create a folder for your future lux pack.

Then create a new file `pack.json`, and put the following code inside it:
```
{
	"api": 1,
	"name": "Awesome Lux Pack!",
	"authors": [ "CoolDude" ],
	"description": "Awesome pack!",
	"dependencies": [ "forge@[14.23.5.2847,)", "minecraft" ]
}
```
Fill out what you need. The `api` property describes the API this pack was made for. This wiki shows the latest API version in action.