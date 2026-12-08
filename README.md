# Security lab

These are my notes on my pentest laptop, the lab network I have not built yet, and a study plan I have not started checking off.

My host is a ThinkPad T470 I call `coyote`. It runs EndeavourOS (Arch-based), kernel 6.18 LTS, which I checked Dec 7 2026. I defined a Kali virtual machine named `KALI` under KVM. I booted it that evening, and it was running. My study plan is a plan. I do not have findings, reports, or completed rooms to show.

I only test systems I own or have written permission to test. The full rule is [SCOPE-AND-LEGALITY.md](SCOPE-AND-LEGALITY.md).

## Status

| Piece | Status |
|---|---|
| EndeavourOS (Arch-based), kernel 6.18 LTS | Built. Fresh install Nov 4 2026. Checked Dec 7. |
| Manual Arch-style install on Nov 3 | Wiped. `pacman.log` starts 2026-11-04. |
| sshd, tailscaled, and libvirtd | Built. All active on Dec 7. |
| Kali VM `KALI` under KVM | Running when I checked Dec 7 2026 at 7:01 PM Pacific. libvirt `qemu:///system`: 3 vCPUs, 4 GiB RAM, one virtio NIC on the default NAT network. Autostart is off. |
| libvirt `default` NAT network | Built. Active and set to autostart. Incident 08 is resolved. |
| USB Wi-Fi adapter | Detected on the host Dec 7 2026 at 7:01 PM Pacific as `wlan1` (managed), Linksys WUSB600N v1, Ralink RT2870, USB ID 1737:0071, beside built-in `wlan0`. Not passed through to `KALI` yet. |
| Isolated lab network for targets | Planned |
| Study plan, rooms, and reports | Planned. Nothing is checked off |
| Certifications | None. Security+ SY0-701 is what I am studying toward. No exam date |

## Hardware

ThinkPad T470 (`coyote`):

- Kaby Lake
- Intel HD 620 graphics
- Intel 8265 Wi-Fi and Bluetooth
- 4 CPU threads, 7.5 GiB RAM, 232 GB NVMe root (16% used), as of Dec 7 2026
- Host OS: EndeavourOS (Arch-based), kernel 6.18 LTS
- Hypervisor: KVM, libvirt, virt-manager
- Guest: Kali

A previous owner had set a supervisor password. I documented removing it in the homelab repo: [ThinkPad BIOS unlock](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md).

## Pages

| Page | Status |
|---|---|
| [Scope](SCOPE-AND-LEGALITY.md) | The rule I follow |
| [Host install](host/01-coyote-endeavouros.md) | EndeavourOS (Arch-based) |
| [Remote access](host/02-remote-access.md) | sshd and Tailscale |
| [Kali VM](host/03-kvm-kali-vm.md) | KVM, NAT, USB Wi-Fi |
| [Isolated lab](lab-network/isolated-lab-design.md) | Planned |
| [Targets](lab-network/targets.md) | Planned |
| [Study plan](study-plan/README.md) | Planned |
| [Progress](study-plan/progress.md) | All unchecked |
| [Notes](notes/README.md) | Only lessons I have already hit |
| [Troubleshooting](troubleshooting/) | Install, libvirt, and a Dec 7 tailscaled crash loop |

I keep my home-network context in [mrgravityrune/homelab](https://github.com/mrgravityrune/homelab).

## Security note

I do not publish real addresses, keys, account names, or tailnet names. I do not publish scan output, because I do not have any to publish.
