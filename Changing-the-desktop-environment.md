# Changing the desktop environment
You may have installed Linux with a certain desktop environment, but now you want to change it for something else. Luckily, there is no need to reinstall Linux! This guide will show you how to install a different desktop environment. You may have more than one installed if you want, but be aware this will use a lot of disk space and may cause conflicts.

## Install KDE Plasma or XFCE (officially supported)
Go to Applications > System > Add/Remove Software. In the left panel, click "Repositories", then "ZestISO". Scroll down and select either "bundle-kde" (for KDE Plasma) or "bundle-xfce" (for XFCE). Click install, then click "Apply" in the bottom panel.

Alternatively, open the terminal and run one of the following commands for the desktop environment you want to install:  
`sudo pacman -Syu bundle-kde` (for KDE Plasma)  
`sudo pacman -Syu bundle-xfce` (for XFCE)

By default, XFCE includes no applications except a file manager (which is required for XFCE to work properly), and KDE Plasma includes no applications at all. You should also install some basic applications, like a file manager, web browser (such as `firefox`) and terminal emulator.

KDE Plasma:  
`dolphin` (file manager)  
`konsole` (terminal)  

XFCE:  
`xfce4-terminal` (terminal)  

Install these packages in "Add/Remove Software", or install them with the terminal command `sudo pacman -Syu <PACKAGES>`.

When you install your new desktop environment, it will automatically change your old display manager (the login screen) to whichever the newly installed desktop environment uses. If you want to keep your old display manager, open a terminal and run the following commands:  
`sudo rm -f /etc/systemd/system/display-manager.service` (this will disable the current display manager)  
then:  
`sudo systemctl enable sddm` (for SDDM, the display manager used by KDE Plasma - this is required for screen locking and password storage in KDE Plasma)  
or:  
`sudo systemctl enable lightdm` (for LightDM, the display manager used by XFCE and some other desktop environments)  

Please note: Only one display manager may be enabled at any one time, having more than one enabled WILL cause errors preventing you from logging in.

## Install other desktop environment
Visit [https://wiki.archlinux.org/title/Desktop_environment#List_of_desktop_environments](https://wiki.archlinux.org/title/Desktop_environment#List_of_desktop_environments). Click on the Arch Wiki page for that desktop environment and follow the installation instructions.

## Uninstall old desktop environment (optional, but recommended)
Go to Applications > System > Add/Remove Software. In the left panel, click "Repositories", then "ZestISO". Scroll down and select either "bundle-kde" (for KDE Plasma) or "bundle-xfce" (for XFCE). Click remove, then click "Apply" in the bottom panel.

Alternatively, open the terminal and run one of the following commands for the desktop environment you want to uninstall:  
`sudo pacman -Rus bundle-kde` (for KDE Plasma)  
`sudo pacman -Rus bundle-xfce` (for XFCE)

Repeat these steps for any desktop utilities for your old desktop environment, such as your old file manager, terminal and addons/plugins if needed.

## Delete settings files for old desktop environment (optional, but recommended if uninstalling old desktop environment)
We recommend you delete settings files for your old desktop environment, to free up disk space and prevent issues. These are typically stored in $HOME/.config and $HOME/.local/share - you will need to enable hidden files in your file manager. Don't delete these folders as you will also lose settings and data for other applications, instead delete subfolders and files individually.

If you uninstalled your old desktop environment, it's likely that you uninstalled your old file manager too. So you'll need to use your new file manager instead.

You may also use the terminal (use `ls -A` to list files and folders, including hidden ones):  
`cd $HOME/.config`  
`ls -A`  
`rm -rf <FILES FOLDERS>`  
`cd $HOME/.local/share`  
`ls -A`  
`rm -rf <FILES FOLDERS>`