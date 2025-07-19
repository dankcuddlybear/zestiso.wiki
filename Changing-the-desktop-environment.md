# Changing the desktop environment
You may have installed Linux with a certain desktop environment, but now you want to change it for something else. Luckily, there is no need to reinstall Linux! This guide will show you how to install a different desktop environment. You may have more than one installed if you want, but be aware this will use a lot of disk space and may cause conflicts.

## Install KDE Plasma or XFCE (officially supported)
Go to Applications > System > Add/Remove Software. In the left panel, click "Repositories", then "ZestISO". Scroll down and select either "bundle-kde" (for KDE Plasma) or "bundle-xfce" (for XFCE). Click install, then click "Apply" in the bottom panel.

Alternatively, open the terminal and run one of the following commands for the desktop environment you want to install:  
`sudo pacman -Syu bundle-kde` (for KDE Plasma)  
`sudo pacman -Syu bundle-xfce` (for XFCE)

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
Go to Applications > System > Add/Remove Software. In the top bar, click "Installed", then scroll down until you find your currently installed desktop environment.