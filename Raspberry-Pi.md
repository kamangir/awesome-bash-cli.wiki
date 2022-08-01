`abcli` supports different versions of Raspberry Pi, [headless](#Headless) or [with a graphical user interface](#With-UI).

## Headless

1. Download the [latest Rapian Buster Lite](https://downloads.raspberrypi.org/raspbian_lite_latest).

2. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and select `Operating System` -> `Use custom` and select the image.

3. Press `Shift+Ctrl+X` to open `Advanced options`, then select `Set hostname` and enter a host-name. Now select `Enable SSH` and `Set password for 'pi' user` to `abcli2025`. Press `Save`.

4. After the write is complete, reinsert the SD card and run:

```
cp ~/git/awesome-bash-cli/assets/rpi-headless/rpi/wpa_supplicant.conf /Volumes/boot/
```

5. Eject the SD card, insert it in the Raspberry Pi and turn the motherboard on. After a short while run:

```
abcli ssh rpi <host-name>
```

6. Run `abclu seed headless_rpi clipboard` and paste in the ssh window.

7. Run `sudo raspi-config` -> `Interfacing Options` -> enable `Camera` and other interface as needed, thengo to `System Options` -> `Boot / Auto Login` -> `Console Autologin`. 

8. Run `sudo nano /boot/config.txt` and uncomment the line that reads `#hdmi_force_hotplug=1`, if it exists. If you wish to rotate the screen, add one of the following to the end of this file and then reboot:

```
display_rotate=0
display_rotate=1
display_rotate=2
display_rotate=3
```

## With UI

🚧 

---

Known issue: on `rpi4b` headless install raises `ERROR: Wheel 'tensorflow' located at /home/pi/tensorflow-2.2.0-cp37-cp37m-linux_armv7l.whl is invalid.`