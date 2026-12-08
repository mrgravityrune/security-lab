# Incident 07: Wi-Fi connected, no DNS

**Status:** Built
**Date:** Nov 3 2026
**Where:** the same manual install as incident 06, on `coyote`.

## Symptom

`ping archlinux.org` failed while my Wi-Fi was associated.

## Diagnosis

I was still typing the commands into the `iwctl` shell, not a normal prompt. After I left that shell, I separated the link from name resolution. Ping by name failed, so the next question was DNS rather than the association.

## Root cause

I had no resolver configured. `/etc/resolv.conf` was in a bad state, and `systemd-resolved` was not providing DNS. My replacement commands also had typos (`sudi`, `resolve.conf`).

## Fix

I enable `systemd-resolved`. I point `/etc/resolv.conf` at the stub resolver (a symlink), or I write a static `nameserver` line. I tell `iwd` to use it. In `/etc/iwd/main.conf`:

```
[Network]
NameResolvingService=systemd-resolved
```

I leave the `iwctl` shell with `exit` before any of that. Those commands belong at the normal prompt. I did not write down the exact symlink command.

## Lesson

"Wi-Fi works but nothing resolves" is a DNS problem, not a link problem. I test by address and by name separately.
