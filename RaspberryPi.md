## DietPi

### Flashing img
- `sudo apt-get install p7zip-full`
- `7z x DietPi*.7z`
- `ls -l /dev/disk/by-uuid/` - see where the USB is connected (sda1)
- `sudo dd if=DietPi_RPi-ARMv6-Buster.img of=/dev/sda`

