/etc/modprobe.d/blacklist
```
blacklist sg
blacklist iscsi_tcp
blacklist libiscsi
blacklist scsi_transport_iscsi
```

disable kernel_modules
```
CONFIG_BLK_DEV_BSG
CONFIG_CHR_DEV_SG
CONFIG_SCSI_ISCSI_ATTRS
CONFIG_BLK_DEV_BSG
CONFIG_CHR_DEV_SG
```
