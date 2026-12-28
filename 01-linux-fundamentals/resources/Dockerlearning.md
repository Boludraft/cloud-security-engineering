 ## Initializing a docker container ##

 Goal - installing docker to self host n8n on my computer.

 what i have learnt so far
 - I have been able to install docker using sudo via linux terminal which code `sudo apt install docker.io -y`.
 - I have been able to install n8n image through docker by pulling with `docker pull n8nio/n8n`.
 - I can also verify my docker images using `docker images`, and this can be used to check the amount of images active on docker.
 - I can start docker using `sudo systemctl start docker`.


 first error gotten when staring docker

![Docker error when starting Docker](../images/dockererr.png)

what caused the error?

`Docker runs its daemon with root privileges, but my regular Linux user lacks permission to communicate with it through the Docker socket, so I need sudo or Docker group membership to execute Docker commands.`

Solution.

- I will always run docker using sudo except in other cases.


## Ending a docker instance ##

it is advisable to end the docker instance befor ending docker itself so as to safely end any application that is being spinned up.

- for example stopping n8n from running i will use `sudo docker stop n8n`.
- Then followed by stopping docker itself with `sudo snap stop docker`




| Action | Command |
|---|---|
| Start Docker (Snap) | `sudo snap start docker.dockerd` |
| Start n8n | `sudo docker start n8n` | This can be used for other container names, just a reference 
| Stop n8n | `sudo docker stop n8n` | This can also be used for other container reference 
| Stop Docker (Snap) | `sudo snap stop docker.dockerd` |
| Check containers | `sudo docker ps -a` |