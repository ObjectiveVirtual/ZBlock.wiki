# Essential features
ZBlock's UI is very minimal. There are exactly 5 buttons (starting from 1.1 Unstable). Let's break down the functions of each one:
* **Block ADs**: Obviously it's the button for blocking ads, it modifies your hosts file (A system file that manages websites on your PC) to block Advertisement domains registered on the blacklist.
* **Backup Hosts File**: This button backups your hosts file, make sure to do that before starting ZBlock. This is going to be VERY useful if you think you messed up.
* **Restore Hosts File**: This button replaces the content of your current hosts file by the ones from your backup, useful if you messed up. If it doesn't works, you might need to restore it manually.
* **What's new?** (Available on 1.1 Unstable and newer): This just gives a simplified change log for the current version of ZBlock. _You might never actually need that :/_.
* **About ZBlock** (Available too on 1.1 Unstable and newer): It gives you some information about the software and the Developer (ME).

# Software's files (for ppl who don't even know how that works)
ZBlock, like any other software, has special files that are ensuring it's correct behavior, let's take a look at 2 of the most important files of ZBlock:
* **blacklist.json**: This is where every advertisement domain name is registered, if you make it empty, ZBlock won't change your hosts because there is nothing to add there. You can also customize it to add/remove domain names that ZBlock must/mustn't block. I'll explain how to do so later....
* **ZBlock.exe**: This is the core application, if you delete it then, you basically just uninstalled the app and left it's other files there wasting your disk space.

Everything else just ensures that ZBlock is working propely, deleting them may cause weird behaviors of the software.