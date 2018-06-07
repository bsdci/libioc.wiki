Resource Limits
===============

To limit jails or jail process resources the host needs to have the `kern.racct` tunable enabled:

```sh
[ `/sbin/sysctl -qn kern.racct.enable` -lt 1 ] && \
	echo "kern.racct.enable=1" >> /boot/loader.conf && \
	reboot
```

Available Resource Limits
-------------------------

Resource limits can be configured according to the `rctl` man page.

Example
-------

A jails memory consumption can be limited to not exceed 128M by setting the `vcpu` configuration property:

```sh
ioc create -b -n limited-jail vcpu=vmem:deny=128M/jail
```