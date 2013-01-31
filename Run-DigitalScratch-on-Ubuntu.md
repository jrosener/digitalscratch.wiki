### Install DigitalScratch
There are 2 possibilities to install DigitalScratch on Ubuntu: build yourself or install pre-build packages.
* [[Build Digital-Scratch on Ubuntu|Build-DigitalScratch-on-Ubuntu]]
* [[Install Digital-Scratch packages on Ubuntu|Install-DigitalScratch-packages-on-Ubuntu]]

### Setup the DJ environment.
* Plug turntable outputs to sound card inputs.
* Plug sound card outputs to mixer inputs.  
![DJ setup](images/digitalscratch-mix_setup.png)

### Install/configure Jack sound server
Jack (which is required to use DigitalScratch) is a sound server: all sound applications are sending and getting sound from it. One of the best feature is to connect sound card inputs and outputs to applications and also applications together. When DigitalScratch starts, it connects sound card inputs and outputs with it (this is the default behavior, you can change it). More info about this project: [JACK](http://jackaudio.org/).

Install [QJackCtl](http://qjackctl.sourceforge.net/) (a nice tool to manage Jack connections) which will also install the Jack environment:  
`sudo apt-get install qjackctl`

### Install low latency Linux kernel
In order to get maximum performance of your system youhave to install a Linux kernel with low latency capabilities:  
`sudo apt-get install linux-lowlatency`

Do not forget to restart your computer and select the low latency kernel at startup.

### Start Jack with realtime capabilities
Jack can be managed and configured with QJackCtl. So just start `qjackctl`.  
![Jack](images/screenshot-jack.png)

Before starting the Jack server, click on _Setup_ to configure Jack and your sound card. Do not forget to check the _Realtime_ option. This is an example with a ESI-U46DJ which provides 4 inputs and 6 outputs (using the alsa driver).  
![Jack configuration](images/screenshot-jack_config.png)

Then start Jack by clicking on the _Play_ button. Check that there is no errors, otherwise DigitalScratch won't work properly.

### Start DigitalScratch
Just run `digitalscratch`.  
![DigitalScratch](images/screenshot-main-small.png)

Look at the _Connect_ section of QJackCtl, it should have connected DigitalScratch to your sound card, feel free to change it by putting sound effect application for example.  
![Jack connections](images/screenshot-jack_connect.png)

You are ready to mix: load a track on a _Deck_ section and start your timecoded vinyl.

__Remark:__ Please not that as soon Jack was configured the first time, starting DigitalScratch will automatically starts Jack with the previous settings.