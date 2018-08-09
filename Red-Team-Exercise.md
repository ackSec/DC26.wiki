Navigate to DC26/red-team-exercises by typing

`cd ~/DC26/red-team-exercises`

Run the script to build the environment:

`sudo -E python buildRedTeam.py`

It should look something like this:
![build env](https://github.com/ackSec/DC26/blob/master/labs/blob/redteam1.jpeg)

Now open a new tab and copy/paste the url from the workstation tab into it. This will open a new terminal window as such:

![new tab](https://github.com/ackSec/DC26/blob/master/labs/blob/redteam2.jpeg)

Now check that our attacker Docker images were started by typing the command

`sudo docker ps -a`

It should look something like the screenshot below. Once you identify that both mn.attacker1 and mn.attacker2 are running, you interact with them by entering the command:

`sudo docker attach mn.attacker1`

![running docker images](https://github.com/ackSec/DC26/blob/master/labs/blob/redteam3.jpeg)

![new tab](https://github.com/ackSec/DC26/blob/master/labs/blob/redteam6.jpeg)
