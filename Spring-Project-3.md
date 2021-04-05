## Deliverable Statement
Sprint project 3 will wrap up the unfinished aspects of sprint project 2, then I will move into setting up SDN protocols and a few small SDN projects. Some of the SDN projects I want to work with include a load balancer, dynamic traffic flow policies, high availability and redundancy, and possibly support for cloud and on-premise hybrid integrations.

## Objectives
* Finish setting up OpenDaylight
* Setup OpenFlow
* Begin SDN projects
  * Load balancer
  * Traffic control polocies
  * Avaialability & Redundancy
* Setup Project Floodlight

## Discrete Tasks
[Tasks](https://github.com/dylanq2021/Capstone/projects/2#card-51160319)

## Video
[Sprint 3 Report](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3675c91a-28ac-4453-8a39-ad01000036c9)

## Documentation
After continued troubleshooting with OpenDaylight even after resorting back to an older version, compatibility with Mininet kept throwing new errors so I decided to work with project floodlight which has more up-to-date documentation. 

## What is Project Floodlight
Project Floodlight is an open-source OpenFlow controller that is designed to work with switches, routers, virtual switches, and access points. Floodlight also has its own pre-built VM which includes the controller, IDE, and other tools needed to use Floodlight. 

### Prerequisites
* Favorite Linux platform
* Java development kit
  * JDK 8 for Floodlight master and above
  * JDK 7 for Floodlight v1.2 and below
* Ant or Maven to build
* Python development package
* Eclipse IDE

### Download and Build
Floodlight can be downloaded from Github. Follow the following steps to either download and install a new copy of Floodlight or update an existing installation of Floodlight.

**Installing Floodlight from Scratch**
```$ git clone git://github.com/floodlight/floodlight.git
$ cd floodlight
$ git submodule init
$ git submodule update
$ ant 
$ sudo mkdir /var/lib/floodlight
$ sudo chmod 777 /var/lib/floodlight
```

**Updating an Existing Floodlight Installation**
```$ cd floodlight
$ git pull origin master
$ git submodule init
$ git submodule update
$ ant
```
## Running Floodlight in the Terminal
Assuming Java is in your path, you can directly run the floodlight.jar file produced by ant from within the floodlight directory.

`$ java -jar target/floodlight.jar`

Floodlight will start running and print log and debug output to your console.

## Eclipse IDE
It's also possible to set up, develop and run Floodlight through Eclipse. Rather than setting up projects manually, it's easy to use the Eclipse ant target.

`$ ant eclipse`

This creates several files: Floodlight.launch, Floodlight_junit.launch, .classpath, and .project. From these you can set up a new Eclipse project.
* Open eclipse and create a new workspace
* File -> Import -> General -> Existing Projects into Workspace. Then click "Next".
* From "Select root directory" click "Browse". Select the parent directory where you placed floodlight earlier.
* Check the box for "Floodlight". No other Projects should be present and none should be selected.
* Click Finish.

### Running Floodlight in Eclipse
* Click Run->Run Configurations
* Right Click Java Application->New
* For Name use FloodlightLaunch
* For Project use Floodlight
* For Main use net.floodlightcontroller.core.Main
* Click Apply

To run Floodlight click on the drop-down arrow next to the Play button and select the proper target to run.

## Simulating A Network
Now that Floodlight is running, you need to attach it to an OpenFlow network. One of the best tools for this is Mininet, a network simulation tool.

`$ sudo mn --controller=remote,ip=<controller ip>,port=6653 --switch ovsk,protocols=OpenFlow13`

## Web GUI
Floodlight comes equipped with a web-based GUI exposed through the controller's REST API. Every feature flaunted by the GUI uses a vanilla REST API under the hood.

The Floodlight GUI is not only an easy way to get started using the controller, but it is also a handy debugging tool. The Floodlight GUI provides a way for users to view controller state information, connected switches, inter-switch links, devices/hosts on the network, flows installed in switch flow tables, and the overall network topology. OpenFlow statistics can be viewed using the web GUI and are displayed in an easy-to-read, tabular fashion.

The GUI provides read and write access to the controller, meaning it allows one to modify the network state in addition to query it. For example, the Static Flow Pusher module has a GUI front end for easy flow insertion. Other controller modules and features are also exposed in the Floodlight GUI.

### Access the GUI
The GUI can be accessed by pointing your favorite browser to the following URL:

http://<controller-ip>:8080/ui/index.html

## References
[[References]]