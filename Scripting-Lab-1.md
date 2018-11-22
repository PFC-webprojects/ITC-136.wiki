# Scripting Lab 1
## A Bash Script with a Desktop Icon

This project requires three files, all of which may be found in this repository:

1. &nbsp; An image file to serve as the desktop icon.&nbsp; Here we're using [Trek920.jpeg](https://github.com/PFC-webprojects/ITC-136/blob/master/Trek920.jpeg).
2. &nbsp; An executable file to launch the script.&nbsp; Here we're using [stats.desktop](https://github.com/PFC-webprojects/ITC-136/blob/master/stats.desktop).
3. &nbsp; A bash script file.&nbsp; Here we're using [stats.sh](https://github.com/PFC-webprojects/ITC-136/blob/master/stats.sh).

To run this on a Linux system, place _Trek920.jpeg_ and _stats.desktop_ in the Desktop directory, and place _stats.sh_ in the directory /usr/local/bin .&nbsp; Note that _stats.desktop_ must have the permissions of an executable file, so run the command

`chmod +x stats.desktop`

to turn on the executable bit for all users.

Once these steps have been done, users will see the script's icon on their desktop. &nbsp;Double-clicking it will launch the script in a new terminal window.