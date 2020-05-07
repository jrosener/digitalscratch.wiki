Debian stable packages are available in 64 bits only.

### Debian 10
Add the repository, update your package list and install DigitalScratch:  
* `wget -qO - http://www.digital-scratch.org/debian/julien.rosener@digital-scratch.org.gpg.key | sudo apt-key add -`
* `sudo add-apt-repository "deb http://www.digital-scratch.org/debian/ stable main"`
* `sudo apt-get update`
* `sudo apt-get install digitalscratch`
