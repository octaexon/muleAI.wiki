### Preamble

You are here to **build your own mule** and you want as much control as possible over the build.  Well,
it is not a short process, but it is relatively straightforward, in the sense that every challenge is
surmountable. 

The two steepest cliffs from the software side are the provisioning of the tensorflow and opencv libraries.
These are not just simple pip install commands.  They must be built for the raspberry pi from
source.  There are existing tutorials online for the opencv build and we reproduce one here.  However, we
did not manage to build tensorflow ourselves on the pi and we are using a third-party cross-compilation
openly available.  More on these matters below.

This tutorial assumes a MacOS operating system for the base computer. We hope the PC version does
not differ too much. On theRPi-side, we are expecting a Raspberry Pi 3 Model B, a Picamera (for the
Picamera section), a PWM controller (for the I2C section).


### Formatting the sdcard

Insert the sdcard and find the disk number:
```bash
df
```
The appropriate entry will be mounted on /Volumes. We are interested in the disk number from 
the filesystem column:
```bash
/dev/disk2s1 
```
From now on we shall refer to this as X. 
Then format the disk to FAT32:
```bash
sudo diskutil eraseDisk FAT32 boot MBRFormat /dev/diskX
```

### Raspberry Pi image

* Download Buster Lite to your Mac:
```bash
wget http://downloads.raspberrypi.org/raspbian_lite_latest
```
* Unzip:
```bash
unzip raspbian-lite-latest.zip
```
This will unzip the enclosed image to something like:
```
<datestamp>-raspbian-<tag>-lite.img
```
* Unmount the disk and burn the image:
```bash
sudo diskutil umount /dev/diskXs1
sudo dd bs=32m if=<datestamp>-raspbian-<tag>-lite.img of=/dev/rdiskX
```
where X should be replaced with the appropriate disk number.
* We wish to conduct a headless setup of the raspberry pi so we need to ensure that ssh is enabled
  at the outset. With this in mind, remount the card (it should be automatically mounted at /Volumes/boot) 
  and simply create an empty ssh file within this boot folder:
```bash
sudo diskutil mount /dev/diskXs1
touch /Volumes/boot/ssh
```
* Eject the sdcard:
```bash
sudo diskutil eject /dev/diskXs1
```

### Pi initialization
* Place the sdcard into the raspberry pi, connect the raspberry pi using an ethernet cable to your router and boot up.
* Find the raspberry pi on your local network. So from you Mac:
```bash
arp -a
```
to find "everything" that is on your network. (Not necessarily, routers are pretty mean at times).
In general, the output can be pretty cryptic so it might worth typing the command with the
raspberry pi disconnected from the router, in order to see what it new. 
* Once you have its network address, e.g. 192.168.178.33, you are ready to ssh:
```bash
ssh pi@192.168.178.33
```
It may even resolve the default hostname for you, so you might be able to:
```bash
ssh pi@raspberrypi
```
The default user is _pi_ and the default password is _raspberry_.
*  Perform some initialization and (optional) customization:
```bash
sudo raspi-config
```
Then, expand the filesystem (necessary) under _> 7 Advanced Options > A1 Expand Filesystem_, change hostname (optional, but we changed ours to *mule*) under _> 2 Network Options > N1 Hostname_, change password (optional but advised obviously) under _> 1 Change User Password_.
Upon finishing these, you will be directed to perform a reboot (to actually expand the filesystem).
Do so, you will be disconnected, so reconnect through ssh once again. 

### Wifi setup
* With the ssid and passphrase of your local network, you can
  generate an encrypted version: 
