Welcome to the smartestmirror wiki!

## Jetson-TX2

Jetson-TX2-SDK and updates can be found here: http://developer.nvidia.com/embedded-computing

Currently, Ubuntu 16.04 LTS (xenial) is installed together with the complete JetPack-L4T-3.1 bundle.

Additional software installed:
* libcec-dev libcec3  python-libcec cec-utils


## System-stuff

* Rotate display: (ssh -X, DISPLAY=:0) xrandr --output HDMI-0 --rotate right
* udev-rule for motionsensing: SUBSYSTEMS=="usb", ATTRS{idProduct}=="7523", ATTRS{idVendor}=="1a86", SYMLINK+="arduino_motionsensor"

## Software-Framework

Possibilities:
* Python-Qt5 for GUI-display, Javascript-Web-App to manage users and widget-placement