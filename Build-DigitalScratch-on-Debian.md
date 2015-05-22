### Source code
Get source code:
* `git clone https://github.com/jrosener/digitalscratch.git`

### libdigitalscratch
1. Install required packages (Debian stable):
 * `sudo apt-get install build-essential qt5-default`
2. Build and install:  
 * `cd libdigitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`

### digitalscratch
1. Install required packages (Debian stable):
 * `wget -qO - http://www.digital-scratch.org/debian/julien.rosener@digital-scratch.org.gpg.key | sudo apt-key add -`
 * `sudo add-apt-repository "deb http://www.digital-scratch.org/debian/ stable main"`
 * `sudo apt-get update`
 * `sudo apt-get install build-essential qt5-default libjack-jackd2-dev libsamplerate0-dev libkeyfinder-dev libavformat-dev libavcodec-dev libavutil-dev qtmultimedia5-dev libasound2-dev`
2. Build and install:
 * `cd digitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`
