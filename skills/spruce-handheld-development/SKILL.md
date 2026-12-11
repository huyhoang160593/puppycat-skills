---
name: spruce-handheld-development
description: Terminal-only debug workflow for spruceOS handhelds: SSH access, framebuffer capture, PyUI-native game launch, frozen-game thread diagnosis, and J2ME collection/jar patching for the Brick.
disable-model-invocation: true
argument-hint: "Which device view needs capturing, or which game is frozen?"
---

# Spruce handheld terminal debugging

Scope: operations run from a terminal against a handheld with spruceOS/PyUI, plus the J2ME game collection that ships to it. Theme geometry and design rules live in the project's `AGENTS.md` pointer and its docs; this skill gets a view onto the screen, keeps that view honest, and diagnoses a game that stops moving.

## Access

Brick defaults are baked in below per owner instruction (this is the stock spruceOS password, kept in the skill so nobody re-types it every run; override both variables for any other device). The login name is `spruce` — `root` and the caller's local username are rejected. Some devices map `spruce` to uid 0, so `id -un` printing `root` after login is expected. Keep `$DEVICE` as the host alone and add the user explicitly.

```bash
export DEVICE=10.90.113.14
export SSHPASS='happygaming'
sshpass -e ssh "spruce@$DEVICE" 'id -un; pwd; ps w | grep MainUI | grep -v grep'
```

If `sshpass -e ssh root@"$DEVICE"` returns `Permission denied, please try again.`, that is the wrong user — not necessarily a wrong password.

Copy files both ways with the same credentials: `sshpass -e scp local.jar "spruce@$DEVICE:/tmp/x.jar"`. Upload to `/tmp` first, verify MD5 there, then copy over the destination — a half-written ROM on the card is worse than a slow copy.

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

The in-game menu reads its config at game launch, so edits need a fresh launch before capture. Before blaming a game for a black frame, launch a known-good ROM through the same launcher to validate the capture path.

Read targeted logs instead of recursive grepping the card:

- `/mnt/SDCARD/Saves/spruce/spruce.log` — core selection, launch command
- `/mnt/SDCARD/Saves/spruce/activity.jsonl` — START/STOP events
- `/mnt/SDCARD/BIOS/freej2me_system/FreeJ2ME.log` — MIDlet loading, Java errors (overwritten at each launch: copy it before launching anything else if it holds the failure you need)

Core-option edits on the device do not persist: RetroArch rewrites its `.opt` on exit, so a hand-set value can be back to the shipped default next launch (the origin-on-translate flag was observed both ways). Check the current value in `/mnt/SDCARD/RetroArch/.retroarch/config/FreeJ2ME-Plus/FreeJ2ME-Plus.opt` at diagnosis time instead of trusting an earlier reading, and put durable defaults in the shipped file in the spruceOS repo (`RetroArch/.retroarch/config/FreeJ2ME-Plus/FreeJ2ME-Plus.opt`).

## Diagnose a frozen game (device still showing the freeze)

A frozen frame with music still playing is information, not just a symptom — capture it before killing anything. Kill first and the evidence is gone; every launch also overwrites `FreeJ2ME.log`.

1. Screenshot the frozen surface (`fbgrab` above) and note the exact moment: load, menu, mid-play, death, level transition.
2. Copy `FreeJ2ME.log` and the tail of `spruce.log` to the PC. Grep for `ArrayIndexOutOfBounds`, `Exception`, `LOI PAINT`. No exception in the log does not clear the game — a deadlocked loop logs nothing.
3. Thread-dump the Java process twice, 2–16 s apart, and diff:
   - JDK 8 aarch64 tarball is cached on the PC at `/tmp/opencode/caulac/jdk8a.tar.gz` (98 MB; re-fetch Temurin JDK 8 aarch64 if the cache is gone). Copy to the device, extract onto the SD card (busybox `tar` has no `--strip-components`; `cd <dir> && tar xzf …`; exFAT symlink errors are harmless), then `<jdk>/bin/jstack $(pidof java.real)`.
   - Identical stacks in both dumps = deadlock or park; the `Found one Java-level deadlock` block at the end names the cycle. Moving RUNNABLE frames = spin loop, and the repeated frames are the loop.
   - Read the game loop thread first (`f.run` in J2ME games). `BLOCKED` between the loop and a `Direct Clip` thread is the Java Sound lock-order deadlock: the game retriggered a WAV effect with start-then-seek while the clip thread was writing. MIDI music threads are separate, which is why music survives a frozen frame.
