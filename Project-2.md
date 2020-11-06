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

## Setting up a Network
For my initial project I will be setting up an environment with 3 hosts and a switch which will be running an OpenFlow controller.

Running the command:

 `$ sudo mn --topo single,3 --mac --switch ovsk --controller remote`

This command;
* Sets up 3 virtual hosts with individual IP addresses
* Creates a switch in the kernel with 3 ports (will have OpenFlow later)
* Each host is connected to the switch
* The MAC address is equal to its IP
* Allows for configuration of OpenFlow to connect to a remote controller

## Useful Mininet Commands
From the Mininet console, the following commands are useful for checking the state of the virtual environment.

To see a list of nodes available, run;

`mininet> nodes` 

To see a list of available commands, run;

`mininet> help`

To run a single command on a node, prepend the command with the name of the node. For example;

`mininet> h1 ifconfig`

Runs the 'ifconfig' command on host 1.

To watch debugging output run the command:

`mininet> xterm h1 h2`

## ovs-ofctl
`ovs-ofctl` is a utility that comes with Open vSwitch and it is used to control and visualize the flow table on a switch. This tool will be useful for debugging communications between different nodes passing through a switch. Creating another terminal on and running the command:

` $ sudo ovs-ofctl show s1`

This command pulls up the flow table of the switch and shows any active ports and connections. 

The command:

` $ sudo ovs-ofctl dump-flows s1` 

shows any connections that have gone through the switch interfaces. This includes the source and destination address within the network.

## Wireshark
Mininet Emulator includes the OpenFlow Wireshark dissector pre-installed. This can be used to watch OpenFlow protocol messages. Wireshark can be run by entering the command:

`$ sudo wireshark &`

In the menu bar click on Capture -> Interfaces -> Start next to the loopback interface. To set up for the OpenFlow control traffic, type 'of' in the filter box. Press apply the filter to all traffic.

## Resources
[OpenFlow Tutorial](https://github.com/mininet/openflow-tutorial/wiki)

[Mininet Documentation](http://mininet.org/walkthrough/)