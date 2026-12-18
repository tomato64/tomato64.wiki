> [!WARNING]
> **This page is deprecated.** Tomato64 now manages Docker from the web interface (**Docker** menu: Stacks, Containers, Access, Images, Apps, Settings), and the manual steps below are no longer needed. See the current documentation on the Tomato64 wiki: **https://tomato64.org/wiki/docker-stacks**

## Old instructions (deprecated)

While there isn't any GUI integration for Docker yet, it is available via command line.
The following recipes guide you though the installation/configuration/removal of Docker and its containers. 

## Setting up Docker on T64
```
# NOTE ONE OR THE OTHER NOT BOTH!
# older versions possibly x86 mount command
cgroupfs-mount
# newer firmware versions flint2 mount command 
mount -t cgroup2 none /sys/fs/cgroup
```

## Running the Docker daemon
```
start-stop-daemon -b -S -n dockerd -x dockerd -- --data-root="/opt/var/lib/docker"
```

You can trigger the above commands manually or place them into the GUI under Init Scripts for automatic execution at boot.
At this point the Docker process should be running and be ready to serve your containerise needs.

## Installing and running Docker containers
Containers, as you know, can be installed directly online. One Docker container example you can try is openspeedtest.
```
docker run --restart=no --name openspeedtest -d -p 3000:3000 -p 3001:3001 openspeedtest/latest
```

The above directive starts the openspeedtest container manually only (one-off) as soon as Docker is brought up. If you prefer to run your container automatically instead, make sure to tweak the `--restart` parameter. Once the container is operational you can access the container web interface on your router https://IP:3000 in this specific case.

## Automatically running a container when Docker starts
```
docker run --restart=unless-stopped --name openspeedtest -d -p 3000:3000 -p 3001:3001 openspeedtest/latest
# or if your container is already created just modify the starting policy for it
docker update --restart=unless-stopped openspeedtest
```

## The web interface way: Portainer
One container you should really consider if you are to use containers is Portainer which provides an easy to use Web GUI to automate Docker tasks via a web interface.
```
docker run -d -p 9000:9000 -p 9443:9443 --name portainer --restart=unless-stopped -v /opt/var/lib/docker/portainer_data:/data -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer-ce:latest
```
After this access the Administration Interface on https://ROUTERIP:9443


## Stop/Uninstall procedure

List the installed containers:
```
docker container ls
```

To a stop specific container
```
docker stop openspeedtest
```

To remove a container from the router and free up storage
```
docker rm openspeedtest
# optionally prune the volume
docker volume prune
```

Stop Docker
```
start-stop-daemon -K -n dockerd
umount /sys/fs/cgroup
```

These final steps should restore your system config without any Docker implication.