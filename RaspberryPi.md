## DietPi

### Flashing img
- `sudo apt-get install p7zip-full`
- `7z x DietPi*.7z`
- `ls -l /dev/disk/by-uuid/` - see where the USB is connected (sda1)
- `sudo dd if=DietPi_RPi-ARMv6-Buster.img of=/dev/sda`

## USB OTG
- `config.txt` - add `dtoverlay=dwc2`
- `cmdline.txt` - add `modules-load=dwc2,g_ether` after `rootwait`

### Ethernet fallback

- Edit `/etc/dhcpcd.conf`

```
## define static profile
profile static_eth0
static ip_address=192.168.0.6/24
static routers=192.168.0.201
static domain_name_servers=192.168.0.201

## fallback to static profile on eth0
interface eth0
fallback static_eth0
```