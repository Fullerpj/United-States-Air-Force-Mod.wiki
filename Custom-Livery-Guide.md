This is an exhaustive guide on creating custom liveries using the USAF templates. This guide and template will take you through the entire process of creating a livery and customizing the patch template to get it into the game, which you can then upload to the steam workshop. It looks long but once setup, you can export and test liveries very quickly.

## 1. Setup Arma 3 Tools
Before starting, you will want to install the Arma 3 Tools so that you can convert textures into PAA format and build the PBO. It can either be found in your steam library in the Tools section or on the steam workshop:

https://store.steampowered.com/app/233800/Arma_3_Tools/

You shouldn’t need to set up a P drive or anything fancy if you’re only doing texture work. You’ll only use two small utilities in the Arma 3 Tools, TexView 2 and Addon Builder.

## 1b. Setup Directories
In the root Templates folder, you have two folders, PBOs and @Modfolder. PBOs is fine where it is, but @Modfolder 

### Template PBOs
![copy pbo](https://i.imgur.com/AowH0UV.png)
![copy pbo 2](https://i.imgur.com/bXlDgsL.png)


## 2. Editing the template
Open the template in your editor of choice. If you're in Photoshop, you will see layers with different colors. Let’s look at the F-35A template as an example.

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

Next we'll build the mod to 

## 4. Customizing the Config
### Copy the Template
* Go back to the root folder of the templates and find the template PBO folder for this aircraft. This contains the config template you will customize.
* Create a copy of this folder and name it something unique and without spaces, such as YourName_F35A_Blue. This will be your PBO name and be used in the texture paths later.
* Copy your texture file(s) into this folder.
* Open config.cpp in a text editor like notepad or notepad++. (examples are from atom)

### CfgPatches
Customize the CfgPatches class. At the bare minimum, you must change the highlighted values.

![CfgPatches](https://i.imgur.com/4fLVaoc.png)

* **Class** - This must be unique across all Arma mods that a player may use. A good starting point is [MyTag]_[ThisAircraft]_Liveries, which in my case would be Raynor_F35A_Liveries.
* **Name** - Pretty display name that will appear in the ingame addons menu, most people won’t see this.
* **Author** - Your name, most people won’t see this.

Again this is just the bare minimum. See the BI Wiki on further use of CfgPatches: https://community.bistudio.com/wiki/CfgPatches

## CfgVehicles
The CfgVehicles entry is long but actually quite simple. 

### Class
* **class MyLivery** - Change MyLivery to a unique name for this livery without spaces. Must be unique among all liveries for this aircraft.
* **author** - Your name. Will appear when selecting the livery.
* **displayName** - This liveries name as it will appear in the list.
```c++
        class TextureSources
        {
            class MyLivery
            {
                author = "Your Name";
                displayName = "Your Livery Name";
```

### textures[]
This is where the rubber meets the road. In Arma, models can have texture "slots". textures[] tells the game what texture is placed in each slot when this livery is loaded. Convention dictates the first slot is the "camo" or main body texture, but some vehicles have 2-3 fuselage textures to avoid one massive texture.

```c++
                textures[] = {
                    "\F35A_PBO_Template\f35a_myLivery_co.paa", //Customize
                    
                    // Do not remove these!
                    "","","","","","","","","","","","","","","",
                    
                    "", //"front_logo", Squadron logo
                    "", //"tail_art", (Banner above base letters)
                    
                    //"tail_logo",
                    // acc_ca, acc_dark_ca, aetc_ca, aetc_dark_ca
                    "usaf_main\data\tail\acc_ca.paa",
                    
                    // Base EG
                    LETTER(e),LETTER(g),
                    
                    // Squadron 58 FS
                    NUMBER(5), NUMBER(8), "", LETTER(f), LETTER(s),
                    
                    // Serial 08-0746
                    FY(08), NUMBER(0), NUMBER(7), NUMBER(4), NUMBER(6)
                };
```
Line by line breakdown:
* `"\F35A_PBO_Template\f35a_myLivery_co.paa"` - The primary camo texture. This path is your PBO name + the path to the texture inside it. 
* `"","","","",...` - These are texture slots used for other things like the screens in the cockpit. Do not remove these.
* `"", //"front_logo", Squadron logo` - On the F-35, the logo on the front intake, usually the squadron logo.
* `"", //"tail_art",` - Small banner above the base letters
* `"usaf_main\data\tail\acc_ca.paa",` - Which command the aircraft is under, you can see included options for acc/aetc.
* `LETTER(e),LETTER(g), // Base EG` - The base letters. Macros to our characters have been included to make things easier, but you could use your own if you want.
* `NUMBER(5), NUMBER(8), "", LETTER(f), LETTER(s), // Squadron 58 FS` - To leave a slot blank, just use an empty string.
* `FY(08), NUMBER(0), NUMBER(7), NUMBER(4), NUMBER(6)` - Make sure you use two digits on the FY

### factions[]
```c++
factions[] = {"USAF","BLU_F"};
```
If you would like to limit your livery being available to only certain factions, you can add this line.
You can find a list of factions here: https://community.bistudio.com/wiki/faction

### materials[]
```c++
                materials[] = {
                    // Select only one!
                    "usaf_f35a\data\f_35c_ext_1.rvmat" // Default
                    //"usaf_f35a\data\f_35c_ext_1_matte.rvmat" // Lower gloss, with trim
                    //"usaf_f35a\data\f_35c_ext_1_notrim.rvmat" // Normal gloss, no trim
                    //"usaf_f35a\data\f_35c_ext_1_notrim_matte.rvmat" // Lower gloss, no trim
                };
```

This section will list alternate materials, if any are available. Make sure to leave the default active even if you don't want to change it.
This option also allows you to make your own, if you wanted a custom smdi or something.
(Not yet finished)

## Packing the PBO
Before the Arma launcher can load the mod, it has to know where the mod is. Oddly enough, the launcher doesn't watch the Arma 3 folder by default, so you may not have this set.

### Adding the watched folder
Run the Arma 3 Launcher. Hit the `Options` button at the top right, and select `Launcher Options`. Switch to the `Mods Options` tab. Under `Watched Folders` hit `Add 'Arma 3' Folder`. You should then see your Arma 3 folder in the list:

![arma 3 folder](https://i.imgur.com/j3i32ut.png)

### Addon Builder File List
Run Arma 3 Tools and select Addon Builder.

![addon builder](https://i.imgur.com/JvEi4nO.png)

Hit Options. In the first text field `List of files to copy directly`, delete everything and copy and paste this entire line and hit OK:
```
*.p3d;*.pac;*.paa;*.rtm;*.sqf;*.sqs;*.bikb;*.fsm;*.wss;*.ogg;*.wav;*.fxy;*.csv;*.html;*.lip;*.txt;*.wrp;*.bisurf;*.xml;*.rvmat;*.hpp;*.jpg;*.h
```
### Source Directory
Set Addon Source Directory to your copied PBO template. You can hit the ellipsis button on the right but I prefer to just copy and paste the path from explorer. You will know the path is valid when the border turns yellow.

![source](https://i.imgur.com/LG7TTr6.png)

### Destination Directory
Set Destination Directory to your copied PBO template. You can hit the ellipsis button on the right but I prefer to just copy and paste the path from explorer.

And you should now have your livery ingame!

![ingame](https://i.imgur.com/ZvgV21A.png)