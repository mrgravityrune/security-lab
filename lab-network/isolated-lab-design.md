# Isolated lab design

**Status:** Planned. I have not built this network.

My Kali VM on `coyote` uses libvirt's default NAT network. That is a different thing. NAT can reach the internet. See [the VM page](../host/03-kvm-kali-vm.md).

## What I want

- The attacker VM and the target VMs sit on an internal or host-only network.
- That network is not bridged to the home LAN.
- Target VMs do not use NAT.
- Target VMs never touch the real LAN or the media server.
- I take a clean snapshot before I change a target, and I revert to it.

Later, a dedicated VLAN on the HP 1810-24G, with OPNsense. The reason I was given: scans from `coyote` would otherwise hit family phones, the TV, and the server. Those devices are not targets.

I have not done any of the VLAN work. The switch write-up is in the homelab repo: [HP 1810](https://github.com/mrgravityrune/homelab/blob/main/docs/07-managed-switch-hp1810.md).

## Verification

- [x] This network is still only a plan
- [x] I am not running a target VM on the home LAN

## Related

- [Targets](targets.md)
- [Scope](../SCOPE-AND-LEGALITY.md)
