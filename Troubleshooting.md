
# Linux
## ### Getting emergency mode screen on boot up every time
SD Card was not unmount before removed from computer 
https://ubuntu-mate.community/t/getting-emergency-mode-screen-on-boot-up-every-time/2626/3
```
sudo umount /dev/mmcblk0p1
sudo fsck /dev/mmcblk0p1

sudo umount /dev/mmcblk0p2
sudo fsck /dev/mmcblk0p2
```