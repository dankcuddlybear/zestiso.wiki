# Frequently asked questions (FAQs)
## How can I install a different desktop environment?
There is no need to reinstall Linux. See [https://github.com/dankcuddlybear/zestiso/wiki/Changing-the-desktop-environment](https://github.com/dankcuddlybear/zestiso/wiki/Changing-the-desktop-environment) for instructions.

## Why is there no ZestISO/Arch Linux version for 32-bit PCs, Android phones/tablets or M-series Macs?
As great as it would be, it is currently impossible for two reasons:  
1) Arch Linux is only built for 64-bit x86_64 PCs, and is incompatible with other devices as their hardware is completely different. There is no x86 32-bit or ARM version available.  
2) ARM devices are typically very locked down, making it nearly impossible to run a custom OS.
3) ARM devices have little to no drivers available for Linux.

# KDE Plasma Specific FAQs
## How do I enable/disable automatic switching of dark and light themes?
To enable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Click "Add new", then "Application", then select Utilities > Koi, then click "OK". (This is enabled by default).

To disable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Find "Koi", then click the red cross to remove it.

To configure automatic theme switching, go to Applications > Utilities > Koi. In the Koi window, click "Preferences". You can then choose which themes or colour schemes will be used by the desktop UI and apps. When you are done, click "Save".

## How do I enable/disable update notifications?
To enable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Click "Add new", then "Application", then select System > Update notifier, then click "OK". (This is enabled by default).

To disable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Find "Update notifier", then click the red cross to remove it.