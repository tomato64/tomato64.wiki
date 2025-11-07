While there isn't any GUI integration for docker, it is available for those wanting to play around with it.  
To start the docker daemon run the following code or put into the init scripts

```
cgroupfs-mount
or (newer releases)
mount -t cgroup2 none /sys/fs/cgroup

start-stop-daemon -b -S -n dockerd -x dockerd -- --data-root="/opt/var/lib/docker"
```
After that the docker should work to start creating containers.
<br>
<br>
One docker container example you can try is openspeedtest.
```
docker run --restart=unless-stopped --name openspeedtest -d -p 3000:3000 -p 3001:3001 openspeedtest/latest
```