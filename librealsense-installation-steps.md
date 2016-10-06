
# Make sure the camera is not connected while executing the following steps
```
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense/
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install libusb-dev
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && udevadm trigger
./scripts/patch-uvcvideo-ubuntu-mainline.sh
./scripts/install-r200-udev-fix.sh
sudo modprobe uvcvideo #Don't forget to execute this
qtcreator
```
Select all.pro and from the top-left menu click Clean -> Run qmake -> Build
