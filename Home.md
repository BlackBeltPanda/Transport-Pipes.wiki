![Transport-Pipes Logo](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/logo.png)

The Transport-Pipes plugin adds several different pipes into Minecraft. At the moment there are colored pipes, golden pipes, iron pipes, extraction pipes, void pipes, ice pipes and crafting pipes. Similar to the BuildCraft mod, these pipes can transport any kind of item. In the following wiki you will learn how to craft and use this pipes and what the difference between those pipe types is. Also some basic information about the plugin's commands and config is described.

## Dependencies

TransportPipes depends on ProtocolLib. In order for this plugin to work, make sure a recent version of ProtocolLib is installed on your server. You can download ProtocolLib here: https://www.spigotmc.org/resources/protocollib.1997

## Features

As explained above, you have to use different pipe types in different situations. Every pipe type and it's purpose is listed below:

* **Extraction Pipe**: This pipe is the only one which can extract items from container blocks. Container blocks are blocks which hold inventories: Chests, furnaces, hoppers, shulker boxes and so on. Extraction pipes connect with every other pipe and with container blocks. One extraction pipe only has one extract direction from where it extracts items. This direction is displayed by a different connection texture. You can change the extract direction as well as the extract condition by right-clicking the pipe with a wrench and choosing the desired option. The extract amount option allows you to extract either 1 item or 16 items in a single operation. You can filter which items get extracted by using the filter interface (explained in detail at the Golden Pipe section). Last but not least, the extract condition determines when to extract items. There are three extract conditions:
  * **Needs redstone**: The pipe only extracts items if it's powered with a redstone signal.
  * **Always extract**: The pipe always extracts items regardless of whether it's powered with redstone or not.
  * **Never extract**: The pipe never extracts items.

  Additionally, the Extraction Pipe has two Extract Modes:
  * **Direct**: Items will always take the same path at an intersection, except when coming back through the same intersection again.
  * **Round Robin**: Items will split evenly at each intersection.
* **Colored Pipe**: This is the simplest pipe. Its only purpose is to transport items. Nevertheless you can dye this kind of pipe. Different colored pipes behave the same but don't connect to each other. Therefore you can create complex pipe system without having to worry about leaving enough space between pipes. The white colored pipe has a special role: It is the default pipe and therefore connects to any other neighboring pipe.
* **Ice Pipe**: The Ice Pipe transports items in the same way as every other pipe does. The only difference is the transport speed. Ice Pipes transport items four times faster than other pipes.
* **Iron Pipe**: Iron Pipes are basically "One-Way-Pipes". Regardless of the direction an item comes from, it will always move into the desired output direction. You can change this output direction by right-clicking the pipe with a wrench. This output direction is marked by a yellow texture.
* **Void Pipe**: Void Pipes simply destroy all items which are moving inside them.
* **Crafting Pipe**: The Crafting Pipe gives you the possibility to automate crafting processes. After specifying a crafting recipe, all items going into this Pipe will be cached and the result item is going to be crafted as soon as enough ingredients are stored inside. By right-clicking this Pipe with a wrench, first you can define the output direction in which the crafted items will go, second you can see the cached items, used to craft the result item and last but not least you can define the crafting recipe.
* **Golden Pipe**: A Golden Pipe can sort items. Every output direction on the Golden Pipe has a specific color. By right-clicking this pipe with a wrench, a sorting inventory opens. You can put items in there to determine which items should go where. Every row in this inventory refers to an output direction of the Golden Pipe. The color indicates which row refers to which output direction. By clicking a color indicator (wool block) inside this inventory, you can change the filter mode and the filter strictness for this output direction. The filter strictness determines how strict to compare items when calculating the desired output direction for an incoming item and the filter mode gives information about how this filter should be applied.

There are the following filter modes:

* **Normal**: The default filter mode. It only accepts an item if it fits with at least one filter item inside this row
* **Inverted**: Compares items the same way as Normal filter mode but inverts the result which will block all items except the ones inside this filter row
* **Block all**: Simply blocks all items

There are the following filter strictness options:

* **Item material**: Only checks if the Material of the item fits with the filter comparison item (ignores metadata)
* **Item material and metadata**: Checks if the comparison item is exactly the same as the the checked item

In general, all pipes can put items into container blocks if they are connected to such but only extraction pipes can extract items from container blocks. Also as mentioned many times above, to configure pipes you need a wrench. The crafting recipe for the wrench is given below. The wrench can be used simply by right-clicking the desired pipe. You can, however, disable the wrench in the config. If disabled, you can simply right-click a pipe with an empty hand or non-block item. Do note, however, that this can be buggy due to vanilla limitations with clicking air with an empty hand, so you'll either need a block behind the pipe or you'll need to hold an item of some kind.

Every pipe can be obfuscated with a solid block, glass block, or glowstone by simply right-clicking the pipe with a block in hand. This will place the block at the pipe's location and therefore obfuscate it. Although an obfuscated pipe won't be visible in this state, it still works as normal. Therefore this obfuscation feature can be used to increase FPS in a complex pipe system. Just break the block as normal to undo the obfuscation. To simply reveal obfuscated pipes for a couple of seconds without disabling the obfuscation, just sneak+right-click with the wrench in hand.

You can also use the Wrench to block pipe connections. If you sneak+right-click on the side of a pipe with a Wrench, it will block that side from connecting with other pipes or containers. This is useful for running pipes in tight spaces. You can unblock the connection by simply sneak+right-clicking the same side of the pipe with a Wrench again.

## Crafting Recipes

Crafting recipes can be disabled in the config file which allows you to use any external "custom recipes" plugin to implement different recipes. Nevertheless the following recipes are the default ones:

### Colored Pipe:
![White Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/white.png)
![Colored Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/colors.gif)

### Golden Pipe:
![Golden Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/gold.png)

### Iron Pipe:
![Iron Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/iron.png)

### Extraction Pipe:
![Extraction Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/extraction.png)

### Ice Pipe:
![Ice Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/ice.png)

### Void Pipe:
![Void Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/void.png)

### Crafting Pipe:
![Crafting Pipe Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/crafting.png)

### Wrench:
![Wrench Recipe](https://raw.githubusercontent.com/BlackBeltPanda/Transport-Pipes/master/src/main/resources/wiki/recipes/wrench.png)