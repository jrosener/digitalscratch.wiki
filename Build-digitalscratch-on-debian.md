### Source code
Get source code:
* `git clone https://github.com/jrosener/digitalscratch.git master`

### libdigitalscratch
1. Install required packages (Debian stable):
 * `sudo apt-get install build-essential qt-sdk`
2. Build and install:  
 * `cd libdigitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`

### digitalscratch
1. Install required packages (Debian stable):
 * `sudo add-apt-repository "deb http://www.digital-scratch.org/debian/ stable main"`
 * `sudo apt-get update`
 * `sudo apt-get install libmpg123-dev libjack-jackd2-dev libsamplerate0-dev libflac-dev libkeyfinder-dev`
2. Build and install:
 * `cd digitalscratch`
 * `qmake`
 * `make`
 * `sudo make install`
