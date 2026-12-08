# Incident 08: libvirt default network would not start

**Status:** Resolved. Checked Dec 7 2026: `libvirtd` is active, and the `default` NAT network is active and set to autostart.
**Date:** Nov 7 2026. Confirmed Dec 7 2026.
**Where:** `coyote`, EndeavourOS (Arch-based), virt-manager and libvirt.

## Symptom

virt-manager only offered me a bridge to the Wi-Fi interface, so the VM had no usable network. Then `virsh net-start default` failed. It could not find the `libvirt` firewalld zone.

## Diagnosis

I cannot bridge a Wi-Fi client. The access point drops frames from MAC addresses that did not associate. I used libvirt's NAT network instead, and I read the error from `virsh`.

## Root cause

firewalld was already running when I installed libvirt, so firewalld had not loaded libvirt's zone. A service-name typo (`firewall` instead of `firewalld`) cost me one attempt.

## Fix

```bash
sudo systemctl restart firewalld
sudo systemctl restart libvirtd
sudo virsh net-start default
sudo virsh net-autostart default
```

If that still fails, I set `firewall_backend = "nftables"` in `/etc/libvirt/network.conf`.

On Dec 7 2026 the network was up, so I closed this incident. The current state is on the [Kali VM page](../host/03-kvm-kali-vm.md).

## Lesson

How I attach a VM depends on the kind of link my host has. After I install software that adds a firewall zone, I restart the firewall daemon.
