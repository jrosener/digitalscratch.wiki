### Source code
Get source code:
* `git clone https://github.com/jrosener/digitalscratch.git`
* `cd digitalscratch`

### libdigitalscratch
1. Install required packages (Ubuntu 20.04):
 * `sudo apt-get install build-essential qt5-default`
2. Build and install:  
 * `cd libdigitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`

### digitalscratch
1. Install required packages (Ubuntu 20.04):
 * `sudo apt-add-repository ppa:julien-rosener/digitalscratch`
 * `sudo apt-get update`
 * `sudo apt-get install build-essential qt5-default qtmultimedia5-dev libqt5multimedia5-plugins libjack-jackd2-dev libasound2-dev libsamplerate0-dev libkeyfinder-dev libavformat-dev libavcodec-dev libavutil-dev libswresample-dev`
2. Build and install:
 * `cd digitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`