4. Remove the temp JDK, tarball, and dumps from the device. Completion: two dumps pulled to the PC, diff explained in one sentence naming the thread pair or loop, device temp files gone — only then kill RetroArch/Java.

Do not let a PC result close a Brick case. The PC emulator (different Java Sound backend, origin captured at 0,0) cannot reproduce device-only lock cycles or translate accumulation, so "no crash on PC" is never evidence about the Brick. The verification ladder for a device freeze fix is: PC load/play → Brick launch screenshot → the trigger moment exercised on the Brick itself (the explosion, death, or transition that froze). If the trigger cannot be driven remotely, say so in the report and leave the playtest to the owner with the game still on screen.

## J2ME collection and jar patching

Single source of truth: `~/Documents/J2ME/*.jar` (151 jars). Patched SMS-free Ola variants overwrite their same-name files in that folder — there is no separate NoSMS folder anymore (merged 2026-12-12; keeping two trees is exactly how a stale copy reaches the device). Copy to `/mnt/SDCARD/Roms/J2ME/` and verify the whole set by MD5 manifest on both sides (device: `find . -maxdepth 1 -name '*.jar' -exec md5sum {} +`); done means 151 = 151 with zero diffs, not "the copy command exited 0".

PC test rig (ephemeral, rebuild if missing): FreeJ2ME-Plus in `/tmp/opencode/caulac/fj153/` with the `RobotShot` key helper beside it, Xvnc on `:99` started with `nohup` (it dies between shell calls otherwise), fresh-game RMS by moving `fj153/rms/<MIDlet-Name>` aside, full-window screenshot before cropping (window position varies). Treat `/tmp` tooling and backups as scratch that a wipe can take at any time — durable patchers and manifests belong in a repo or Documents, with MD5s written down.

Jar patch rules, each bought with a past failure:

- Prefer same-length bytecode edits. Any length change before a `tableswitch`/`lookupswitch` in the same method must keep `(new-old) % 4 == 0`, or the class adapter misreads switch padding.
- Replace **all** duplicate constant-pool Utf8 entries for a string, never just the first (one game carries the same exit text four times).
- Game text tokens are literal: `\n` means backslash+`n` (the wrapper splits on that two-character token, and `\p` for paragraph). A real newline byte, or `\ n` with a space, renders as garbage. Assert both counts in the patcher (Cau Lac).
- Placeholders are `%U` (one argument) and `%0U`/`%1U`/`%2U` (several), substituted literally. Compare against an untouched reference language in the same jar, not against memory: the classic translator damage is `U%`, `0U%`, `% U` — the stray `0` users see in unlock dialogs.
- Rewriting a length-prefixed resource (`writeUTF` strings)? Rebuild its offset table to the new positions, round-trip parse the result, `testzip`, and assert every non-target entry is byte-identical to before.
- Retriggering a WAV effect with `start()` then `setMediaTime(0)` deadlocks JDK DirectClip on Brick (see frozen-game section). `WAVPlayer.start()` already rewinds a finished clip, so drop the post-start seek (Zombie Football `ai.a`).
- Translate-driven drawing loops: check every branch's index guard, including the odd second branch that draws the spill row (Zombie Football `i.a` accessed row 10 unguarded when shake pushed the translate by −1; an extra all-zero row is the same-length fix).

## Completion

A debug run is done when the intended surface is on screen, the capture is converted to raw RGB, and the measurement is reported — for a freeze, when the two thread dumps name the blocking pair and the device is cleaned. Asset edits and package rebuilds belong to the project workflow, not this skill.
