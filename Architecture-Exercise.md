## We are now in the architecture portion of the exercise

In this section, we'll practice what was discussed previously and set up/tear down an SDN and see the details of how it works.

After you clicked the "Workstation" connection in Guacamole, you'll be presented with the following screen:

![Jumpbox Dashboard](https://s3.amazonaws.com/public-dc26/workstation.jpeg)

**Section 1: Lab Setup / Network Architecture**

_**INSERT Architecture Flow Image**_

Synopsis:  In this section, we will be working on (as a class) the following items that were discussed earlier in the presentation: 

A) Setting up a SDN Topology 

B) Blocking Traffic

C) Packet Analysis

D) Tearing down a SDN

**A) Setting Up a SDN**

Throughout this exercise, your “Workstation” will be used to build the SDN and interact with the “Controller”.  You will not be able to directly interact with the “Controller”.  

•	Click on the “Workstation” under “All Connections”.  You will be presented with the following screen:
 
![Jumpbox Dashboard](https://s3.amazonaws.com/public-dc26/workstation.jpeg)

•	Run the following command to setup the SDN topology: 

`sudo mn --switch ovs --controller=remote,ip=$CONTROLLER_IP,port=6653 --topo tree,dept=2,fanout=8`

Once the command has run completely, type the following command to verify that all hosts (h) and switches (s), exist in the environment: 

`pingall`

**B) Blocking Traffic**

It is time for you to get creative!  You will be running the command below to block traffic flow between two (2) hosts in your environment.  As you are typing in the command below, please make sure to edit the following sections: 
* Replace "insert switch mac address" with the switch mac address of your choice (e.g., "00:00:00:00:00:00:00:01")
* Replace "insert source host IP" with the host of your choice (e.g., 10.0.0.3)
* Replace "insert destination host IP" with the host of your choice (e.g., 10.0.0.4)

`curl -X POST -d '{"switch": "**insert switch mac address**", "name":"flow-mod-1", "cookie":"0", "table_id": 0, "priority":"32768", "idle_timeout": 0, "hard_timeout": 0, "match": "ipv4_src:**insert source host IP**", "match": "ipv4_dst:**insert destination host IP**", "match:eth_type:ipv4", "active":"true"}' http://**$CONTROLLER_IP:8080**/wm/staticentrypusher/json`

Once the command has run completely, type the following command to verify that the links between the source and destination hosts no longer exist: 

`pingall`

After going through the output of "pingall", you need to type the following command to clear the block flows that were just implemented: 

`curl -X GET -d '{"switch": "all"} http://$CONTROLLER_IP:8080/wm/staticentrypusher/clear/**switch mac address**/json`

* Make sure to replace "switch mac address" above with the mac address of the switch you implemented a block flow for.  

**C) Hello Packet Inspection**

Please type “exit” to exit the workstation.  Then click on “Home” to navigate to the dashboard.  

•	Click on “Controller” under “All Connections”.  

**D) Tearing Down an SDN**

Tearing down an SDN does not require too much work! 

Go to your SSH (jumpbox) and click on the "Workstation" under "Recent Connections".  

Enter the following commands: 

`exit`
* This will tear down the SDN infrastructure. Once the command is completely run, type the following command: 

`sudo mn -c`
* This command is used as a catchall to ensure that everything gets torn down in the environment.  It is used for good measure.  
