# Notes

These are only lessons I have already worked through. I have no study notes for phases I have not done. My empty log form is [scan-log-template.md](scan-log-template.md). It has no entries.

## The switch's factory address

I guessed a web address for a used HP 1810-24G and got a different device. HP's manual says the factory address is `192.168.2.10`. That is a vendor default, not my home LAN. Write-up: [homelab incident 05](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-05-hp1810-unreachable.md).

## Docker and ufw

I learned that Docker publishes ports with its own rules, and those rules bypass ufw. I bind published ports to the LAN address, or to localhost, and I check with `ss -tlnp`. Write-up: [homelab hardening](https://github.com/mrgravityrune/homelab/blob/main/docs/08-security-hardening.md).

## Subnet routes

I learned that a subnet route is for a device that is away from the LAN. When I accepted one on a machine that was already on the LAN, local traffic went the long way around. Write-up: [homelab incident 02](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-02-tailscale-routes.md).

## Boot Guard

My first BIOS patch on the T470 did not boot. The machine enforces a firmware signature check backed by Intel Boot Guard. When I patched the current firmware, that broke the signature. What worked was an older archived image, then restoring my own original dump. Eight fast beeps and a black screen meant the signature failed. One beep was a healthy POST. Full write-up: [thinkpad-bios-unlock](https://github.com/mrgravityrune/homelab/blob/main/thinkpad-bios-unlock/README.md).

## Wi-Fi does not bridge

I am not bridging the Kali VM to my laptop's Wi-Fi. I found that an access point drops frames whose MAC did not associate. My VM uses NAT instead, and NAT is not an isolated lab. Write-up: [Kali VM](../host/03-kvm-kali-vm.md).
