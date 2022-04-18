- [ ]  install current Rasbian-Version on a Micro SD-Card (_SD Card Formatter_ & _Win32DiskImager_ on Win10)
- [ ] boot into the Rasbian:
     - set [orientation of the screen](https://www.raspberrypi-spy.co.uk/2017/11/how-to-rotate-the-raspberry-pi-display-output/) (I do like it turned 90° CW):
`sudo nano /boot/config.txt`
add
`display_rotate=3` at the bottom of the file, for the newest version of respberry you do need `lcd_rotate=3` instead of display_rotate.
exit with >Ctrl-O< to save and >Ctrl-X< to exit the file. reboot [ `sudo reboot` ] for the change to take effect.
- [ ] activate ssh, through `sudo raspi-config`

- [ ] follow https://docs.magicmirror.builders/getting-started/installation.html

> ## Manual Installation
>     Download and install the latest Node.js version:
>     `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
>     `sudo apt install -y nodejs`


>     Clone the repository and check out the master branch: `git clone https://github.com/MichMich/MagicMirror`
>     Enter the repository: `cd MagicMirror/`
>     Install the application: `npm install`
>     Make a copy of the config sample file: `cp config/config.js.sample config/config.js`
>     Start the application: `npm run start`

--> clean and fresh MagicMirror up and running.


## install modules: 

- [ ] [MMM-DWD-WarnWeather](https://github.com/LukeSkywalker92/MMM-DWD-WarnWeather)
--> do Use WarnCellID instead of region (see MMM-DWD-Warnwether - Issue #15)
- [ ] [MMM-MyCommute](https://github.com/qistoph/MMM-MyCommute)
- [ ] [KirAsh4/calendar_monthly](https://github.com/KirAsh4/calendar_monthly/)


## install autostart for Mirror
- [ ]  https://github.com/MichMich/MagicMirror/wiki/Auto-Starting-MagicMirror
- [ ]  https://forum.magicmirror.builders/topic/4656/auto-start-does-not-work/6