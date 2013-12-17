### Source code
Get source code:
* `git clone https://github.com/jrosener/digitalscratch.git`
* `cd digitalscratch`

### libdigitalscratch
1. Install required packages (Ubuntu 13.10):
 * `sudo apt-get install build-essential qt5-default`
2. Build and install:  
 * `cd libdigitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`

### digitalscratch
1. Install required packages (Ubuntu 13.10):
 * `sudo apt-add-repository ppa:julien-rosener/digitalscratch`
 * `sudo apt-get update`
 * `sudo apt-get install libmpg123-dev libjack-jackd2-dev libsamplerate0-dev libflac-dev libkeyfinder-dev`
2. Build and install:
 * `cd digitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`
