## How to Create Groups
* Enter the command _groupadd (name of group)_

## How to Add Group Members
* Add Group Members by entering the command _usermod -aG (name of group) (name of member)_

## Adjust rwx file permissions
* To look at directory permissions enter the command _ls -ld /(directory name)_/
* Change the directory to belong to said directory by doing: _chgrp (directory) /(directory)_
* In order to adjust the rwx file permissions enter the command: _chmod g+(r,w,x) /(directory)_
