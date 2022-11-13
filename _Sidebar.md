Documentation 0.0.6 (and below)

# Content Packs

## How to use conent packs?

If you're here just to learn how to use them, you've come to the right place.

* **Client & Server:** After the first start the folder "landofsignals" is created in the "config" folder. Put your signalpack in there and start the game. The pack will be loaded automatically. Please note that both server and client must have the pack.

***

## How to create content packs?

The first step to create your own content pack is to model your own signal. To do this, read the following information.

<details>
<summary><b>How do I model a signal?</b></summary>
<br>
Basically any program can be used that can export 3D models to an .obj file and any light base signal without movement is possible so far.
<br>
Here are some free examples:
<br>
<br>

**Simple free programs:**
<br>
Blockbench (blocky/boxy style)- https://blockbench.net/
<br>
MagicaVoxel (pixel/voxel style) - https://ephtracy.github.io/

**Advanced free programs:**
<br>
Blender (Any style) - https://www.blender.org/

**Principles**
<br>
The mod has a variable structure, so a signal consists of several parts, such as the base, the mast and the signal head. These can later be easily stacked on top of each other making it possible to adapt the signals to different railroad mods.

**3D model**
<br>
So, based on the principles of the mod, when modeling you should make sure that you divide the signal into several parts that you later place on top of each other in Minecraft.
Of course, this varies depending on what type of signal it is.

**Texture**
<br>
For a light signal, an extra texture must be created for each signal image that the signal should be able to display at the end. Means there is a standard texture e.g. red, which always shows the signal, then another texture in an extra folder which we call e.g. "green" with an extra texture for the same 3D model where the signal shows green.
<br>
Later, when adding the signal, the folder names are given where the different states the signal can show are located.
<br>
So the setup should look something like this:
<br>
![](https://i.imgur.com/LxciHEI.png)
<br>

### Attention all MagicaVoxel modelers
**How do I texture in MagicaVoxel?**
<br>
The texture files in MagicaVoxel consist of only one color palette. Therefore, it is important to assign each lamp on the signal its own texture area on the left. For each change of the color of a lamp, no completely different texture surface is taken, but exactly the one that was assigned at the beginning for the original texture. In the picture you can see well what is meant.
![](https://i.imgur.com/iKpE9iX.png)
<br>

**Export**
<br>
With MagicaVoxel it is not enough to just export the model as OBJ.
So that the signal can be loaded later in the game and it does not crash, the model must be given a group in the OBJ file.

Open the OBJ file with your favorite text editor (right click -> Open with -> Editor). Directly at the top mostly in line 3 and 4 you will find:
```
# group
o 
```
Enter anything after the o with a space in between, I always use all because this group reflects the whole 3D model.
At the end it should look like this:
```
# group
o all
```
![](https://i.imgur.com/zBTH7do.gif)

The file can be saved like this and now also be used for the mod :)
  
</details>

***

#### Now that you have an OBJ model of your signal and the textures ready, we can start creating the content pack.

**For a rough structure of the folder structure we have created a working example which you can edit as you like.** [Download](https://github.com/LandOfRails/LandOfSignals/raw/main/Resources/landofsignals/Example%20Pack.zip)
<br>
<br>
The pack is divided into several JSON files that are read by the mod to load the packs.
* Pay attention to the commas in the JSON formatting, there is no comma after the last element. That means if there is only one element in a list, there is no comma after it.
* The path ``assets/landofsignals/PACKNAME`` (PACKNAME replaced by your pack name consisting of lower case letters) must **NOT** be changed. The following path can be arbitrarily designed if desired.
* Please make sure not to use capital letters throughout the pack. (Capital letters may be used in the JSON files in certain properties). Underscores can be used to separate words.

1. ``landofsignals.json`` The name of this JSON must **NOT** be changed.
```json
{
	"name": "Example Pack", Enter the name of your pack here
	"packversion": "0.1", Specify the current version of the pack here
	"author": "MarkenJaden", Enter the name of the creator of the pack here
	"signals": [ Enter here the paths to the 2nd JSON file
		"assets/landofsignals/examplepack/examplesignal1/examplesignal.json",
		"assets/landofsignals/examplepack/examplesignal2/examplesignal.json"
	]
}
```
2. ``can_be_chosen_freely.json`` Contains all parts/blocks that make up the individual signal at the end.
```json
{
	"name": "Exmaple signal", Enter the name of the signal here
	"signalparts": [ Enter the individual paths to the JSON of the components/blocks that make up the signal at the end here
		"assets/landofsignals/examplepack/examplesignal1/example_signalpart_base/exampleconfig.json",
		"assets/landofsignals/examplepack/examplesignal1/example_signalpart_mast/exampleconfig.json",
		"assets/landofsignals/examplepack/examplesignal1/example_signalpart_head/exampleconfig.json"
	]
}
```
3. Exact settings for the final block that comes into game
``` json
{
	"id": "example_id_1", Unique ID of the part. This must NOT be changed once set and used and must not contain any uppercase letters.
	"name": "Example Block and Item Name", Freely selectable name of the item ingame
	"model": "examplepack/examplesignal1/example_signalpart_base/sperrsignal_sh0_bauart_1951.obj", Path to the .obj file. Please note: This path always starts from the PACKNAME (see above).
	"translation": [ Block offset
		0.77, X
		-1.2, Y
		0.77 Z
	],
	"itemTranslation": [ Item offset (Mostly the same as block offset)
		0.5, X
		-0.9, Y
		0.5 Z
	],
	"scaling": [ Scaling of the model so that it fits best in the world
		0.63, X
		0.63, Y
		0.63 Z
	],
	"states": [ Signal images that the signal can display (folder names with the textures (see example pack))
		"white",
		"off"
	]
}
```

Once you are done you can compress the folder ``assets`` and the ``landofsignals.json`` into a .zip file (Windows: select both files -> right click -> send to -> ZIP compressed folder). The name of the ZIP folder doesn`t matter in principle, but should ideally be the name of your pack.

**You are ready to go :)**

If you want to share your pack feel free to share it on our [Discord](https://discord.gg/ykAqHKYjVM). For this you need the modeler role, just write to MarkenJaden#7787.