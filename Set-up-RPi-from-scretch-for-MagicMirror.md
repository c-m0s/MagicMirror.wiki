- [ ]  install current Rasbian-Version on a Micro SD-Card (_SD Card Formatter_ & _Win32DiskImager_ on Win10)
- [ ] boot into the Rasbian:
     - set [orientation of the screen](https://www.raspberrypi-spy.co.uk/2017/11/how-to-rotate-the-raspberry-pi-display-output/) (I do like it turned 90° CW):
`sudo nano /boot/config.txt`
add
`display_rotate=3` at the bottom of the file.
exit with >Ctrl-O< to save and >Ctrl-X< to exit the file. reboot [ ' sudo reboot' ] for the change to take effect.

