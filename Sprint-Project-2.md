## Deliverable Statement
My second sprint project is focused on setting up ONOS (Open Network Operating System) on my Mininet Emulator. Setting up ONOS will allow me to setup workflow for my flow tables more easily, as well as allowing for more refined options for managing and controlling my virtual network.

****UPDATE****
After some ONOS crashes and broken configurations in conjunction with my Mininet environment not translating, I have decided to move away from ONOS and instead will be working with OpenDaylight to monitor my Mininet emulator environment.

[[New Sprint Project 2]]
## Objectives
* Setup onons.py
* Configure onos.py
* Setup ONOS GUI
* Setup ONOS debugging
## Discrete Tasks
[Tasks](https://github.com/dylanq2021/Capstone/projects/2#card-51160319)

## Video
[Sprint 3 Report](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3675c91a-28ac-4453-8a39-ad01000036c9)

## Documentation
### onos.py Prerequisites
ONOS Java processes consume large amounts of memory. It is recommended to allocate 2-4 GB or more of RAM for each ONOS node. For my build, I have allocated 4 GB.

### Building ONOS
In order to run ONOS using onos.py, you will need a correctly built ONOS package in your VM.

`cd ~/onos`

`tools/build/onos-buck build onos`

### Running ONOS with onos.py
onos.py can now be run to start up a virtual ONOS cluster and network.

`cd ~/onos/tools/dev/mininet`

`sudo mn --custom onos.py --controller onos,1 --topo tree,2,2`

### Interacting with Mininet and ONOS
After ONOS starts and connects to the switches, a customized mininet CLI prompt should appear: `mininet-onos>`

Commands can now be run from both ONOS and mininet. For example, pingall is a mininet command andonos:apps or onos:balance-masters is an ONOS CLI command. The ONOS GUI can also be accessed by installing a GUI such as lxde (sudo apt-get install lxde) and then running a web browser directed at the IP address of the ONOS node. The default address will be be http://192.168.123.1:8181/onos/ui

### ONOS debugging option
ONOS debugger mode can be started with a node by running the command with a 'debug=True' option added:

`sudo mn --custom onos.py --controller onos,3,debug=True --topo torus,4,4`

## References
[[References]]
