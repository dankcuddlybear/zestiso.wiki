# Troubleshooting (gaming)
## I'm having issues with a certain game
See https://appdb.winehq.org to see if your game is supported, and what steps are required to make it work. Try playing the game on Windows if possible. If that also doesn't work, you likely have a bad copy of the game files. Try re-downloading the game, or download it from a different source.

## My bluetooth controller has issues connecting
Bluetooth controllers aren't well supported on Linux. You should instead get a controller with a dedicated USB dongle, such as an Xbox One/Xbox Series controller or 8BitDo 2.4G controller.  
See [https://wiki.archlinux.org/title/Gamepad](https://wiki.archlinux.org/title/Gamepad) for further information.

## There is a noticeable delay when using a bluetooth controller/headset/keyboard/mouse
This is normal. Bluetooth devices always have some latency, which is why they are not recommended for gaming. Always use wired peripherals, or wireless peripherals with a dedicated USB dongle.

## No sound when controller is connected
This issue is usually caused by controllers with built-in audio DACs (if your controller has a headphone jack, it has a built-in DAC). Select the proper audio output device and optionally disable the controller's DAC to prevent this issue from happening again (unless you want to plug your headphones into your controller).