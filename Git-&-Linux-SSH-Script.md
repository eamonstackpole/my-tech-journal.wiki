# Overview

## GIT Install
### Linux
* sudo yum install git (CENTOS)
* sudo apt install git (Ubuntu)
### Windows
* go to git-scm.com/download/win
* get the 64-bit and keep defaults
* Go to C:/Program Files/Git/git-bash and run it
## Clone Repository
* to clone a repository use "git clone https://github.com/yourusername/therepo"
* you will then need to enter your account username and password, however it no longer supports passwords, so you must create an access token
* Once created, copy the token and paste it with right click, then hit enter to complete the process
### Create an access token
* Go to Settings -> Developer Settings
* Create an access token 
* Give yourself write permissions on the repository 

## Common GIT commands
### Add
* Adds a certain file(s) to be committed to be changed on the repository
* Can be removed/changed using "git reset"
### Commit
* Commits the added/modified file(s) to be updated on the repository, use -m to customize the note/message sent with the file(s)
### Push
* Sends out the current state of this device's repository to update another remote repository 
* **requires login**
### Pull
* Sends in the remote repository to update this device's repository
* **requires login**

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/9b71fa18-f853-40b8-bb71-d8eb47757200)


### Status
* Shows the current status of the repo, such as what files are modified and to be committed

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/34134729-cb72-4b8e-b631-4ccdb09a59ac)


## SSH
### Key Creation
*

# Notes
## Sed Command
* Sed, or stream editor, is a command used to edit files through searches, deletions, insertions, and substitutions.
* General Format:
* * sed -option(s) 's/wordtoreplace/replacementword/' file.txt
## Issues
* Have an issue with trust/validating my device for the repo, so far have managed to circumvent using sudo
* * UPDATE: Issue is due to the account running the command is not the same as the repository owner

# Source
* [sed command](https://www.geeksforgeeks.org/sed-command-in-linux-unix-with-examples/)