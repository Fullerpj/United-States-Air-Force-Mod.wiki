This is an exhaustive guide on creating custom liveries using the USAF templates. This guide and template will take you through the entire process of creating a livery and building a basic patch mod to get it into the game, which you can upload to the steam workshop. It looks long but once setup, you can export and test liveries very quickly.

## 1. Setup Arma 3 Tools
Before starting, you will want to install the Arma 3 Tools so that you can convert textures into PAA format and build the PBO. It can either be found in your steam library in the Tools section or on the steam workshop:

https://store.steampowered.com/app/233800/Arma_3_Tools/

You shouldn’t need to set up a P drive or anything fancy if you’re only doing texture work. You’ll only use two programs in the Arma 3 Tools.

## 2. Editing the template
Open the template in your editor of choice. You will see layers with different colors. Let’s look at the F-35A template as an example.

![Layers](https://i.imgur.com/JfgW43B.png)

* Colors
  * Red - Don’t modify these layers, they contain shading and detail necessary to the model.
  * Green - Hide/show these layers to suit the needs of your livery
  * Blue - Modify/paint these layers to make your livery

* Editable Layers
  * UV - This shows the layout of the 3D model on the texture to assist with lining up elements. Hide before exporting your image.
  * Top Decals - Show/hide USAF Logos, Warning labels, etc.
  * Mid Elements - Show/hide trim, nose paint, etc
  * Design Goes Here - Add and paint various layers of your paint scheme

## 3. Exporting the Texture
### Export the image
Save/export your image as a .tga file. You can use any filename you like, but it must end in “_co”, just like the template.

If you are doing multiple liveries, replace “myLivery” with the name of this livery. You will reference this filename several times so keep it handy.

![photoshop save](https://i.imgur.com/cMtdAPi.png)

### Open in Texture Viewer
Run the Arma 3 Tools. In the dialog, open TexView 2.

![Texview](https://i.imgur.com/hCZLJh4.png)

Inside of Texview 2/Texture Viewer, open your .tga file. You can either use File > Open or just drag your image from explorer into the program.

### Save as PAA
Hit File > Save As or Ctrl+Shift+S. Edit the filename, **replacing .tga with .paa.**

![tga](https://i.imgur.com/SybiSML.png)

![paa](https://i.imgur.com/7ITOMzp.png)

Hit Save, and it’s ready to be packed into a mod.

If you have multiple liveries, rinse and repeat, changing myLivery to a unique name for that livery. It only has to be unique between the liveries in this mod.

## 4. Customizing the Config
### Copy the Template
* Go back to the root folder of the templates and find the Template PBO folder. This contains the config template you will customize.
* Create a copy of this folder and name it something unique and without spaces, such as YourName_F35A_Blue. This will be your PBO name and be used in the texture paths later.
* Copy your texture file(s) into this folder.
* Open config.cpp in a text editor like notepad or notepad++. (examples are from atom)

### CfgPatches
Customize the CfgPatches class. At the bare minimum, you must change the highlighted values.

![CfgPatches](https://i.imgur.com/zL1K79I.png)

* **Class** - This must be unique across all Arma mods that a player may use. A good starting point is [MyTag]_[ThisAircraft]_Liveries, which in my case would be Raynor_F35A_Liveries.
* **Name** - Pretty display name that will appear in the ingame addons menu, most people won’t see this.
* **Author** - Your name, most people won’t see this.
* **requiredAddons[]** - Super important. Must contain the CfgPatches classnames of all the aircraft which you are creating liveries for.

If I were also including liveries for the A-10, I would do this:
```c++
requiredAddons[] = { "USAF_F35A_C","USAF_A10_C" };
```
You can find a list of CfgPatches for all of our aircraft here: TODO

Again this is just the bare minimum. See the BI Wiki on further use of CfgPatches: https://community.bistudio.com/wiki/CfgPatches

## CfgVehicles