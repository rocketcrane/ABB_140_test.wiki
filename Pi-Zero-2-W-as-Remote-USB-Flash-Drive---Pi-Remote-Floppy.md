adapted from https://magpi.raspberrypi.com/articles/pi-zero-w-smart-usb-flash-drive

```
sudo nano /boot/config.txt

//append to end:
dtoverlay=dwc2

sudo nano /etc/modules

//append to end:
dwc2

//256MB
sudo dd bs=1M if=/dev/zero of=/piusb.bin count=256
sudo mkdosfs /piusb.bin -F 32 -I

sudo mkdir /mnt/usb_share
sudo nano /etc/fstab

//append to end:
/piusb.bin	/mnt/usb_share	vfat	users,umask=000	0	2

sudo mount -a

//CHANGED FROM TUTORIAL!
sudo modprobe g_mass_storage file=/piusb.bin stall=0 ro=0 removable=1

//can try dismount
sudo modprobe -r g_mass_storage

sudo apt-get update sudo apt-get install samba winbind -y

sudo nano /etc/samba/smb.conf

//append to end:
[usb] browseable = yes path = /mnt/usb_share guest ok = yes read only = no create mask = 777

sudo systemctl restart smbd.service

//THE FOLLOWING SCRIPT DOESN’T SEEM TO WORK (Raspian Bullseye, Pi Zero 2 W)
sudo pip3 install watchdog
cd /usr/local/share sudo wget http://rpf.io/usbzw -O usbshare.py sudo chmod +x usbshare.py
cd /etc/systemd/system
 sudo nano usbshare.service

//append to end:
[Unit] Description=USB Share Watchdog
[Service] Type=simple ExecStart=/usr/bin/python /usr/local/share/usbshare.py Restart=always
[Install] WantedBy=multi-user.target

sudo systemctl daemon-reload sudo systemctl enable usbshare.service sudo systemctl start usbshare.service
//END NON-WORKING SCRIPT

//my own additions to tutorial
 sudo nano /etc/rc.local

//append before “exit 0”:
sudo modprobe g_mass_storage file=/piusb.bin stall=0 ro=0 removable=1

//to set up Pi Floppy:

sudo mkdir /mnt/floppy
sudo dd bs=1M if=/dev/zero of=/piflop.bin count=256
sudo mkdosfs /piusb.bin -F 32 -I

//unmount current OTG drive if necessary
sudo modprobe -r g_mass_storage

sudo modprobe g_mass_storage file=/piflop.bin stall=0 ro=0 removable=1

//now go to windows and format the drive with the USB_Floppy_Manager_v1.40i tool (can be found on various corners of the internet)

sudo nano /etc/fstab

//append to end:
/piflop.bin	/mnt/floppy	auto	users,umask=000	0	2

sudo mount -o loop,rw piflop.bin

sudo nano /etc/rc.local

//change to piflop.bin
sudo modprobe g_mass_storage file=/piflop.bin stall=0 ro=0 removable=1

sudo nano /etc/samba/smb.conf

//change to /mnt/floppy
[usb]
browseable = yes
path = /mnt/floppy
guest ok = yes
read only = no
create mask = 777

sudo systemctl restart smbd.service

//just in case script works, modify it
cd /usr/local/share

sudo nano usbshare.py 

//change to piflop.bin, and change WATCH_PATH
CMD_MOUNT = "modprobe g_mass_storage file=/piflop.bin stall=0 ro=0 removable=1"
WATCH_PATH = "/mnt/floppy"

sudo systemctl daemon-reload sudo systemctl enable usbshare.service sudo systemctl start usbshare.service

sudo modprobe -r g_mass_storage
sudo modprobe g_mass_storage file=/piflop.bin stall=0 ro=0 removable=1
```