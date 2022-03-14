# **Installing and managing pyRoovit**

## How to install pyRoovit
pyRoovit requires pyRevit to run in Revit, so you will need to install that first. Ehsan keeps the installers and related files for pyRevit over on his github here: https://github.com/eirannejad/pyRevit

Once you have installed pyRevit, open Revit and open the Settings in pyRevit (found on the first panel, by expanding the menu). In this panel, you will need to add the pyRoovit toolbar folder (one level above the .extension sub-folder). Once you have done this you will need to reload the toolbar for it to take effect. It should look like the below before you do (except for where you choose to store pyRoovit).

![image](https://user-images.githubusercontent.com/58870499/158096897-4c7ae1df-b158-48dd-ad07-27b1275fe26e.png)

Note that pyRoovit and any other toolbar you have installed in this way will automatically load in any version of pyRevit you have installed for Revit. So if you add the toolbar in Revit 2020 but have 2021 installed for example, you will also have pyRoovit available the next time you open 2021.


## Managing multiple users
pyRoovit can be set up to support a company as well as an individual due to the way pyRevit can handle custom toolbars, which is great! It's actually one of the best parts about using custom toolbars in place of add-ins which require separate installation in my opinion.

You will need to install pyRevit on user machines either manually or using various power tools/IT solutions. You can automate the pointing of custom extensions like pyRevit by editing the ini file located in AppData > pyRevit (pyRevit_config.ini).

pyRevit's extension line will typically look as follows:
_userextensions = ["your package path"]_

It is recommended that you have users point to a common path of pyRoovit on a server if possible so that if you update the toolbar in future they do not need to make a copy for their local machine. This also allows you to see, manage and control pouch files if you like (e.g. maybe you want to append a set of company paths to the front of each pouch file - much easier if the are all in one place).


# **Using the pouch**

## What is the pouch?
Just like a real kangaroo, pyRoovit gives you access to a pouch! If you're not aware, Kangaroos use their pouches to house and protect their joeys (juvenile kangaroos) until they are ready to move out into the world themselves - pretty cool, right?

AEC professionals often switch between Revit and windows folders, and might be working across a wide variety of projects at once. Or maybe you're a BIM manager constantly jumping between libraries and other related folders to Revit. The pouch is a customizable set of folder paths for users to store, open or remove at will.

![image](https://user-images.githubusercontent.com/58870499/158098186-86c85935-90de-40f8-8094-e6d1fb607fd8.png)

## Where are pouches stored?
Each user can have one pouch that is tied to their windows username. By default, pyRoovit is written so that it stores its pouches in the folder you save pyRoovit to on your server or computer (at the same level as the extension folder). This is achieved by the pouch scripts removing their relative path back to the extension, so if you restructure the pyRoovit folders keep this in mind.

## Storing paths to your pouch
Before you can open or remove paths, you will need to store some first. Begin by running the 'Store' tool from the Pouch dropdown. You will first be prompted to provide a nickname. This can be whatever you like, as long as it isn't already in your pouch as a nickname. After this, you will need to paste the windows folder or file path into the second dialogue. If this is successful, you should get a message telling you the pouch has been updated.

Note that if you have no pouch, this script will still make one. Just in case your first path is not written successfully the pouch will initiate with a link to your desktop included in it as well (you can remove it later if you don't want it).

You may see some warnings if anything goes wrong, specifically:
* Your pouch is in unreadable state/location
* Your pouch is in unwritable state/location

Both of these will indicate that the directory for your pouch is not at a write privileged location. It is recommended to only limit security settings for pyRoovit from the extension folder onward if you work in a high trust environment (and if this is not possible, you should update where pouches are stored in the Python scripts for store/open/remove to somewhere that is).

## Opening and removing paths from your pouch
Once you have at least one path stored to your pouch, you can run either the Open or Remove tool. The open tool will attempt to open the path stored to the nickname it shows you, and if the path is valid you should be able to open that folder directly from pyRoovit, in Revit. Removing paths gives you the option to remove paths from your pouch (in bulk). Note there isn't an undo button, so do this carefully.

## Pouch data storage logic
If you wish to make tools to interact with pouches (e.g. other pyRevit or Dynamo tools), keep in mind they are stored as csv files with the nickname, separated from the path using the ~ character as a unique delimiter. Users will need to avoid using the ~ character in nicknames as well as folder paths for the pouch to function properly.


# **Other Tools**

## Leaving the pouch
Whilst the pouch is currently the 'feature highlight' of pyRoovit, general tools have been added as well. They are listed and described below, but the current toolbar structure is as follows:

![image](https://user-images.githubusercontent.com/58870499/158099013-9ebc8deb-45c8-4bf0-ad6f-b1bf45e3e1fe.png)

## Panel - About
This panel deals with general/high level tools for accessing locations and links.

### Links (pulldown)
The links pulldown contains a set of URLbuttons which will simply attempt to open web links in your default browser. This includes links to this github repo as well as the Aussie BIM Guru/BIM Guru pages. Revit API Docs and pyRevit's repo are also available.

### Pouch (pulldown)
Lets you store, remove and open windows folder path locations at will. Refer to previous section for an overview.

### pyRoovit / pyRevit (2 x pushbuttons in a stack)
These tools will attempt to locate and open the 'source' folders for pyRoovit or pyRevit. Note that the pyRevit folder will usually be unique to that particular machine, but pyRoovit will be the common folder if you deploy the extension from a commonly accessible location. It is recommended to remove these buttons for users who should not edit these folders.


## Panel - Tools
This panel deals with general utility tools for Revit. In future, more tools will be added.

### Document (2 x pushbuttons in a pulldown)
This pulldown currently contains two push button tools. The first will attempt to find your current project's folder location and take you to it (note if you are detached or in an unsaved document it will not find a folder). The second tool will attempt to find and read the size of your current project (if you are on BIM360, it will read your locally cached file size).

### The Boot (2 x pushbuttons in a pulldown)
The Boot (an in joke from the Simpsons) is effectively 'smart purge' tools. Currently it contains two tools, one which will wipe all view based viewports from nominated sheets and the other which will delete invalid (unenclosed, unplaced, redundant) rooms you select. Note that pyRevit has heaps of great smart purge tools under 'Wipe' as well.

### Bulk roov (2 x pushbuttons in a pulldown)
The Bulk roov tool allows you to add or remove a nominated revision from a nominated set of sheets. pyRevit has a similar tool, so this is mainly included for accessibility and educational purposes.

### Isolate Warnings (pushbutton)
This tool will isolate any elements associated with a nominated warning type visible in the current view.