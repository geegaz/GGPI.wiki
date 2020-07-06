**Welcome to the GGPI wiki page!**

You'll find here more informations on how to use the GGPI datapack and its props packs.

- [Use the datapack](https://github.com/geegaz/GGPI/wiki/GGPI#use-the-datapack)
  - [Prop Placer](https://github.com/geegaz/GGPI/wiki/GGPI#prop-placer)
  - [Prop Eraser](https://github.com/geegaz/GGPI/wiki/GGPI#prop-eraser)
- [Use props packs](https://github.com/geegaz/GGPI/wiki/GGPI#use-props-packs)
  - []()
  - []()

## Use the datapack
GGPI relies on a main datapack (the repository you're viewing) to actually place models. 
This datapack adds 2 items, one for placing props and the other to erase props. To get them, use
```
/loot give @s loot geegaz:ggpi/items/prop_placer
/loot give @s loot geegaz:ggpi/items/prop_eraser
```

### Prop Placer
To place a prop, use the Prop Placer with the prop in the other hand.
- **Right click:** place prop
- **Shift-Right click:** place prop aligned to the block

### Prop Eraser
To erase a prop, aim at a prop and use the Prop Eraser. Note that a prop's hitbox is usually located around the bottom of the model.

If you made a mistake and erased the wrong prop, you can undo the last erases by shift-clicking with the Prop Eraser. Your last erases are forgotten if you leave the world / server.
- **Right click:** erase prop
- **Shift-Right click:** undo erase prop

## Props Packs
However, this datapack has no use without props packs. They are resourcepacks needed to display 3D models properly as props, that can come with a datapack to get the props items more easily.

Thankfully, there is a [template pack](https://github.com/geegaz/GGPIPropsPack) available. To create your own props pack, I'd recommend starting from this.