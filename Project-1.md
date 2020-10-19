# Project 1
## Researching & Documenting NOS
Before I can begin working on physically setting up and testing with white-box switching I need to determine which opensource tools I want to use. Project 1 will be primarily focused on narrowing down which NOS I want to use on the switch. Initial research gave me a two options to look into; ONOS and Cumulus.

## Objectives
* Research NOS
* Choose NOS
* Setup NOS (When applicable)

## Project Plans
[Project 1 Milestones](https://github.com/dylanq2021/Capstone/projects/1) (Changed since beginning a new project)

[References](https://github.com/dylanq2021/Capstone/wiki/References)

[Project 1 Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a669979c-f4ab-4022-b98f-ac590023f53e)

## ONOS
ONOS provides a control plane for a SDN, network management components like switches, as well as software programs to provide communication services to hosts on the network. ONOS can also be used to allow communications to neighboring networks, but for this project I will not be looking into this.

ONOS is written in Java as bundles which is a language I would need to learn as I have not used it before. There are, however, many resources and guides on setting up ONOS applications and some of which may only require small reconfigurations which I would be able to figure out.

Hardware requirements for ONOS are as follows:
* 2 CPU cores
* 2 GB RAM
* 10 GB SSD/HDD
* 1 NIC (any speed)

These are the minimum requirements, but because the environment I will be setting up will not be very large, I should easily be able to have enough resources available.

ONOS requires 5 ports to be open for functionality:
* 8181 - for REST API and GUI
* 8101 - access to ONOS CLI
* 9876 - intra-cluster communication
* 6653 - for OpenFlow 
* 6640 - for OVSDB 

## Cumulus
Cumulus is a Linux based network OS which allows for automation, customization, and scalability using web-scale principles. Cumulus Linux also has the ability to use traditional Linux and networking tools such as SNMP, SPAN/ERSPAN, and integrates with monitoring tools such as Collectd, Nagios, and Ganglia. Having a Linux base allows for compatibility with many Linux based software which makes troubleshooting easier.

Signing up for Cumulus allows quick and easy access to a variety of resources and services such as downloads to software packages to their Cloud virtual data center which can be used for testing and exploring use cases for Cumulus Linux.

When looking around on the Cumulus Linux website, I did notice that some features had been locked down since NVIDIA acquisitioned the company. This is something I will have to consider if I move forward using Cumulus because, unlike with ONOS, I am having to spend more time looking for documentation and access to the Cumulus code.

There is ample documentation from the Cumulus website to get started which can be found [here](https://cumulusnetworks.com/learn/resources/guides/securing-cumulus-linux) and I may test out Cumulus on the bare-metal switch and see how much customizability I have and if there is enough to make a project out of the resources.

## Conclusion
After my initial research of both ONOS and Cumulus Linux, I am leaning towards using ONOS initially because it is more open-source and I feel that there is more freedom for setting up my own environment. ONOS has an abundance of documentation and looking through the GitHub on it, there is a lot of room to explore new ideas that could be implemented into my final capstone design. Cumulus Linux is open-source, but I feel it is more locked down and is being marked more as a product instead of a tool. I may utilize the cloud virtualization for testing purposes and if I like it, I could switch to using Cumulus Linux as my Capstone project. 

## Update
Because of hardware availability problems in acquiring a network switch to work with, my initial project is going to have to be altered in some way. My options are to work with virtual equipment in the Cumulus Cloud environment, use a Mininet Emulator, or use Raspberry Pi's to work with OpenFlow.

## Mininet Emulator
Mininet is a network emulator which creates a network of virtual hosts, switches, controllers, and links. Mininet hosts run standard Linux network software, and its switches support OpenFlow for highly flexible custom routing and Software-Defined Networking. Because Mininet runs real code and has a real Linux Kernel and network stack, the code developed and tested on Mininet, for an OpenFlow controller, modified switch, or host, can move to a real system with minimal changes for testing, performance evaluation, and deployment.

## Raspberry Pi's and OpenFlow
While typical network enterprises use network switches to handle SDN, Raspberry Pi's can be used to test SDN in a smaller environment to determine if SDN is a viable solution. The OpenFlow protocol is developed by the Open Networking Foundation (ONF) and gives remote access to the control plane in switches and routers, which connect to a controller on TCP port 6653. The controller is then able to add, modify and remove packet matching rules and actions. Zodiak FX is a 4-port 10/100M Ethernet switch that can be used for SDN experimentation at an affordable price.


## Resources
[Cumulus Linux Site](https://cumulusnetworks.com/products/cumulus-linux/)

[Cumulus Guide](https://cumulusnetworks.com/learn/resources/guides/securing-cumulus-linux)

[ONOS Site](https://www.opennetworking.org/onos/)

[ONOS GitHub](https://github.com/opennetworkinglab/onos)

[ONOS Documentation](https://wiki.onosproject.org/display/ONOS/ONOS)

[Mininet Emulator Github](https://github.com/mininet/mininet)

[Raspberry Pi and OpenFlow](https://www.rs-online.com/designspark/software-defined-networking-with-raspberry-pi-openflow-and-zodiac-fx)