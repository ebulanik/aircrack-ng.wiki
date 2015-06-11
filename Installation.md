## Burn the Raspbian image
https://www.raspberrypi.org/downloads/

## Install packages

* sudo apt-get -y update
* sudo apt-get -y install libnl-genl-3-dev
* sudo apt-get -y install libssl-dev
* sudo apt-get -y install iw
* sudo apt-get -y install ethtool
* sudo apt-get -y install git
* cd
* git clone git://git.drogon.net/wiringPi
* cd wiringPi
* sudo ./build
* cd
* git clone https://github.com/ebulanik/aircrack-ng.git
* cd aircrack-ng
* sudo make
* sudo make install
* sudo airodump-ng-oui-update

## Run

* sudo airmon-ng start wlan0
* sudo airodump-ng wlan0mon

## Wiring
Connect the door sensor between pin#06 and pin#16
![Connect the door sensor between pin#06 and pin#16](http://www.element14.com/community/servlet/JiveServlet/previewBody/73950-102-4-309126/GPIO_Pi2.png)


