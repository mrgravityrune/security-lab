# Incident 09: Writing the install USB with dd

**Status:** Built
**Date:** Nov 4 2026
**Where:** I was writing an EndeavourOS ISO to a USB stick for `coyote`.

This is a small note. I keep it next to [incident 06](incident-06-install-would-not-boot.md) because both are part of getting an OS onto my laptop.

## Symptom

`dd` failed on me twice:

- `dd: failed to open '~/Downloads/<iso>'`
- `of=dev/sdc` with no leading slash

## Root cause

The fish shell does not expand `~` after `if=`. My output path was missing `/`, so it was not a device node.

## Fix

I check `lsblk` and make sure the target is the USB stick. `dd` overwrites whatever path I give it.

```bash
sudo umount /dev/sdX*
sudo dd if=$HOME/Downloads/<iso> of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

`<iso>` is the EndeavourOS image file. `sdX` is the USB stick from `lsblk`, not a guess.

## Lesson

I check the target device. I use `$HOME` in `dd` arguments when my shell is fish.
