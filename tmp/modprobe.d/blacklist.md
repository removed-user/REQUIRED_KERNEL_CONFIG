Parameters that belong in `/etc/modprobe.d/blacklist`

Technically this should be "just about"/practically any kernel modules that you wouldn't want to bake in... 

though some require replacements.

So, when thats the case, it should be noted
```
blacklist sg
blacklist iscsi_tcp
blacklist libiscsi
blacklist scsi_transport_iscsi
```
