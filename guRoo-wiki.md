# **Installing and managing guRoo**

## How to install guRoo
This toolbar requires pyRevit to run in Revit, so you will need to install that first. Ehsan keeps the installers and related files for pyRevit over on his github here: https://github.com/eirannejad/pyRevit

Once you have installed pyRevit, open Revit and open the Settings in pyRevit (found on the first panel, by expanding the menu). In this panel, you will need to add the guRoo toolbar folder (one level above the .extension sub-folder). Once you have done this you will need to reload the toolbar for it to take effect. It should look like the below before you do (except for where you choose to store guRoo).

Note that guRoo and any other toolbar you have installed in this way will automatically load in any version of pyRevit you have installed for Revit. So if you add the toolbar in Revit 2020 but have 2021 installed for example, you will also have the toolbar available the next time you open 2021.


## Managing multiple users
guRoo can be set up to support a company as well as an individual due to the way pyRevit can handle custom toolbars, which is great! It's actually one of the best parts about using custom toolbars in place of add-ins which require separate installation in my opinion.

You will need to install pyRevit on user machines either manually or using various power tools/IT solutions. You can automate the pointing of custom extensions like pyRevit by editing the ini file located in AppData > pyRevit (pyRevit_config.ini).

pyRevit's extension line will typically look as follows:
_userextensions = ["your package path"]_

It is recommended that you have users point to a common path of guRoo on a server if possible so that if you update the toolbar in future they do not need to make a copy for their local machine. Note that the user settings for guRoo are written to the users pyRevit folder in their Roaming appdata folder.


# **Using the pouch**

## What is the pouch?
Just like a real kangaroo, guRoo gives you access to a pouch! If you're not aware, Kangaroos use their pouches to house and protect their joeys (juvenile kangaroos) until they are ready to move out into the world themselves - pretty cool, right?

AEC professionals often switch between Revit and windows folders, and might be working across a wide variety of projects at once. Or maybe you're a BIM manager constantly jumping between libraries and other related folders to Revit. The pouch is a customizable set of folder paths for users to store, open or remove at will.

## Where are pouches stored?
Each user can have one pouch that is tied to their windows username. By default, guRoo is written so that it stores its pouches in the pyRevit folder in the roaming Appdata folder for the user.

## Storing paths to your pouch
Before you can open or remove paths, you will need to store some first. Begin by running the 'Store' tool from the Pouch dropdown. You will first be prompted to provide a nickname. This can be whatever you like, as long as it isn't already in your pouch as a nickname. After this, you will need to paste the windows folder or file path into the second dialogue. If this is successful, you should get a message telling you the pouch has been updated.

Note that if you have no pouch, this script will still make one. Just in case your first path is not written successfully the pouch will initiate with a link to your desktop included in it as well (you can remove it later if you don't want it).

You may see some warnings if anything goes wrong, specifically:
* Your pouch is in unreadable state/location
* Your pouch is in unwritable state/location

Both of these will indicate that the directory for your pouch is not at a write privileged location. It is recommended to only limit security settings for pyRevit from the extension folder onward if you work in a high trust environment (and if this is not possible, you should update where pouches are stored in the Python scripts for store/open/remove to somewhere that is).

## Opening and removing paths from your pouch
Once you have at least one path stored to your pouch, you can run either the Open or Remove tool. The open tool will attempt to open the path stored to the nickname it shows you, and if the path is valid you should be able to open that folder directly from guRoo, in Revit. Removing paths gives you the option to remove paths from your pouch (in bulk). Note there isn't an undo button, so do this carefully.

## Pouch data storage logic
If you wish to make tools to interact with pouches (e.g. other pyRevit or Dynamo tools), keep in mind they are stored as csv files with the nickname, separated from the path using the ~ character as a unique delimiter. Users will need to avoid using the ~ character in nicknames as well as folder paths for the pouch to function properly.


# **Other Tools and features**

## Leaving the pouch
Whilst the pouch is currently the 'feature highlight' of guRoo, general tools have been added as well. Feel free to give them a look, I might add descriptions/guides for them in future if time allows but hopefully they're fairly self explanatory.

## Hooks
There are a few hooks that come with guRoo, including:
* A sync to central timer
* A bootup message when Revit opens
Note that you can disable these by using the Mute tool under the About tab in guRoo.

## Libraries
Note that guRoo uses its own custom Python libraries for core functions it may need across multiple tools, a far more efficient method versus writing the same code multiple times in multiple scripts. You can find these in the 'lib' folder in the Extension.

## Bin
The bin contains some miscellaneous files that the toolbar takes advantage of, so it is recommended to not remove it despite its name.