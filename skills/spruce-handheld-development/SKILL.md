---
name: spruce-handheld-development
description: Terminal-only debug workflow for spruceOS handhelds: SSH, framebuffer capture, raw pixel measurement, and PyUI-native game launch.
disable-model-invocation: true
argument-hint: "Which device view needs capturing?"
---

# Spruce handheld terminal debugging

Scope: operations run from a terminal against a handheld with spruceOS/PyUI. Theme geometry and design rules live in the project's `AGENTS.md` pointer and its docs; this skill only gets a view onto the screen and measures it.

## Access

Use the device's documented host and a password supplied at runtime; never store credentials in the skill. The SSH user on spruceOS handhelds is `spruce` — `root` and the caller's local username are rejected. Keep `$DEVICE` as the host alone (for example `brick.local`) and add the user explicitly.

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

One graphics app owns the framebuffer. Never start RetroArch while PyUI is alive. Stage the launch command and let `principal.sh` consume it after PyUI exits, matching `MiyooTrimCommon.run_game()`:

```bash
# Replace <launch-script> and <rom-path> with device paths.
sshpass -e ssh "spruce@$DEVICE" 'printf "%s\n" "chmod a+x <launch-script>; <launch-script> <rom-path>" > /tmp/cmd_to_run.sh
kill "$(pgrep -f mainui.py | head -1)"'
```

`principal.sh` clears the framebuffer, runs the staged script, and restarts PyUI when the game exits. Apps marked `launchInPyUI: true` instead run through `run_app_in_pyui.sh` and keep PyUI up.

The in-game menu reads its config at game launch, so edits need a fresh launch before capture.

## Completion

A debug run is done when the intended surface is on screen, the capture is converted to raw RGB, and the measurement is reported. Asset edits, package rebuilds and documentation updates belong to the project workflow, not this skill.
