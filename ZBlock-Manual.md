# Welcome to the ZBlock wiki!
Here, you will learn more about the ZBlock Open Source Project. You will be capable of solving issues, better understand how does ZBlock works and more !
Instead of just reading this useless welcome page, let's get started now !
# Installing ZBlock
## Get the setup file
This is pretty easy, just go to the [releases](https://www.github.com/ObjectiveVirtual/ZBlock/releases) page and download it.
## Install the certificate
Before you start the installation of the software you will have to install the certificate of the setup, so your system don't fails at installing the program. For that, go to `Properties > Digital signatures > Select the signature in the table > Details > View Certificate > Install Certificate`
Now a certificate installation wizard will open, follow the instructions on screen until it asks you where should the certificate be installed, choose the 2nd folder that appears.
Now you're good to go !
## Install the software
Now that the certificate is installed, you won't fail at installing the software, just install it like any other software.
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
# Customizing Blacklists
As seen before, you can actually modify Blacklists of ZBlock. But first we need to locate and open ZBlock's blacklists into a text editor (e.g. Notepad):
1. Locate the hosts file inside of `C:\Program Files\ObjectiveVirtual\ZBlock\blacklist.json`.
2. Open the content of that file using your favorite text editor (Make sure that it supports .json files)

You might have noticed some text inside of that file:
```json
[
 "www.hotstar.com",
 "doubleclick.net",
 "adservice.google.com",
 "pagead2.googlesyndication.com",
 "googleads.g.doubleclick.net",
 "pubads.g.doubleclick.net",
 "ads.yahoo.com",
 "adserver.adtechus.com",
 "ads.mopub.com",
 "admob.com",
 "criteo.com",
 "amazon-adsystem.com",
 "taboola.com",
 "outbrain.com",
 "scorecardresearch.com",
 "quantserve.com",
 "ads.pubmatic.com",
 "yieldmanager.com",
 "openx.net",
 "rubiconproject.com",
 "adnxs.com",
 "casalemedia.com",
 "appnexus.com",
 "mathtag.com",
 "bluekai.com",
 "serving-sys.com",
 "adsrvr.org",
 "specificclick.net",
 "adbrite.com",
 "adroll.com",
 "yieldads.com",
 "adsonar.com",
 "tribalfusion.com",
 "valueclick.com",
 "burstnet.com",
 "atdmt.com",
 "advertising.com",
 "adcentriconline.com",
 "adknowledge.com",
 "2mdn.net",
 "googlesyndication.com",
 "googleadservices.com",
 "ads.linkedin.com",
 "static.ads-twitter.com",
 "pixel.redditmedia.com",
 "ads.pinterest.com",
 "ads.snapchat.com",
 "ads.tiktok.com",
 "connect.facebook.net",
 "graph.facebook.com",
 "api.instagram.com",
 "apis.google.com",
 "ssl.gstatic.com",
 "www.googletagservices.com",
 "securepubads.g.doubleclick.net",
 "tpc.googlesyndication.com",
 "cm.g.doubleclick.net",
 "partner.googleadservices.com",
 "r.msn.com",
 "ads1.msn.com",
 "a.ads1.msn.com",
 "flex.msn.com",
 "ads.bingads.com",
 "bat.bing.com",
 "static.criteo.net",
 "pubmatic.com",
 "cdn.adnxs.com",
 "ib.adnxs.com",
 "ads.yahooapis.com",
 "yads.yahoo.com",
 "ads.aol.com",
 "adtech.yahooinc.com",
 "adserver.adtech.de",
 "aax.amazon-adsystem.com",
 "c.amazon-adsystem.com",
 "tags.taboola.com",
 "trc.taboola.com",
 "widgets.outbrain.com",
 "static.outbrain.com",
 "b.scorecardresearch.com",
 "sb.scorecardresearch.com",
 "pixel.quantserve.com",
 "adserver.adtechus.com",
 "ads.pubmatic.com",
 "ox-d.com",
 "rtb.openx.net",
 "ads.rubiconproject.com",
 "optimized-by.rubiconproject.com",
 "ib.adnxs.com",
 "ads.appnexus.com",
 "secure.adnxs.com",
 "tags.bluekai.com",
 "ad.360yield.com",
 "ads.specificclick.net",
 "adserver.adbrite.com",
 "s.adroll.com",
 "ads.yieldads.com",
 "ads.adsonar.com",
 "ads.tribalfusion.com",
 "ads.valueclick.com",
 "ads.burstnet.com",
 "view.atdmt.com",
 "ads.advertising.com",
 "ads.adcentriconline.com",
 "ads.adknowledge.com",
 "ad.2mdn.net",
 "ads.spotify.com",
 "ad-assets.futurecdn.net",
 "ck.getcookiestxt.com"
]
```
This is the content that normally comes with ZBlock on a fresh install like this one. Let's say we want to restrict access to `https://www.facebook.com`. For this we will need to add it at the end of the file just between the closing bracket and the last listed domain (`ck.getcookiestxt.com` in our case):
1. Add a comma to the last listed domain (`ck.getcookiestxt.com`).
2. Add `www.facebook.com` after adding the comma to `ck.getcookiestxt.com`. (Make sure it is between quotation marks and doesn't have a comma at the end).
3. Save the changes & close your editor.
4. Now clear the hosts file if you started ZBlock previously.
5. Restart ZBlock and you'll see the effects.

If you want to practice this further, I recommend trying to make a blacklist from scratch to configure your system to block websites you won't want to have access to (e.g. Social Media) and ADs/Trackers.
# Introduction to ZBlock's source code (For developers)
In order to help you contribute or make your own software out of ZBlock's source code, we are going to explain to you **EVERYTHING** inside of the code. This will save you a lot of time and make things easier for you. Especially if you're new to this.
# Clearing Hosts file
ZBlock can sometimes come with bugs making clearing the hosts file from the software unsuccessful even if it says the changes have been made. For that you will have to clear them manually. A perfect exercice to make you understand how ZBlock configures your computer to block these ads.

Follow these steps :
1. Locate your hosts file in `C:\Windows\System32\drivers\etc`.
2. A file without extension called `hosts` appears. Open it using your notepad with admin permissions.
3. You will see a lot of text in it, select everything except for the ones with a hashtag (#).
4. Save the changes and restart your PC.

Now, your hosts are cleared 100% successfully !
# GUI (Graphical user interface) zone
This is the GUI of ZBlock:
```python
if __name__ == "__main__":
    #Window configuration
    root = tk.Tk()
    root.title("ZBlock V.1.1 - Alpha")
    root.geometry("470x165")
    root.configure(bg='#1B1C1D')
    root.resizable(False, False)
    root.iconbitmap(r"C:\Program Files\ObjectiveVirtual\ZBlock\icons\Zblock-icon.ico")
    
    frame2 = tk.Frame(root)
    frame2.pack(fill="x", side='top')
    frame2.configure(bg='white')

    frame = tk.Frame(root)
    frame.pack(pady=10, side='top')
    frame.configure(bg = '#1B1C1D')

    backup_button = tk.Button(frame, text="Backup Hosts", command=backup_hosts_gui, relief="flat", highlightthickness=0, borderwidth=0)
    backup_button.pack(pady=10, side='left')
    backup_button.configure(bg='Orange', fg='white')

    block_button = tk.Button(frame2, text="Block Ads", command=block_ads_gui, relief="flat", highlightthickness=0, borderwidth=0)
    block_button.pack(padx=10, pady=5, side='left')
    block_button.configure(bg='#A52A2A', fg='white')

    restore_button = tk.Button(frame, text="Restore Hosts and Stop", command=restore_hosts_gui, relief="flat", highlightthickness=0, borderwidth=0)
    restore_button.pack(pady=10, side='left', padx=10)
    restore_button.configure(bg='#418ABB', fg='white')

    update = tk.Button(root, text="What's new ?", command=update_info, relief="flat", highlightthickness=0, borderwidth=0)
    update.pack(pady=10, side='top')
    update.configure(bg="gray", fg='white')

    copyright = tk.Label(root, text="©2025 Anir El Haddaj (Objective:Virtual), this software is licensed under the MIT license.")
    copyright.configure(bg='#1B1C1D', fg="#A9B0B1")
    copyright.pack(pady=10, side="bottom")

    objectivevirtual = tk.Label(frame2, text="Objective:Virtual", bg='white', font=("Calibri", 14, "bold"))
    objectivevirtual.pack(side="right")

    ZBlock = tk.Button(frame2, text="About ZBlock", command=about, relief="flat", highlightthickness=0, borderwidth=0)
    ZBlock.pack(padx=10, pady=5, side='left')
    ZBlock.configure(bg="gray", fg='white')


    threading.Thread(target=run_ad_blocker, daemon=True).start()

    root.mainloop()
```
This interface is extremely simple and minimalist, perfect for the average user to understand and use. It is meant to be lightweight, simple and decently beautiful.

## Main window configuration
```python
    #Window configuration
    root = tk.Tk()
    root.title("ZBlock V.1.1 - Alpha")
    root.geometry("470x165")
    root.configure(bg='#1B1C1D')
    root.resizable(False, False)
    root.iconbitmap(r"C:\Program Files\ObjectiveVirtual\ZBlock\icons\Zblock-icon.ico")
```
This part of the UI code represents the configuration of the window (size, title, icon, background color, and etc...), let's dive deeper into it:
## Main window
```python
root = tk.Tk()
```
This defines the name of our window inside of the code. This is not the title of the window since you can't use two separate words to name it.
```python
root.title("ZBlock V.1.1 - Alpha")
```
This is the title of the window, the text that appears above of the window when the software is launched.
```python
root.configure(bg='#1B1C1D')
```
This is the hex code for the background color of the window.
```python
root.geometry("470x165")
```
This sets the size of the window, `470` is the weight of the window and `165` is the height of the window.
```python
root.resizable(False, False)
```
This make the window non-resizable, making the size of window fixed forever.
```python
root.iconbitmap(r"C:\Program Files\ObjectiveVirtual\ZBlock\icons\Zblock-icon.ico")
```
Path to the icon of the software that will be shown on the window.
## Window widgets
```python
    frame2 = tk.Frame(root)
    frame2.pack(fill="x", side='top')
    frame2.configure(bg='white')

    frame = tk.Frame(root)
    frame.pack(pady=10, side='top')
    frame.configure(bg = '#1B1C1D')

    backup_button = tk.Button(frame, text="Backup Hosts", command=backup_hosts_gui, relief="flat", highlightthickness=0, borderwidth=0)
    backup_button.pack(pady=10, side='left')
    backup_button.configure(bg='Orange', fg='white')

    block_button = tk.Button(frame2, text="Block Ads", command=block_ads_gui, relief="flat", highlightthickness=0, borderwidth=0)
    block_button.pack(padx=10, pady=5, side='left')
    block_button.configure(bg='#A52A2A', fg='white')

    restore_button = tk.Button(frame, text="Restore Hosts and Stop", command=restore_hosts_gui, relief="flat", highlightthickness=0, borderwidth=0)
    restore_button.pack(pady=10, side='left', padx=10)
    restore_button.configure(bg='#418ABB', fg='white')

    update = tk.Button(root, text="What's new ?", command=update_info, relief="flat", highlightthickness=0, borderwidth=0)
    update.pack(pady=10, side='top')
    update.configure(bg="gray", fg='white')

    copyright = tk.Label(root, text="©2025 Anir El Haddaj (Objective:Virtual), this software is licensed under the MIT license.")
    copyright.configure(bg='#1B1C1D', fg="#A9B0B1")
    copyright.pack(pady=10, side="bottom")

    objectivevirtual = tk.Label(frame2, text="Objective:Virtual", bg='white', font=("Calibri", 14, "bold"))
    objectivevirtual.pack(side="right")

    ZBlock = tk.Button(frame2, text="About ZBlock", command=about, relief="flat", highlightthickness=0, borderwidth=0)
    ZBlock.pack(padx=10, pady=5, side='left')
    ZBlock.configure(bg="gray", fg='white')

```
This part of the GUI got all the elements for ZBlock's window:

`frame` and `frame2` are containers so we can manage where everything should be inside of our window.

`frame2` is the top bar of the window containing the `Block ADs` option alongside with `objectivevirtual` label and `About ZBlock` button.

`frame` is the rest of the window containing `Restore Hosts` option, `Backup Hosts` option and `What's new?` button.

The `copyright` label includes very important info, mainly the fact that this software is licensed under the MIT license [Read that](https://github.com/ObjectiveVirtual/ZBlock/blob/main/LICENSE), and the **real** name of the developper (ME).