```bash
wpa_passphrase <ssid> <passphrase>
```
For example, on the network "asdfasdf" with passphrase "qwerqwer", the output of:
```bash
wpa_passphrase asdfasdf qwerqwer
```
is
```bash
network={
	ssid="asdfasdf"
	#psk="qwerqwer"
	psk=196706ebd5bde679730d964f0f42439a9e9350719d092ff022f684938275de08
}
```
* Append this output to /etc/wpa_supplicant/wpa_supplicant.conf using:
```bash
wpa_passphrase <ssid> <passphrase> | sudo tee --append /etc/wpa_supplicant/wpa_supplicant.conf
```
Do not forget to delete the unencrypted password line #psk="qwerqwer" using an editor, for example:
```bash
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
* Reconfigure the wifi:
```bash
wpa_cli -i wlan0 reconfigure
```
* See https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md for more
  information.


### Environment setup
* Update and upgrade the system:
```bash
sudo apt-get update && sudo apt-get upgrade
```
* Install version control (if you wish to tinker, as well as to pull the various repositories):
```bash
sudo apt-get install git
```
* Switch your shell of choice if it is not bash (in our case zsh).  But first, load a very hand
zsh plugin manager:
```bash
git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
chsh -s $(which zsh)
```
In order for the switch to take effect, logout and back in through ssh.

### Python environment
* To control python environments, we like to use pyenv.  With zsh plugin manager this is very
  simple:
```bash
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
```
after which all you need to do is add _pyenv_ to the list of plugins in your _.zshrc_ file.
From here we can install multiple versions of python and associate them to various folders.
However, for the pyenv installer to work, we need ensure some dependencies. So first:
```bash
sudo apt-get install libssl-dev
```
Furthermore, to quell some warnings and ensure a full install of the python extensions, add:
```bash
sudo apt-get install libbz2-dev libreadline-dev libsqlite3-dev
```
Now the pyenv installer should work and one can install an appropriate python3 version:
```bash
pyenv install 3.7.5
```
* Pyenv has an associated library that provides nice virtual environment control:
```bash
git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv
```
So one can create a virtual environment for a specific installed python version:
```bash
pyenv virtualenv 3.7.5 mule-env
```
and now we can create a directory for the mule vehicle and associate a virtual environment to it:
```bash
mkdir ~/.mule && cd $_
pyenv local mule-env
```
* As added sugar, you might also like to download the [__spaceship__ prompt](https://github.com/denysdovhan/spaceship-prompt)
for oh-my-zsh, which can be configured to display the current pyenv virtual environment.

### Downloads
* Let us create a directory to hold any downloaded files:
```bash
mkdir ~/.downloads
```

### Tensorflow installation
* Tensorflow for the Raspberry Pi is now available as a pip install from the piwheels package
  repository.  Tensorflow has numpy as a dependency.  In order for numpy to work, we need some
  linear algebra shared object files installed on our Pi:
  ```bash
  sudo apt-get install libatlas-base-dev
  ```
  Then, a simple:
  ```bash
  sudo apt install tensorflow
  ```
  should work. However, we wish to migrate to tensorflow 2.0 and, at the time of writing, this is 
  not available at piwheels. Thankfully, [PINTO0309 @ github](https://github.com/PINTO0309/Tensorflow-bin) 
  has gone through the significant pain of compiling these natively for the Pi. We provide a version 
  here within the _whl_ folder of the repository.  It may be installed using:
  ```bash
  pip install whl/<tensorflow-wheel-filename>
  ```

### Opencv installation
* OpenCV for the Raspberry Pi is now available as a pip install from the piwheels package
  repository. First, get some dependencies:
```bash
sudo apt install libpango-1.0-0 libatk1.0-0 libcairo-gobject2 libpangocairo-1.0-0 
sudo apt install libtiff5 libwebp6 libavcodec58 libavutil56 libavformat58 libgdk-pixbuf2.0-0 
sudo apt install libgtk-3-0 libilmbase23 libjasper1 libcairo2 libswscale5 libopenexr2
```
There were some additional dependencies that were not evident from the package website:
```bash
sudo apt install libhdf5-dev
```
Then, install the headless extended version into the virtual environment:
```bash
pip install opencv-contrib-python-headless==4.1.0.25
```
Note that we choose a specific version as the latest often has issues.

### muleAI
At last ready for some intelligence. Let's get the mule going.
```bash
mkdir Development && cd $_
git clone https://github.com/bmj-autonomous/muleAI.git
```
