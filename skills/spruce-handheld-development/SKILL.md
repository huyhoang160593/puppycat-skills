---
name: spruce-handheld-development
description: Terminal-only debug workflow for spruceOS handhelds: SSH, framebuffer capture, raw pixel measurement, and PyUI-native game launch.
disable-model-invocation: true
argument-hint: "Which device view needs capturing?"
---

# Spruce handheld terminal debugging

Scope: operations run from a terminal against a handheld with spruceOS/PyUI. Theme geometry and design rules live in the project's `AGENTS.md` pointer and its docs; this skill only gets a view onto the screen and measures it.

## Access

Use the device's documented host and a password supplied at runtime; never store credentials in the skill. The login name is `spruce` — `root` and the caller's local username are rejected. Some devices map `spruce` to uid 0, so `id -un` printing `root` after login is expected. Keep `$DEVICE` as the host alone (for example `brick.local`) and add the user explicitly.

```bash
export SSHPASS='<device password>'
sshpass -e ssh "spruce@$DEVICE" 'id -un; pwd; ps w | grep MainUI | grep -v grep'
```

If `sshpass -e ssh root@"$DEVICE"` returns `Permission denied, please try again.`, that is the wrong user — not necessarily a wrong password.

## Capture a frame

```bash
sshpass -e ssh "spruce@$DEVICE" '/mnt/SDCARD/spruce/bin64/fbgrab /tmp/shot.png >/dev/null 2>&1'
sshpass -e scp "spruce@$DEVICE:/tmp/shot.png" /tmp/device-shot.png
```

`fbgrab` writes a 32-bit ARGB framebuffer whose alpha channel is noise. Convert to raw RGB by discarding alpha; do not composite on white or black, which invents colours absent from the device.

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

The in-game menu reads its config at game launch, so edits need a fresh launch before capture. Before blaming a game for a black frame, launch a known-good ROM through the same launcher to validate the capture path.

Read targeted logs instead of recursive grepping the card:

- `/mnt/SDCARD/Saves/spruce/spruce.log` — core selection, launch command
- `/mnt/SDCARD/Saves/spruce/activity.jsonl` — START/STOP events
- `/mnt/SDCARD/BIOS/freej2me_system/FreeJ2ME.log` — MIDlet loading, Java errors

## Completion

A debug run is done when the intended surface is on screen, the capture is converted to raw RGB, and the measurement is reported. Asset edits, package rebuilds and documentation updates belong to the project workflow, not this skill.
