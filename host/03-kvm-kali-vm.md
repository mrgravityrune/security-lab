# Kali VM on KVM

**Status:** `libvirtd` and the `default` NAT network are Built. I checked Dec 7 2026 at 7:01 PM Pacific. `KALI` was running.

`libvirtd` is active. I defined the Kali VM in libvirt as `KALI` (`qemu:///system`). I booted it, and it was running: 3 vCPUs, 4 GiB RAM, and one virtio NIC on libvirt's default NAT network. Autostart is off.

My VM uses NAT. It is not an isolated lab. A network with no path to my house is [planned](../lab-network/isolated-lab-design.md) and is not built.

## Verification

- [ ] `libvirtd` is still active
- [ ] `default` is still active and set to autostart
- [x] I have booted `KALI` once, and I have written the date down
- [ ] I can see the USB Wi-Fi adapter inside the guest
- [ ] I have only used it on my own network

## Install

On EndeavourOS (Arch-based):

```bash
sudo pacman -S qemu-full libvirt virt-manager dnsmasq
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt <USER>
# I log out and back in so the group applies
```

## Network

My VM is on libvirt's `default` NAT network:

```bash
sudo virsh net-start default
sudo virsh net-autostart default
```

I am not bridging the VM to my laptop's Wi-Fi. A Wi-Fi client interface cannot be bridged. The access point drops frames from MAC addresses that did not associate to it. NAT avoids that.

The first time I started `default`, it failed because firewalld did not have libvirt's zone. See [incident 08](../troubleshooting/incident-08-libvirt-nat.md). That incident is resolved. On Dec 7 2026 the `default` NAT network was active and set to autostart.

I am stating this plainly: NAT means the VM can reach the internet. It is not isolated from my network either, in the sense that isolation would require an internal or host-only network with no NAT for targets. That design is planned. It is not what this VM uses today.

## USB Wi-Fi adapter

I mean to pass a USB Wi-Fi adapter into the VM: Linksys WUSB600N v1, Ralink RT2870. Linux supports monitor mode on that chipset.

In virt-manager I use Add Hardware, then USB Host Device.

On Dec 7 2026 at 7:01 PM Pacific the Linksys adapter was on the host as a second wireless interface, `wlan1`, in managed mode, next to the built-in `wlan0`. The chipset is Ralink RT2870, USB ID 1737:0071. I have not passed it through to the `KALI` guest. The VM config has no hostdev, so `iw dev` inside the guest is still pending.

My rule for that adapter is the same as the rest of this repo. I only touch my own network.

TODO: I will pass the RT2870 adapter through to `KALI` with a USB hostdev and confirm it with `iw dev` in the guest. I will not record a MAC address.

## Snapshots

The practice I want is a clean snapshot before an experiment, so I can revert the VM. I am labeling that as the intended habit. I am not claiming a snapshot library exists yet.

## Related

- [Isolated lab design](../lab-network/isolated-lab-design.md) (Planned)
- [Targets](../lab-network/targets.md) (Planned)
