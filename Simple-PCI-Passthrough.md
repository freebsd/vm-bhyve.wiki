This gives an overview of how to passthrough a PCI device on FreeBSD.

## Requirements

- CPU supports IOMMU (a.k.a VT-d)
    - check for this by running `# acpidump -t | grep DMAR`
        - no output means that IOMMU is not enabled / present
        - output similar to this: `  DMAR: Length=168, Revision=1, Checksum=67,` means that IOMMU is present
- PCI device supports MSI
    - check for this by running `# pciconf -lvc <name of device> | grep MSI`
        - e.g. 
        ```
        # pciconf -lvc igb0 | grep MSI

            cap 05[50] = MSI supports 1 message, 64 bit, vector masks  <---------- MSI
            cap 11[70] = MSI-X supports 10 messages, enabled

        ```
        
## Instructions

1. Ensure that vmm is loaded at boot by adding the following line to `/boot/loader.conf`:

```
vmm_load="YES"
```

2. Determine the bus/slot/function of the PCI device that you want to pass to the virtual machine by running `# pciconf -l <name of device>`:
    
```
# pciconf -l igb0

igb0@pci0:2:0:0:        class=0x020000 rev=0x01 hdr=0x00 vendor=0x8086 device=0x1521 subvendor=0x8086 subdevice=0x5001
```

The bus/slot/function is taken from the start of the output.
`igb0@pci0:2:0:0:` means that the bus/slot/function is 2/0/0.
`igb2@pci1:3:0:1:` means that the bus/slot/function is 3/0/1.

3. Add the following line to `/boot/loader.conf` to mask the device from the host:

```
pptdevs="2/0/0"
```

Multiple devices are separated by spaces:

```
pptdevs="2/0/0 3/0/1"
```

4. Reboot the host and ensure that the device name has changed to start with `ppt`:

```
# pciconf -l | grep ppt

ppt0@pci0:2:0:0:        class=0x020000 rev=0x01 hdr=0x00 vendor=0x8086 device=0x1521 subvendor=0x8086 subdevice=0x5001
```

You can also check whether vm-bhyve recognises that the device is available to passthrough:

```
# vm passthru

DEVICE     BHYVE ID     READY        DESCRIPTION
ppt0       2/0/0        Yes           I350 Gigabit Network Connection   <----- Available to passthrough
igb1       2/0/1        No           I350 Gigabit Network Connection
igb2       2/0/2        No           I350 Gigabit Network Connection
igb3       2/0/3        No          I350 Gigabit Network Connection
```

5. Add a `passthru` line to the virtual machign config file containing the host's `ppt` bus/slot/function and the virtual machine's slot:function (where you want the device to be on the VM):

For example, to pass `ppt0@pci0:2:0:0:` to `2:0` in the virtual machine:

```
loader="uefi"
bhyve_options="-w"
graphics="no"
cpu=1
memory=256M
network0_type="virtio-net"
network0_switch="public"
disk0_type="nvme"
disk0_name="disk0.img"
uuid="bdb27bd9-a9bb-11f0-81ae-a0369f64c9a4"
network0_mac="58:9c:fc:0e:5c:77"
passthru0="2/0/0=2:0"                       <------------ Add this line
```

*I think the choice of slot:function on the virtual machine can be arbitrary*

6. Restart the virtual machine and check whether the device has been passed through:

For example, on the OpenBSD guest from the previous step:

```
# pcidump

Domain /dev/pci0:
 0:0:0: unknown unknown
 0:2:0: Intel I350                          <----------- Success
 0:4:0: unknown unknown
 0:5:0: Qumranet Virtio Network
 0:31:0: Intel 82371SB ISA
```
