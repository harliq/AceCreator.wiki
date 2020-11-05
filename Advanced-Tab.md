## Advanced Tab - Linking Parent Child Objects
![](https://github.com/harliq/AceCreator/blob/master/docs/images/AdvancedTab.PNG)

Warning - This tab has advanced commands.  While there are certain safeguards to keep bad things from happening, you can easily cause issues if your not careful.

The main objective of the Advanced Tab is to place generators or encounters and link child objects to those parent objects.

* Select Parent Object Drop down - A custom list of generators available to create an instance of.  By default, a list has been generated of basic usable generators.  You can customize this list.
* Edit Drop down List - Will open .ini file in your default text editor. This file holds the items that are displayed in the above list.  Once you are finished editing the file, save and then close the editor.
* Refresh List - Once you have edited/added items in the .ini file, click this button to update the dropdown list.

## Parent/Child Linking
* Parent GUID - Enter the parent GUID or click the Get Parent GUID Button (populates the Parent GUID textbox).
* Child WCID - Enter the child WCID or use the drop down list to choose the WCID (list is populated from your content\sql\weenies folder).
* Link Child WCID to Parent - Links the child WCID to the parent GUID.
* Remove Instance - Removes an instance of a landblock object.  If you remove a parent instance, a pop up will confirm you want to remove it.
* Add Encounter - Adds an encounter of the specified Generator WCID.
* Remove Encounter - Removes selected encounter from the DB.