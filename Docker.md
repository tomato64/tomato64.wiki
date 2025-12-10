While there isn't any GUI integration for Docker yet, it is available via command line.
The following recipes guide you though the installation/configuration/removal of Docker and its containers. 

## Setting up Docker on T64
```
cgroupfs-mount
# or (newer releases)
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