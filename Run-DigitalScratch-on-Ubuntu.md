### Install DigitalScratch
There are 2 possibilities to install DigitalScratch on Ubuntu: build yourself or install pre-build packages.
* [[Build Digital-Scratch on Ubuntu|Build-DigitalScratch-on-Ubuntu]]
* [[Install Digital-Scratch packages on Ubuntu|Install-DigitalScratch-packages-on-Ubuntu]]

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

Before starting the Jack server, click on _Setup_ to configure Jack and your sound card.
![Jack configuration](http://jrosener.github.com/digitalscratch/screenshots/screenshot-jack_config.png)

### Start DigitalScratch