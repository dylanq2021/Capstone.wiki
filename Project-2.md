## Setting Up Mininet Emulator
I set up Mininet in VMWare Workstation using a pre-built image from [here](http://mininet.org/download/)

The default login for the emulator is:
* User: mininet
* Password: mininet

To confirm network connectivity running `ifconfig -a` shows all the interfaces and their corresponding addresses.

If there is no IP address assigned, running `sudo dhclient ethX` where is 'X' is the interface name.

Mininet Emulator also has a GUI. Runn the command:

`$ sudo apt-get update && sudo apt-get install xinit lxde virtualbox-guest-dkms`

and then

`startx`

stats the GUI.