**Welcome to the GGPI wiki page!**

You'll find here more informations on how to use the GGPI datapack and its props packs.

- [Use the datapack](https://github.com/geegaz/GGPI/wiki/GGPI#use-the-datapack)
  - [Prop Placer](https://github.com/geegaz/GGPI/wiki/GGPI#prop-placer)
  - [Prop Eraser](https://github.com/geegaz/GGPI/wiki/GGPI#prop-eraser)
- [Use props packs](https://github.com/geegaz/GGPI/wiki/GGPI#use-props-packs)
  - [Using the template](https://github.com/geegaz/GGPI/wiki/GGPI#using-the-template)
  - [Creating a props pack](https://github.com/geegaz/GGPI/wiki/GGPI#creating-a-props-pack)
    - [Setting up your model](https://github.com/geegaz/GGPI/wiki/GGPI#setting-up-your-model)
    - [Getting the prop](https://github.com/geegaz/GGPI/wiki/GGPI#getting-the-prop)



# Use the datapack
GGPI relies on a main datapack (the repository you're viewing) to actually place models. 
This datapack adds 2 items, one for placing props and the other to erase props. To get them, use
```
/loot give @s loot geegaz:ggpi/items/prop_placer
/loot give @s loot geegaz:ggpi/items/prop_eraser
```

## Prop Placer
To place a prop, use the Prop Placer with the prop in the other hand.
- **Right click:** place prop
- **Shift-Right click:** place prop aligned to the block

## Prop Eraser
To erase a prop, aim at a it and use the Prop Eraser. Note that a prop's hitbox is usually located around the bottom of the model.

If you made a mistake and erased the wrong prop, you can undo the last erases by shift-clicking with the Prop Eraser. Your last erases are forgotten if you leave the world / server.
- **Right click:** erase prop
- **Shift-Right click:** undo erase prop



# Use props packs
However, this datapack has no use without **props packs**. They are resourcepacks needed to display 3D models properly as props, and can come with a datapack to get the props items more easily.

## Using the template

Creating a props pack from scratch can be a tedious task and takes a lot of time. Fortunately, there is a [template pack](https://github.com/geegaz/GGPIPropsPack) available to skip most of the most boring, long and repetitive steps. To create your own props pack, I'd recommend using it instead of starting from scratch.

The template already contains a base model to use as a parent, which has the display properties setup. Simply add `"parent": "prop/template/base"` to your model so you don't have to write the display properties. When the model is finished, put into the `prop` folder. 

Once you feel satisfied with your models, just run the script at the root of your prop pack. It will do 2 things:
- Generate the custom model data for each model in the `prop` folder into the clay ball model.
- Create a `data` folder with the loot tables for every prop, thus allowing the prop pack to be used as a datapack. This will also create a namespace using the name of the root folder, and an advancement for the "installed datapacks" tab ([see the advancement datapack convention](https://mc-datapacks.github.io/en/conventions/datapack_advancement.html))

To use the pack as a datapack too, copy it into the datapacks folder of your world and either re-join the world or type `/reload` ingame. If you were sucessful, the pack should appear in the "installed datapack" advancement tab alongside GGPI.

From there, the props can be retrieved by using the commands:
```
/loot give @s loot <namespace>:ggpi/items/props/all_props
/loot spawn ~ ~ ~ loot <namespace>:ggpi/items/props/all_props
```
or `/loot give @s loot <namespace>:ggpi/items/props/<prop_name>` for only one prop.

[Template pack available here](https://github.com/geegaz/GGPIPropsPack)

## Creating a props pack
For finer control over your props, you might want to create them from scratch. If that's the case, this next section is for you.

The next part is going to assume you have created a base resourcepacks and .json model, and will not walk you through the basics of resourcepack creation ([check this tutorial on resourcepack creation](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack)).

1. ### Setting up your model

Once you have a model ready to use in a resourcepack, you will need to modify its display properties so it appears right when placed as a prop. The props are displayed on the head of a small armor stand, so they can appear smaller and too high when placed. Here is the display property to make a 16x16 cube model appear as a full block when placed as a prop:

```json
"display": {
	"head": {
		"translation": [-0.01, -14.65, -0.01],
		"scale": [2.292, 2.292, 2.292]
	}
}
```

After your model is setup, you will need to choose a vanilla item to which you will add custom model data so it can display your model. Add a predicate to the overrides of this model and give it the path to your custom prop model and a custom model data you will use ([see this post on Planet Minecraft for more informations on custom model data](https://www.planetminecraft.com/forums/communities/texturing/new-1-14-custom-item-models-tuto-578834/)):
```json
"overrides": [
	{
		"predicate": {
			"custom_model_data": 1234567
		},
		"model": "path/to/your/model"
	}
]
```

Your model is now ready to be used as a prop !

2. ### Getting the prop

Once ingame, activate the resourcepack and give yourself the prop with the following command:
```
/give @s minecraft:<item_name>{CustomModelData:1234567,ctc:{traits:["prop"]},display:{Name:"Prop Name"}}
```
Replace `<item_name>` with the item you used as a base for your custom model data, put the right `CustomModelData` and change the displayed name to have the right prop name.

If you executed these steps right, you should now have a prop ready to be placed !
