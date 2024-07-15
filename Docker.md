While there isn't any GUI integration for docker, it is available for those wanting to play around with it.  
To start the docker daemon run the following code or put into the init scripts

```
cgroupfs-mount
dockerd --data-root="/opt/var/lib/docker" &
```
After that the docker should work to start creating containers.