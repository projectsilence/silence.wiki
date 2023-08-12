Currently, Silence is only available on Debian-based systems.  

To install, simply clone the repository, change the config files and run the install.sh script

```code
# clone the repo
$ git clone https://github.com/projectsilence/silence

# cd into the silence directory
$ cd silence

# change the config files -- see configs page for more info about the changes you will be required to make
$ nano setup-utils/silence
...

$ nano setup-utils/silence.service
...

$ nano setup-utils/silence.socket
...

$ nano nano setup-utils/torrc

# run the install script
$ sudo chmod +x install.sh

$ sudo ./install.sh
```
This script will install Silence

To update Silence:
```code
# run the update script
$ sudo chmod +x update.sh

$ ./update.sh
```

To uninstall Silence:
```code
# run the uninstall script
$ sudo chmod +x uninstall.sh

$ sudo ./uninstall.sh
```
