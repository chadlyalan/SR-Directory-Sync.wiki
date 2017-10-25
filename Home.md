Welcome to the SR-Directory-Sync wiki!
_A lightweight python script that organizes the Service Request directories within an engineer's gwsupport directory_

# Setup
1. Name the directory to be organized the same as your Siebel username.
The script uses the name of the present working directory as the username to pull information from Siebel.

1. Download the script to that directory.  
https://github.com/chadlyalan/SR-Directory-Sync/releases/latest
_If you want files or folders to be unmoved, create a folder called 'safe'.  Anything in that folder is excluded._

1. SSH to the gwsupport server as root. 

1. Run the script by entering the following command:
python /files/username/srsync.py  
_replace "username" with the name of your gwsupport directory_



