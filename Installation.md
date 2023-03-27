# Downloading
To install qrunner, visit the releases page first. The latest release can be found here: https://github.com/FishingHacks/qrunner/releases/latest

## Windows

1. Download `qrunner-setup.exe`
2. Run it. The setup should finish fairly quickly. Now you should have in your start menu an app called qrunner. Run this to access qrunner

## Run on startup
To make the app automatically open on startup, click the windows icon. Then search for qrunner, right click and select the option **Open file location**. Now press `Win`+`R` and type shell:startup and then select **Ok**. This opens the startup folder. Now copy and paste the shortcut to the app from the file location to the startup folder. (For more info: [Microsoft Support Article](https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd))

## Linux

1. Download `qrunner.AppImage`
2. Make it runnable with `chmod +x <qrunner-appimage-path>`
3. Move it to a location you can remember, for example `/opt/qrunner/qrunner.AppImage` by using `sudo mkdir /opt/qrunner && sudo mv <qrunner-appimage-path> /opt/qrunner/qrunner.AppImage`
4. To make it runnable from the terminal, add a qrunner file to `/bin` or `/usr/bin`:
```
$ sudo printf "#!/bin/bash\n/opt/qrunner/qrunner.AppImage $@" > /usr/bin/qrunner
$ sudo chmod +x /usr/bin/qrunner
```

## Run on startup
Unfortunately, there are just too many window managers and desktop environments, that i can possibly cover all of them. But I will cover a few. The theory is this: On login, the DE or WM should run `qrunner` in the background (achieved by running `qrunner &` in bash or sh).

### i3
Add `exec qrunner &` to your config

### DWM
With the [autostart patch](https://dwm.suckless.org/patches/autostart/), add `qrunner &` to your `autostart.sh` file

### Gnome
If not existent, create `~/.config/autostart`. Then add a `qrunner.desktop` file, with the following contents. At the end, make it runnable with `chmod +x ./qrunner.desktop`

```desktop
[Desktop Entry]
Type=Application
Exec=qrunner
Name=qRunner
Hidden=true
```

# Updating

## Windows
Download the latest `qrunner-setup.exe` file and run it

## Linux
Download the latest `qrunner.AppImage` file and replace your old one. Don't forget to make it runnable by using `chmod +x <qrunner-appimage-path>`

# Setting up the development environment

> **Note**
>
> I personally use pnpm, and would highly recommend you do too. You can install it by using `npm i -g pnpm`. Don't forget to prefix it with `sudo` if you are on linux

Without the qrunner devscript:
- Clone the repository by running `git clone https://github.com/FishingHacks/qrunner`. If you are using ssh, clone using `git clone git@github.com:FishingHacks/qrunner.git`
- Install all dependencies by running `pnpm install`
- Start qrunner by running `pnpm start`
- Package qrunner by running `pnpm package`. This will package qrunner to a version matching your current OS.