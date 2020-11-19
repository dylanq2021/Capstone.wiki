# Project 2
Project 2 is focused on getting familiar with Mininet Emulator and discovering how to set up an environment in which to set up white-box switching. The goal is to learn basic commands and determine which will be the best route to take for the next steps in my project. This project was also involved in determining what I want to use for my controller. I am planning on working with POX using the Python scripting programming language to set up my switch configurations.

## Objectives
* Setup Mininet Emulator
* Setup test environment
* Configure a switch
* Setup hosts
* Set up monitoring

## Project Resources
[Project Board](https://github.com/dylanq2021/Capstone/projects/1)

[[References]]

[Project 2 Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e6344fca-0396-4748-988e-ac780104583e)

# Documentation

## Development Tools
These are the tools that I will be using as I work with Mininet in Project 2.
* **VirtualBox** console terminal: connects to OpenFlowTutorial. This is the one created when you started up the VM. You can't copy and paste from this tutorial page to the console terminal, so it's a bit of a pain. Minimize this NOW, if you haven't already done so. Once you've used it to set up networking, it won't be needed.
* **SSH** terminal: connects to OpenFlowTutorial. Created by using putty on Windows or SSH on OS X / Linux, as described in the previous section. Copy and paste should work on this terminal.
* **xterm** terminal: connects to a host in the virtual network. Created in the next section when you start up the virtual network. Will be labeled at the top with the name of the host.

The following tools are incorporated with OpenFlow:
* **OpenFlow Controller**: sits above the OpenFlow interface. The OpenFlow reference distribution includes a controller that acts as an Ethernet learning switch in combination with an OpenFlow switch.
* **OpenFlow Switch**: sits below the OpenFlow interface. The OpenFlow reference distribution includes a user-space software switch.
* **ovs-ofctl**: command-line utility that sends quick OpenFlow messages, useful for viewing switch port and flow stats or manually inserting flow entries.
* Wireshark: general (non-OF-specific) graphical utility for viewing packets. The OpenFlow reference distribution includes a Wireshark dissector, which parses OpenFlow messages sent to the OpenFlow default port (6633) in a conveniently readable way.
* **iperf**: general command-line utility for testing the speed of a single TCP connection.
* **Mininet**: network emulation platform. Mininet creates a virtual OpenFlow network - controller, switches, hosts, and links - on a single real or virtual machine. More Mininet details can be found at the Mininet web page.
* **cbench**: utility for testing the flow setup rate of OpenFlow controllers.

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

To allow hosts to communicate with each other, a flow table needs to be configured on the switch because any traffic going to the switch stays there unless the switch knows what to do with the packets. As a root user, use the commands:

`# ovs-ofctl add-flow s1 in_port=1,actions=output:2`
 
`# ovs-ofctl add-flow s1 in_port=2,actions=output:1`

This forwards packets coming from port 1 to port 2 and vice-versa. 

## Wireshark
Mininet Emulator includes the OpenFlow Wireshark dissector pre-installed. This can be used to watch OpenFlow protocol messages. Wireshark can be run by entering the command:

`$ sudo wireshark &`

In the menu bar click on Capture -> Interfaces -> Start next to the loopback interface. To set up for the OpenFlow control traffic, type 'of' in the filter box. Press apply the filter to all traffic.

## Creating a Switch
The first step is to set up a controller platform based on whichever programming language is most comfortable for you. The options are Java (Beacon, Floodlight), Python (POX, Ryu, NOX), or Ruby (Trema). For my project I will be working with Python POX.

POX is a Python-based SDN controller platform which is focused on research and education. More details can be found on [the POX wiki](https://noxrepo.github.io/pox-doc/html/).

**NOTE:** if there is another reference controller running from before it must be stopped.

`$ sudo killall controller`

The following commands should also be used to restart Mininet to ensure there is nothing else running in the background and to get a new kernel switch.

`$ sudo mn -c`

`$ sudo mn --topo single,3 --mac --controller remote --switch ovsk`

If POX is not installed, or if you want another version of POX, it can be downloaded from the POX GitHub repository.

`$ git clone http://github.com/noxrepo/pox`

`$ cd pox`

A basic hub example can be run using:

`$./pox.py log.level --DEBUG misc.of_tutorial`

Once the message:

INFO:openflow.of_01:[Con 1/1] Connected to 00-00-00-00-00-01

DEBUG:misc.of_tutorial:Controlling [00-00-00-00-00-01 1]

Is displayed, OpenFlow has connected to the switch and a basic OpenFlow switch has been created.

## Verify Hub Behavior with tcpdump
With the hosts being able to ping each other and see the same traffic, this is the traffic that moves through a hub. This can be visualized by creating xterms for each host and view the traffic going through each one. To set up three terms run the command:

`mininet> xterm h1 h2 h3`

This will bring up an xterm window for each host. In the xterms for h2 and h3, run `tcpdump` to print packets seen by the host:

`tcpdump -XX -n -i h2-eth0`

`tcpdump -XX -n -i h3-eth0`

In the xterm for h1 send a ping command:

`ping -c1 10.0.0.2`

## Reflections and Next Steps
Project 2 went smoothly and there were not many issues that came up as I worked with Mininet. The biggest issue I came upon was remembering to set up the flow table on the switch between the hosts. As I move forward with my project, I will be working on the switch configuration, as well as implementing monitoring with SDN as best I can.

## Resources
[Mininet Documentation](http://mininet.org/walkthrough/)

[POX Wiki](https://noxrepo.github.io/pox-doc/html/)

[OpenFlow Tutorial](https://github.com/mininet/openflow-tutorial/wiki)
