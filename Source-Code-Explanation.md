# Introduction
In order to help you contribute or make your own software out of ZBlock's source code, we are going to explain to you **EVERYTHING** inside of the code. This will save you a lot of time and make things easier for you. Especially if you're new to this.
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
This interface is extremely simple and minimalistic, perfect for the average user to understand and use. It is meant to be lightweight, simple and decently beautiful.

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