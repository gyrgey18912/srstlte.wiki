#!/bin/bash
#This will install automatically the SRSLTE and SDR on your computer.
#SRSLTE
#USRPB210

printf "install packages\n"

sudo apt-get update
sudo apt-get install git -y
sudo apt-get install libboost-all-dev -y
sudo apt-get install libusb-1.0-0-dev -y
sudo apt-get install python-mako -y
sudo apt-get install doxygen -y
sudo apt-get install python-docutils -y
sudo apt-get install cmake -y
sudo apt-get install build-essential -y


printf "install UHD packages"
printf "please connect the USRP b210"
sudo add-apt-repository ppa:ettusresearch/uhd -y
sudo apt-get update
sudo apt-get install libuhd-dev -y
sudo apt-get install libuhd003 -y
sudo apt-get install uhd-host -y
cd ~
sudo /usr/lib/uhd/utils/uhd_images_downloader.py
printf "show some usrp information on your screen"
uhd_find_devices
uhd_usrp_probe

printf "install SRSLTE"
cd ~
sudo apt-get install libfftw3-dev -y
sudo apt-get install libmbedtls-dev -y
sudo apt-get install libboost-program-options-dev -y 
sudo apt-get install libboost-thread-dev -y
sudo apt-get install libconfig++-dev -y
sudo apt-get install libsctp-dev -y
git clone https://github.com/srsLTE/srsLTE.git
cd srsLTE && mkdir build && cd build
cmake ../ && make && make test
sudo make install
sudo ldconfig
sudo srsran_install_configs.sh user
printf "please check your profile, you can use this command to run your srslte on your computer"
printf "cd ~"
printf "sudo srsepc"
printf "sudo srsenb"