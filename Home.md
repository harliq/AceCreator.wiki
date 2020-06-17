# AceCreator Wiki

### AceCreator is a Decal Plugin to help with creating content on ACE
![](https://github.com/harliq/AceCreator/blob/master/docs/images/ContentTab.png)

## To Install
1. Compile the DLL or download the AceCreator.dll from [Releases (click here)](https://github.com/harliq/AceCreator/releases). 
1. Put AceCreator.dll in a folder, add it to Decal, load client. 
1. Then set your paths to your servers Content Folders and click save paths. Will create an acecreator.ini in the same folder as the AceCreator.dll. You can also set the paths in the acecreator.ini.  You can open the file by clicking the Open .ini button on the Paths Tab.
## Using
Using Ace Creator is basically the same way you would with the command line.  If you want to import a file, select the file from the drop down list, and click Import.  If you wish to edit the file, if you click Edit SQL/JSON, it will open the file in your default editor for that type of file.
### Importing
When you import a file, it auto populates the WCID field.  In doing so you can create the item quickly, by clicking one of the following buttons. 
* Create Button - Creates the item on the ground in front of you
* Create Inv. - Creates the item in your inventory (if it's allowed).
* Create Inst. - Creates the item in a new Landblock instance.
### Exporting
If you wish to export a weenie, you can type in the WCID in the Export WCID field, then click the export JSON/SQL Button.  Also, if you click on an item in the environment, and click GetInfo, it will auto-populate the those WCID fields automatically.
### Other Features
There are several other features/buttons.  
* Lookup Selected on Yotes - Just like it sounds, when you click this button it will open your default browser and look up the selected item on Optim Shi's Asheron's Call Wonder Emporium.
* Lookup Selected PCAPs Export - Clicking this button will open your default browser and lookup the selected item on the PCAPs weenie repo.
* Remove Instance - If you created an item with Create Instance, this will remove the item from the world.
* My Location - This will give you the /loc of where you currently are in the world.  Also, all locations are saved to a file named AceCreator Locations.txt, in the folder location %UserProfile%\Documents\Decal Plugins\AceContentCreator
* Delete Selected - This will delete the selected item from the world
* Refresh File Lists - Clicking Button will refresh the files in your drop down lists (for example if you add files outside of the game environment)
* Get Info - By clicking this button, it will get the info of the selected item, populate the space about the bottom buttons, and populate the WCID fields.

This plugin is currently being developed, so there maybe features not mentioned here yet.  For the most update features, consult the commits page to see what has been added.