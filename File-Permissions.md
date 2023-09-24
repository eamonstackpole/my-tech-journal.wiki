# Group & User Creation
## User Creation
* sudo -i because creating users and groups requires superuser permissions
* useradd [name] - creates a new user account with given name, **it still needs a password though**
* passwd [name] - create a password for the newly created account
## Group Creation
* groupadd [name] - creates a new group with the chosen name
# Adding Users to Groups
* usermod -aG [group name] [user name] - adds the chosen user name to the chosen group
* * -a = append
* * -G = new group
# Adding Directories to Groups
* chgrp [group] [directory] - applies chosen group to the chosen directory
# Adjusting Directory and File Permissions
* chmod [u/g/o/a] +/- [r/w/x] [path] - changes the permissions for a specific class on the chosen directory or file
* * u = User
* * g = Group
* * o = Other
* * a = All
* * (+) = Add permissions
* * (-) = Remove permissions
* * r = read
* * w = write
* * x = execute