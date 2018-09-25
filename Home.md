Welcome to the SR-Directory-Sync wiki!
_A lightweight python script that organizes the Service Request directories within an engineer's gwsupport directory_

# Setup
1. Download the source code zip file to your gwsupport directory  
https://github.com/chadlyalan/SR-Directory-Sync/releases/latest
_If you want files or folders to be unmoved, create a folder called 'safe'.  Anything in that folder is excluded._
_The srsync and setup files must be in the same directory_

1. Run the setup script by entering the following command:
python setup.py  

_note: The prompt for the path is not intelligent. You must be specific and include a / at the end of the path._

_example: /files/cthomas/_

_If you fail to include the / at the end of our path, the script will not work correctly._

After running the script, feel free to move the config, setup, and srsync files into the safe folder.

_The current version of this script creates directories and assigns them ownership that pertains to the gwsupport server. 
 If you have used older versions of the sync script, you can run the ownership_fix script in that directory to change the ownership of folders with the incorrect ownership, so that it will match other files/folders created on the gwsupport server._




