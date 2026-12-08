# Kali VM on KVM

**Status:** `libvirtd` and the `default` NAT network are Built. I checked Dec 7 2026. I defined the VM, and it is shut off.

`libvirtd` is active. I defined the Kali VM in libvirt as `KALI`. It is currently shut off, and it boots on demand. I have not recorded a boot in these notes yet.

My VM uses NAT. It is not an isolated lab. A network with no path to my house is [planned](../lab-network/isolated-lab-design.md) and is not built.

## Verification

- [ ] `libvirtd` is still active
- [ ] `default` is still active and set to autostart
- [ ] I have booted `KALI` once, and I have written the date down
- [ ] I can see the USB Wi-Fi adapter inside the guest
- [ ] I have only used it on my own network

TODO: I still need to record one boot of `KALI`. It is defined and shut off. I have not written down a successful boot yet.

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

On Dec 7 2026 my host showed only the built-in `wlan0`. I did not detect the Ralink USB adapter. It was likely unplugged, so it was not present in the guest either.

My rule for that adapter is the same as the rest of this repo. I only touch my own network.

TODO: When I plug the adapter in, I will run `iw dev` in the guest and record whether it appears. I will not include a MAC address.

## Snapshots

The practice I want is a clean snapshot before an experiment, so I can revert the VM. I am labeling that as the intended habit. I am not claiming a snapshot library exists yet.

## Related

- [Isolated lab design](../lab-network/isolated-lab-design.md) (Planned)
- [Targets](../lab-network/targets.md) (Planned)
