As of version 1.7.0, vm-bhyve experimentally supports suspend and resume, which save the entire virtual machine state to disk, pause execution, and restore it later to continue from the same point. This feature is also referred to as *hibernation*.

## Disclaimer

- The suspend/resume feature is still experimental
- The feature that suspends all VMs on host shutdown is not yet robust

Also, as mentioned in the COMPATIBILITY section in [bhyvectl(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyvectl&manpath=FreeBSD+14.3-RELEASE&format=html), backwards compatibility of the snapshot file is not guaranteed.

> The snapshot file format is not yet stable and is subject to future changes. Backwards compatibility support for the current snapshot file format is not guaranteed when future changes are made.
 
## Requirements

- FreeBSD 13 or later
- FreeBSD kernel and userland must be rebuilt with `BHYVE_SNAPSHOT` enabled
- Suspend must be explicitly enabled in the vm-bhyve config


### Source build options

Add the following option to **/etc/src.conf**.

```
WITH_BHYVE_SNAPSHOT=yes
```

### Kernel config

Create a file with the following contents at `/usr/src/sys/amd64/conf/GENERIC-BHYVESNAPSHOT`.

```
include       GENERIC
ident         GENERIC-BHYVESNAPSHOT
options       BHYVE_SNAPSHOT
```

### Enable suspend in vm-bhyve config

```shell
# vm set suspend=on
```

## Practical Examples

### Suspend a running VM

A VM named freebsd is running.

```shell
# vm list
NAME               DATASTORE  LOADER           CPU  MEMORY  VNC                  AUTO     STATE
freebsd            default    bhyveload        1    256M    -                    No       Running (70492)
```

Execute `vm suspend <name>` to suspend.

```shell
# vm suspend freebsd
Suspending freebsd
```


```shell
# vm list
NAME               DATASTORE  LOADER           CPU  MEMORY  VNC                  AUTO     STATE
freebsd            default    bhyveload        1    256M    -                    No       Suspended
```


### Resume a suspended VM

Simply execute the `vm start` command to resume. If the VM is suspended, it will resume; otherwise, it will perform a cold start.

```shell
# vm start freebsd
Starting freebsd
  * found guest in /bhyve/freebsd
  * found saved vm state, resuming...
```


### Discard the saved state of the suspended VM

To discard the saved state, execute the `vm discard <name>` command. This is equivalent to forcibly powering off the VM, and any unsaved data will be lost.


```shell
# vm discard freebsd
Are you sure you want to remove the saved state of this virtual machine (y/n)? y
```

```shell
# vm list
NAME               DATASTORE  LOADER           CPU  MEMORY  VNC                  AUTO     STATE
freebsd            default    bhyveload        1    256M    -                    No       Stopped
```