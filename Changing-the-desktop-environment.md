# Changing the desktop environment
You may have installed Linux with a certain desktop environment, but now you want to change it for something else. Luckily, there is no need to reinstall Linux! This guide will show you how to install a different desktop environment.

## Install KDE Plasma or XFCE (officially supported)
Go to Applications > System > Add/Remove Software. In the left panel, click "Repositories", then "ZestISO". Scroll down and select either "bundle-kde" (for KDE Plasma) or "bundle-xfce" (for XFCE). Click install, then click "Apply" in the bottom panel.

Alternatively, open the terminal and run one of the following commands for the desktop environment you want to install:  
`sudo pacman -Syu bundle-kde` (for KDE Plasma)  
`sudo pacman -Syu bundle-xfce` (for XFCE)

## Install other desktop environment
Visit [https://wiki.archlinux.org/title/Desktop_environment#List_of_desktop_environments](https://wiki.archlinux.org/title/Desktop_environment#List_of_desktop_environments). Click on the Arch Wiki page for that desktop environment and follow the installation instructions.