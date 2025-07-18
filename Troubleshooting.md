# Troubleshooting
This article is incomplete.

## When I try and update installed software packages, I get an error message about invalid or corrupted database/package/PGP signature
Go to Applications > System > Keyring updater or run the following command in the terminal:

`sudo pacman-key --refresh-keys`

See also: [https://wiki.archlinux.org/title/Pacman/Package_signing#Signature_is_unknown_trust](https://wiki.archlinux.org/title/Pacman/Package_signing#Signature_is_unknown_trust)

# KDE Plasma specific troubleshooting
## When I log in, all I get is a wallpaper or blank screen with a mouse cursor, and no taskbar/panel
Right-click on the desktop and click "Enter edit mode". Then, in the top bar that appears on screen, click "Add panel", then "Default panel".

# Other issues
Open a new issue at [https://github.com/dankcuddlybear/zestiso/issues](https://github.com/dankcuddlybear/zestiso/issues)