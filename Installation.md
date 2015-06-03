## Burn the Raspbian image
https://www.raspberrypi.org/downloads/

## Install packages

* sudo apt-get -y install libnl-genl-3-dev
* sudo apt-get -y install libssl-dev
* sudo apt-get -y install iw
* sudo apt-get -y install ethtool
* cd
* git clone git://git.drogon.net/wiringPi
* cd wiringPi
* sudo ./build
* cd
* git clone https://github.com/ebulanik/aircrack-ng.git
* make
* make install
* sudo airodump-ng-oui-update

## Run

* sudo airmon-ng start wlan0
* sudo airodump-ng wlan0mon

## Wiring

