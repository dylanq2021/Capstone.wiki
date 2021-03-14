## Deliverable Statement
Moving away from my old sprint 2 project with ONOS, my new project will be to focus on working with OpenDaylight which is an open-source project that serves as a platform for SDN and network device monitoring.
## Objectives
* Setup new virtual machine for OpenDaylight to run on
* Configure OpenDaylight
* Reconfigure Mininet
* Setup OpenDaylight GUI
## Discrete Tasks
[Tasks](https://github.com/dylanq2021/Capstone/projects/2#card-51160319)

## Documentation
OpenDaylight (ODL) is a popular open-source SDN controller framework. I will use the Mininet network emulator to create a virtual SDN network for OpenDaylight to control.

### Setting up OpenDaylight VM
To build the OpenDaylight virtual machine, I downloaded the [Ubuntu Server ISO image](https://ubuntu.com/download/server) from the ubuntu.com website. I then proceeded to install it in a new VM in VMWare Workstation. I allocated 2 CPUs and 4GB of RAM for the Server which is more than enough for OpenDaylight to work with. In the VM setting, I enabled two network adapters, one for NAT, and another for a host-only network.

### Configure OpenDaylight VM Interfaces
Setting up the network interfaces for OpenDaylight was done by using the IP command:

`ip addr show`

The two adapters I set up were listed as _ens33_ and _ens38_. The first adapter, _ens33_ is the NAT adapter while _ens38_ is the host-only adapter. The _ens38_ adapter would need to be assigned an IP address in order to be accessed locally on my host computer. The command:

`sudo dhclient ens38`

Assigns the next available IP to the OpenDaylight VM which can also be verified by rerunning: 

`ip addr show`

To ensure the interface retains its IP after a restart, the following edits must be made to _/etc/network/interfaces_

```
# the host-only network interface
auto ens38
iface ens38 inet dhcp
```

### Connect to OpenDaylight VM using SSH
For simplicity, I will setup SSH into my OpenDaylight box from my host computer to avoid some limitations of running it in a VM. From my host computer, I opened a command prompt and ran the command:

`ssh -X username@localipaddress`

I am now connected to my OpenDaylight VM.

### Install Java
The OpenDaylight SDN controller is a Java program so I installed the Java run-time environemnt with the following command:

```
$ sudo apt-get update
$ sudo apt-get install default-jre-headless
```
Set the JAVA_HOME environment variable. Edit the bashrc file

`nano ~/.bashrc`

Add the following line to the bashrc file:

`export JAVA_HOME=/usr/lib/jvm/default-java`

Then run the file:

`source ~/.bashrc`

### Install OpenDaylight
You can download the OpenDaylight software from the [OpenDaylight website](https://www.opendaylight.org/) or you can use wget to download to tar file.

`wget https://nexus.opendaylight.org/content/repositories/opendaylight.release/org/opendaylight/integration/opendaylight/0.12.1/opendaylight-0.12.1.zip`

Unpack the archive by running the following command:

`unzip opendaylight-0.12.1.zip`

Start controller and install the required tools with the following command:

```
# cd /root/opendaylight-0.12.1
# ./bin/karaf
```
After the ODL console is opened, perform the refresh of repositories with the next command:

`feature:repo-refresh`

Install feature needed by OpenDaylight:

`feature:install odl-ovsdb-library odl-restconf-all odl-ovsdb-southbound-api odl-ovsdb-southbound-impl odl-ovsdb-southbound-impl-rest`

After the features are installed, log out from the karaf:

`logout`

Finally, ensure that ODL listens to OnApp on 8181 and 6640 ports:

`netstat -lnp | grep java`

### OpenDaylight GUI
Now you can open a browser on your host system and enter the URL of the OpenDaylight User Interface. The default port is 8181 so an example URL would be
http://192.168.56.101:8181/index.html