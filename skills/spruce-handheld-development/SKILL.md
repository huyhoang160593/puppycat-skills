---
name: spruce-handheld-development
description: Terminal-only debug workflow for spruceOS handhelds: SSH access, framebuffer capture, PyUI-native game launch, and frozen-game thread diagnosis.
disable-model-invocation: true
argument-hint: "Which device view needs capturing, or which game is frozen?"
---

# Spruce handheld terminal debugging

Scope: operations run from a terminal against a handheld with spruceOS/PyUI. Theme geometry and design rules live in the project's `AGENTS.md` pointer and its docs; this skill gets a view onto the screen and keeps that view honest.

## Access

Brick defaults baked in per owner instruction (stock spruceOS password; override both variables for another device). The login name is `spruce` — `root` and the caller's local username are rejected; `spruce` mapping to uid 0, so `id -un` printing `root` after login is expected. Keep `$DEVICE` as the host alone.

```bash
export DEVICE=brick.local
export SSHPASS='happygaming' # stock spruceOS password
# mDNS not resolving? take the Brick's current address from the router's DHCP list and set DEVICE to it.
sshpass -e ssh "spruce@$DEVICE" 'id -un; pwd; ps w | grep MainUI | grep -v grep'
```

If `sshpass -e ssh root@"$DEVICE"` returns `Permission denied, please try again.`, that is the wrong user — not necessarily a wrong password. Copy files with the same credentials (`sshpass -e scp`): upload to `/tmp`, verify MD5 there, then replace the destination.

## Capture a frame

```bash
sshpass -e ssh "spruce@$DEVICE" '/mnt/SDCARD/spruce/bin64/fbgrab /tmp/shot.png >/dev/null 2>&1'
sshpass -e scp "spruce@$DEVICE:/tmp/shot.png" /tmp/device-shot.png
convert /tmp/device-shot.png -alpha off /tmp/device-shot-rgb.png
```

`fbgrab` writes a 32-bit ARGB framebuffer whose alpha channel is noise. Discard alpha (`-alpha off`); do not composite on white or black, which invents colours absent from the device.

Measure with connected components of the exact accent colour, then record bounding boxes and horizontal-arm rows. Completion: the frame is from the intended surface, and the measured rows/colours are written down before any conclusion.

Transient overlays (keyboard, popup) do not survive a MainUI restart. Reopen them before capture.

## Launch a game for an in-game view

One graphics app owns the framebuffer. Never start RetroArch while PyUI is alive.

Stage the launch command and let `principal.sh` consume it after PyUI exits. `<launch-script>` must be the path PyUI writes, containing `/Emu/<SYSTEM>/` — `standard_launch.sh` derives `EMU_NAME` from `$0` by stripping up to `/Emu/`, so its bare scripts path gives an empty core (`_libretro.so`) and no game. For J2ME that path is `/mnt/SDCARD/Emu/J2ME/../../spruce/scripts/emu/standard_launch.sh`.

```bash
sshpass -e ssh "spruce@$DEVICE" 'printf "%s\n" "chmod a+x <launch-script>; <launch-script> \"<rom-path>\"" > /tmp/cmd_to_run.sh
kill -9 "$(pidof MainUI)"'
```

Kill by `pidof MainUI`. `pgrep -f mainui.py` also matches the SSH shell running the command and can kill the session before `principal.sh` consumes the staged file.

Completion: `/mnt/SDCARD/Saves/spruce/spruce.log` logs `EMU_NAME is J2ME` and a `Running CMD` whose `-L` names `freej2me_plus_libretro.so`, and `ps` shows the RetroArch and Java processes.

`principal.sh` clears the framebuffer, runs the staged script, and restarts PyUI when the game exits. Apps marked `launchInPyUI: true` instead run through `run_app_in_pyui.sh` and keep PyUI up.

The in-game menu reads its config at game launch, so edits need a fresh launch before capture. Before blaming a game for a black frame, launch a known-good ROM through the same launcher to validate the capture path. Core-option edits on the device may not persist (RetroArch rewrites its `.opt` on exit): read the current value at diagnosis time, and put durable defaults in the shipped spruceOS config (`RetroArch/.retroarch/config/FreeJ2ME-Plus/FreeJ2ME-Plus.opt`), not in a hand edit on the card.

Read targeted logs instead of recursive grepping the card:

- `/mnt/SDCARD/Saves/spruce/spruce.log` — core selection, launch command
- `/mnt/SDCARD/Saves/spruce/activity.jsonl` — START/STOP events
- `/mnt/SDCARD/BIOS/freej2me_system/FreeJ2ME.log` — MIDlet loading, Java errors (overwritten at each launch: copy it before launching anything else when it holds the failure)

## Diagnose a frozen game

A frozen frame — music still playing or not — is evidence; capture it before killing anything. Every later launch overwrites `FreeJ2ME.log`.

1. Screenshot the frozen surface and note the exact moment: load, menu, mid-play, death, level transition.
2. Copy `FreeJ2ME.log` and the tail of `spruce.log` to the PC; grep for `ArrayIndexOutOfBounds`, `Exception`, `LOI PAINT`. Silence proves nothing — a deadlocked loop logs nothing.
3. Thread-dump the Java process twice, 2–16 s apart, and diff. Use a JDK 8 aarch64 `jstack` (fetch Temurin if no local copy), extracted on the SD card (busybox `tar`: `cd <dir> && tar xzf …`; exFAT symlink errors are harmless), then `<jdk>/bin/jstack $(pidof java.real)`. Identical stacks = deadlock or park (the deadlock block at the dump's end names the cycle); moving `RUNNABLE` frames = spin loop, and the repeated frames are the loop. Read the game loop thread first: blocked against an audio clip thread while a clip is retriggered is a lock-order inversion — find the pair.
4. Remove the temp JDK, tarball, and dumps from the device. Completion: both dumps on the PC, one sentence naming the blocking pair or loop, device clean — only then kill RetroArch/Java.

A PC emulator pass is a smoke test only: it cannot reproduce device-only lock cycles or translate accumulation. Closing a device freeze needs the trigger moment exercised on the device itself, or an explicit caveat with the playtest left to the owner.

## Completion

A debug run is done when the intended surface is on screen, the capture is converted to raw RGB, and the measurement is reported. Asset edits and package rebuilds belong to the project workflow, not this skill.
