# Project 1
## Researching & Documenting NOS
Before I can begin working on physically setting up and testing with white-box switching I need to determine which opensource tools I want to use. Project 1 will be primarily focused on narrowing down which NOS I want to use on the switch. Initial research gave me a two options to look into; ONOS and Cumulus.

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