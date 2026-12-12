# Remote access on `coyote`

**Status:** Built. Checked Dec 7 2026. `sshd` and `tailscaled` are active.

## Verification

- [x] `sshd` and `tailscaled` were active when I checked on Dec 7 2026
- [x] I use Termius on my phone for SSH
- [x] ufw is not enabled. The allow rules are still planned

## What is running

I have SSH and Tailscale running. I use Termius on my phone.

On Dec 7, `tailscaled` was crash-looping until a reboot. After that reboot SSH still did not answer, so I enabled `sshd`. The node also re-registered under a new MagicDNS name and left a stale entry. See [incident 10](../troubleshooting/incident-10-tailscaled-no-backend.md).

If I turn the firewall on, I have to add the ufw rules before `ufw enable`. Otherwise I lock out SSH. **Status of those rules: Planned.** The command block is in the homelab repo: [examples/ufw-notes.md](https://github.com/mrgravityrune/homelab/blob/main/examples/ufw-notes.md).

## Related

- Homelab remote-access page: [docs/03-remote-access-tailscale.md](https://github.com/mrgravityrune/homelab/blob/main/docs/03-remote-access-tailscale.md)
- [Kali VM](03-kvm-kali-vm.md)
