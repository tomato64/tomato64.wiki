By default the root filesystem is mounted read/write, but for those who want to write protect it you can set nvram variable `fs_mount_ro` to `1`.  

This means unless you created a separate partition for /opt, or have a separate disk for /opt, that the /opt directory will also be read-only when `fs_mount_ro` is set to `1`.
```
nvram set fs_mount_ro=1
```
and then reboot (or fast-reboot)