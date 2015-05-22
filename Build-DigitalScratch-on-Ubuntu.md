### Source code
Get source code:
* `git clone https://github.com/jrosener/digitalscratch.git`
* `cd digitalscratch`

### libdigitalscratch
1. Install required packages (Ubuntu 15.04):
 * `sudo apt-get install build-essential qt5-default`
2. Build and install:  
 * `cd libdigitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`

### digitalscratch
1. Install required packages (Ubuntu 15.04):
 * `sudo apt-add-repository ppa:julien-rosener/digitalscratch`
 * `sudo apt-get update`
 * `sudo apt-get install build-essential qt5-default libjack-jackd2-dev libsamplerate0-dev libkeyfinder-dev libavformat-dev libavcodec-dev libavutil-dev qtmultimedia5-dev libqt5multimedia5-plugins libasound2-dev`
2. Build and install:
 * `cd digitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`
