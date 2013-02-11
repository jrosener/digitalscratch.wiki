### Install DigitalScratch
There are 2 possibilities to install DigitalScratch on Windows: build yourself or install pre-build packages.
* [[Build Digital-Scratch on Windows|Build-DigitalScratch-on-Windows]]
* [[Install Digital-Scratch on Windows|Install-DigitalScratch-on-Windows]] Coming soon.

### Setup the DJ environment.
* Plug turntable outputs to sound card inputs.
* Plug sound card outputs to mixer inputs.  
![DJ setup](images/digitalscratch-mix_setup.png)

### Install ASIO sound card drivers.
TODO

### Install/configure Jack sound server
Jack (which is required to use DigitalScratch) is a sound server: all sound applications are sending and getting sound from it. One of the best feature is to connect sound card inputs and outputs to applications and also applications together. When DigitalScratch starts, it connects sound card inputs and outputs with it (this is the default behavior, you can change it). More info about this project: [JACK](http://jackaudio.org/).

Install : TODO

### Start Jack with realtime capabilities
Run : TODO, update screenshot
![Jack](images/screenshot-jack.png)

### Start DigitalScratch
TODO, update screenshot
![DigitalScratch](images/screenshot-main-small.png)

Look at the _Connect_ section of QJackCtl, it should have connected DigitalScratch to your sound card, feel free to change it by inserting a sound effect application for example.  
![Jack connections](images/screenshot-jack_connect.png)

You are ready to mix: load a track on a _Deck_ section and start your timecoded vinyl.
