In this portion of the lab, we'll be looking at some of the ways an SDN can defend itself against attacks. If you remember we briefly discussed the active defense honeypot network, well in the following exercise we will get to build it and see it in action. This is a fairly complex and detailed lab, so please follow the instructions carefully.

Navigate to the blue-team-exercises folder with the following command:

`cd ~/DC26/blue-team-exercises/blue-team-workstation`

Run the below command to build the topology for this lab.

`./runBlueTeam.sh`

This will provide output similar to the below:


We just deployed three switches in a loop topology with three docker hosts connected. An attacker, a victim, and a "honeyhost". As you can see flows were already pushed to the switches which represent the normal flows in a network

![lab setup](https://github.com/ackSec/DC26/blob/master/labs/blob/blueteam1.jpeg)

