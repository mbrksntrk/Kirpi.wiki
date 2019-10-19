## Operating System
### Raspbian OS
![](https://www.raspbian.org/static/common/raspbian_logo.png)

The project software runs on Raspbian Operating System which is developed Debian distro for Raspberry Pi.  Raspbian OS should be downloaded from official website and flashed into microSD card to run it. NOOBS can be used for installing the image file into MicroSD card. The project requires minimum 32 GB of storage. 

The official webpage of Raspbian OS is [raspbian.org](https://www.raspbian.org/)

## Updates & Dependencies
Kirpi project software depends on updated OS and different libraries on the OS. Internet connection, VNC service and SSH service should be activated after OS installation.  These commands will update pre-installed packages and libraries: 
Project requires some Python 3 libraries should be installed by the following command on the system to run the script without any dependency problem.

`apt update && apt upgrade`

`pip3 install Adafruit_DHT datetime signal requests json ftplib gtts`

Also, FM radio transmitter program should be cloned in home directory of user by following git command:

`git clone https://github.com/ChristopheJacquet/PiFmRds.git`

## Password setting
Raspbian is a Linux distro which based on Debian. The default user password should be changed after installation in order to use it for SSH and remote desktop (VNC) connections. Password can be changed by `passwd` command. After command entered, terminal will ask you for new password twice.

![1](https://user-images.githubusercontent.com/32896514/67152315-11fc8700-f2dc-11e9-9c5e-ab9764c55b3b.png)

## Enable SSH and VNC 
Project required remote shell and remote desktop connection for easy control and debugging. VNC is not strictly necessary but required for setting up the system without external display. In order to enable SSH and VNC the following instructions should be done: 
* On your Raspberry Pi, boot into the graphical desktop.
* Select Menu > Preferences > Raspberry Pi Configuration > Interfaces.
* Ensure **VNC** and **SSH** is Enabled.

Testing the connection is essential after these steps. 

***

➡️ [Hardware Setup](https://github.com/mbrksntrk/Kirpi/wiki/4-Hardware-Setup)