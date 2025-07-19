# Troubleshooting (general)
For gaming related issues, see [https://github.com/dankcuddlybear/zestiso/wiki/Troubleshooting-(gaming)](https://github.com/dankcuddlybear/zestiso/wiki/Troubleshooting-(gaming))

## When I try and update installed software packages, I get an error message about invalid or corrupted database/package/PGP signature
Go to Applications > System > Keyring updater or run the following command in the terminal:

`sudo pacman-key --refresh-keys`

See also: [https://wiki.archlinux.org/title/Pacman/Package_signing#Signature_is_unknown_trust](https://wiki.archlinux.org/title/Pacman/Package_signing#Signature_is_unknown_trust)

## When I try and update installed software packages, I get an error about conflicting files
Go to Applications > System > Package reinstaller. Then, select the package or packages that are giving you problems, then click OK. Make sure your internet connection is fast and reliable.

Alternatively, run the following commands in the terminal:

`sudo pacman -Rdd <PACKAGES>`
`sudo pacman -Sy <PACKAGES>`

(Replace <PACKAGES> with the package or packages that are giving you problems. Multiple packages should be seperated with a space.)

You should NOT power off or reboot your device until this process is complete.

It is recommended to perform a full software update after that.

# KDE Plasma specific troubleshooting
## When I log in, all I get is a wallpaper or blank screen with a mouse cursor, and no taskbar/panel
Right-click on the desktop and click "Enter edit mode". Then, in the top bar that appears on screen, click "Add panel", then "Default panel".

# Other issues
Open a new issue at [https://github.com/dankcuddlybear/zestiso/issues](https://github.com/dankcuddlybear/zestiso/issues)