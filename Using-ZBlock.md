# Blocking ADs normally
EZ Peazy, Open ZBlock with Admin privileges, backup hosts file and select block ADs.

# Stopping ZBlock from running
Open ZBlock (Again with Admin privileges), select Restore hosts file.
You can also check if it was done correctly by looking in `C:\Windows\System32\drivers\etc\hosts` and opening `hosts` with notepad. If you see that there is content that doesn't starts with #, then you may need to replace the hosts file (or clear it if you don't have a backup).

To do so follow the instruction below:

### If you have a backup
1. Locate your backup in : `C:\Program Files\ObjectiveVirtual\ZBlock\` _Sometimes it goes into a folder called bachost_.
2. Using admin perms, delete the current hosts file in `C:\Windows\System32\drivers\etc\hosts`.
3. Remove the extension of your backup, it is normally named as `hosts.bak` rename it to `hosts`.
4. Put the renamed backup inside of `C:\Windows\System32\drivers\etc`.
5. Restart your PC.

### If you don't have a backup
1. Locate hosts file in `C:\Windows\System32\drivers\etc\hosts`.
2. Open Notepad in admin mode and open the hosts file.
3. Press Ctrl+A and delete the content.
   **Please Make sure the lines starting with a hashtag (#) aren't selected.**
4. Restart your PC.

# Customize Blacklists
You can customize your blacklist file so ZBlock can block the domain name YOU want.
To do so, you will need to locate it inside of ZBlock's files as seen in the previous page, open `C:\Program Files\ObjectiveVirtual\ZBlock\blacklist.json`

1. Open the blacklist using a text editor like Notepad. You won't necessarily need admin privileges for that.
2. Delete the content and make sure you didn't removed the brackets (Optional if you want to start from scratch).
3. Add a comma to the last line with text, not the brackets.
4. Add your domain name, for example "youtube.com" (Make sure to put the domain between these "", your custom domain should be inside the brackets.)
5. Add a comma (,) to the last added domain if you do want to add a follow up, if not then leave your last added domain without a comma at the end. **[MANDATORY]**
6. Save changes.

You should see something similar to this:

**Example of custom blacklists:**

```
[
  "your.custom.domain",
  "your.custom.domain.2"
]
```
As you can see here we didn't included the comma before the closing bracket which is **mandatory** to ensure the correct syntax of the `blacklist.json` file.

## Applying changes to ZBlock
If you do want to make ZBlock use the blacklist you edited then do the following:

1. Stop ZBlock if it is already running and clear your hosts file. [See this](https://github.com/ObjectiveVirtual/ZBlock/wiki/_new?wiki%5Bname%5D=_Sidebar#stopping-zblock-from-running).
2. Restart your PC.
3. Run ZBlock and click block ADs.
