If you want to work on vm-bhyve's arm64 support but don't have arm64 hardware running FreeBSD, you can get a usable arm64 FreeBSD host on an Apple silicon Mac. bhyve runs nested inside it, so vm create and vm start work and guests boot for real. 

##  Requirements

* a Mac with M3 or later. Apple only exposes EL2 to guests from M3 onwards, and without EL2 the FreeBSD guest can't be a hypervisor
* macOS 15 or later
* QEMU 11 or later

Quick compatibility checks:

```
python3 - <<'EOF'
import ctypes
from ctypes import byref, c_bool, c_int, POINTER
lib = ctypes.CDLL("/System/Library/Frameworks/Hypervisor.framework/Hypervisor")
fn = lib.hv_vm_config_get_el2_supported
fn.argtypes, fn.restype = [POINTER(c_bool)], c_int
out = c_bool(False)
print("el2 supported:", fn(byref(out)) == 0 and out.value)
EOF
```

### Firmware

The EDK2 that ships with Homebrew's qemu (edk2-stable202408) hangs forever at EL2. It reaches the DXE phase and then spins in the event loop without ever getting to BdsDxe, so you get a few firmware messages and a dead console. Use a newer build, for example the aarch64 one from https://retrage.github.io/edk2-nightly/. You might want to pin its hash, it's a rolling nightly.

### Starting the host VM

Grab a FreeBSD arm64 image from one of the mirrors, decompress it and grow it a little:
```
base=https://download.freebsd.org/ftp/releases/VM-IMAGES/15.1-RELEASE/aarch64/Latest
img=FreeBSD-15.1-RELEASE-arm64-aarch64-BASIC-CLOUDINIT-zfs.raw.xz

curl -fLO "$base/$img"

want=$(curl -fsSL "$base/CHECKSUM.SHA256" | awk -v f="($img)" '$2 == f {print $4}')
[[ "$(shasum -a 256 $img | awk '{print $1}')" == "$want" ]] && echo ok || echo MISMATCH

xz -dk "$img"
mv "${img%.xz}" freebsd.raw
truncate -s 40G freebsd.raw
```

## The cloud-init seed

The images have no password set, and console input doesn't reach the guest at EL2 (see the last section), so ssh is the only way in and cloud-init will put your ssh key in:

```
mkdir -p seed
cat > seed/meta-data <<EOF
instance-id: fbsd-arm64-001
local-hostname: fbsd-arm64
EOF
cat > seed/user-data <<EOF
#cloud-config
users:
  - name: freebsd
    groups: wheel
    shell: /bin/sh
    ssh_authorized_keys:
      - $(cat ~/.ssh/id_ed25519.pub)
EOF

hdiutil makehybrid -quiet -iso -joliet -default-volume-name CIDATA -o seed.iso seed
```
The volume label has to be CIDATA or cloud-init won't find the seed. Root ssh stays disabled, the image ships PermitRootLogin no and cloud-init doesn't change that, so log in as freebsd and su - root has no password.


## Boot the VM

```
qemu-system-aarch64 \
  -machine virt,accel=hvf,virtualization=on \
  -cpu host -smp 4 -m 8192 \
  -bios edk2-el2.fd \
  -drive if=virtio,file=freebsd.raw,format=raw,cache=writeback \
  -drive if=virtio,file=seed.iso,format=raw,readonly=on \
  -netdev user,id=n0,hostfwd=tcp:127.0.0.1:2222-:22 \
  -device virtio-net-pci,netdev=n0 \
  -device virtio-rng-pci \
  -nographic
```

`virtualization=on` is the part that matters as there is no `-accel hvf,nested=on`. Without it the guest runs at EL1, `has_hyp()` returns false, and `vmm.ko` refuses to load with "Processor doesn't have support for virtualization".

`seed.iso` is a cloud-init NoCloud image carrying your ssh key, since the stock images have no password set. You want ssh anyway, see below.

### Checking the host can actually run bhyve

```
# kldload vmm
# dmesg | grep vgic
vgic0: <Virtual GIC v3> on gic0
# ls /dev/vmmctl
/dev/vmmctl
```

`vmm.ko` appearing in kldstat isn't enough on its own because vmm needs `has_hyp()` and a working virtual GIC. If you see "vmm: No vgic found" then QEMU isn't using Apple's in-kernel GIC, so don't pass kernel-irqchip=off.

### Running a guest
```
pkg install vm-bhyve u-boot-bhyve-arm64
vm init
vm switch create public
vm switch add public vtnet0
vm create -t freebsd-arm64 myguest
vm start myguest
```

Things that don't work

The host VM can't reboot. The second boot dies in the firmware with "Synchronous Exception at 0x46A4C284". It's Apple's in-kernel GIC not being reset properly - QEMU pushes the reset state back register by register but never calls `hv_gic_reset()`. Turning the in-kernel GIC off does fix reboot, but it also removes the virtual GIC that vmm needs, so that's not a way out. I run qemu with -action reboot=shutdown and a small supervisor that starts it again, which makes reboot work at the cost of a new qemu process each time.

Serial console input doesn't reach the guest at EL2. Output is fine. The same firmware at EL1 takes input normally, so it's EL2 specific rather than a firmware bug. Use ssh.

dhclient steals your guests' DHCP leases. This one isn't macOS specific and will bite any DHCP-addressed hypervisor. FreeBSD's cloud images set `ifconfig_DEFAULT="SYNCDHCP accept_rtadv"`, so devd runs dhclient on every interface that appears, vm-bhyve's tap interfaces included. The tap takes the address meant for the guest, and connecting to it lands on the hypervisor's own sshd instead. Move the setting onto the physical interface:

```
sysrc ifconfig_DEFAULT=""
sysrc ifconfig_vtnet0="SYNCDHCP accept_rtadv"
```