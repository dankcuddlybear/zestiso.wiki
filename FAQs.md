# Frequently asked questions (FAQs)
## How can I install a different desktop environment?
There is no need to reinstall Linux. See [https://github.com/dankcuddlybear/zestiso/wiki/Changing-the-desktop-environment](https://github.com/dankcuddlybear/zestiso/wiki/Changing-the-desktop-environment) for instructions.

## Why is /usr/src restricted to admins (wheel members) only?
Because some of the source code contains naughty words which may not be suitable for children. Therefore it is restricted in the interest of being a family friendly distro. To restore default permissions, run these commands in the terminal:  
`sudo chown root:root /usr/src`  
`sudo chmod 755 /usr/src`  
![](https://github.com/dankcuddlybear/zestiso/blob/23b032708e92e2fefb2e3af4ed5ea597befab959/media/no-swer.png)

# KDE Plasma Specific FAQs
## How do I enable/disable automatic switching of dark and light themes?
To enable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Click "Add new", then "Application", then select Utilities > Koi, then click "OK". (This is enabled by default).

To disable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Find "Koi", then click the red cross to remove it.

To configure automatic theme switching, go to Applications > Utilities > Koi. In the Koi window, click "Preferences". You can then choose which themes or colour schemes will be used by the desktop UI and apps. When you are done, click "Save".

## How do I enable/disable update notifications?
To enable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Click "Add new", then "Application", then select System > Update notifier, then click "OK". (This is enabled by default).

To disable, go to Applications > System > System Settings. Then, scroll down and click "Autostart". Find "Update notifier", then click the red cross to remove it.