When you log into the workstation, there are two running docker images. An attacker and a victim image.

You can access them through the following commands:
- sudo docker exec -it attacker /bin/bash
- sudo docker exec -it victim /bin/bash

Let's log into the victim first.