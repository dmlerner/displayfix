# displayfix

Recovery tool for the desktop's 48" LG OLED when it drops to **"No Signal"**.

```bash
fix-display              # recover at 3840x2160@60  (bound to $mod+Shift+d)
fix-display 120          # recover at a specific refresh rate
fix-display --status     # report current state, change nothing
```

Lives here; `~/bin/fix-display` is a symlink to it. i3 binds it at
`~/.config/i3/config` (`bindsym $mod+Shift+d`). Logs to `~/.cache/fix-display.log`.

---

## The bug it fixes

The panel goes dark and shows "No Signal", **but X thinks everything is fine** —
`xrandr` still reports:

```
DP-2 connected primary 3840x2160+0+0
```

The DP link was dropped and never renegotiated. Because X believes the mode is
already set, **re-applying that same mode is a no-op** — which is why the obvious
fix does nothing and the problem feels unfixable. The output has to be cycled
`--off` and back on to force a real modeset. That is the entire point of this script.

**Triggers seen:** a KVM switch away and back; DPMS powering the panel off. Both
drop the link. Since 2026-08-08 the box is configured to **never** power the panel
off (see below), which should remove the DPMS trigger entirely.

## Telling the two dark states apart

`xrandr --listmonitors` is **not** enough — it keeps listing DP-2 in both cases.
Look at the connector line in `xrandr --query`:

```bash
xrandr --query | grep '^DP-2 '
```

| What you see | Meaning | Fix |
|---|---|---|
| `DP-2 connected primary 3840x2160+0+0 ... 1016mm x 571mm` | link is up, X has a mode — if the panel is still dark, the link needs renegotiating | **`$mod+Shift+d`** |
| `DP-2 disconnected primary 3840x2160+0+0 ... 0mm x 0mm` | **no link at all** — EDID gone. Note it can still be holding a *stale* mode, which is why listmonitors lies | panel is off / asleep / KVM'd away. Power it on first; the script cannot modeset onto a dead connector |

`fix-display` waits 10s for the connector, then reports the second case explicitly
rather than pretending to fix it.

## Two different blank screens — do not confuse them

| Symptom | Cause | Recovery |
|---|---|---|
| Blank, **returns on keypress/click** | idle screensaver (`monitortimeout/idle_monitor.py`, 1h) | touch input — working as designed |
| **"No Signal"**, input does nothing | DP link dropped, never renegotiated | **`$mod+Shift+d`** |

## Hardware map (the EDID lies)

| xrandr output | Reality |
|---|---|
| `DP-2` | **48" LG OLED** — the only real display |
| `HDMI-1` | **Phantom.** Reports `connected` with nothing attached (AVR/stale EDID) |
| everything else | disconnected |

The NVIDIA driver caches **bogus** EDID strings and physical sizes — it will
happily claim a `DELL S2721QS` at `597x336mm`. **There is no Dell.** Trust only
the output id (`DP-2`), the mode, and which output is actually active.

`fix-display` always forces `HDMI-1 --off`: letting the phantom light a second 4K
head pins the GPU memory clock at max (~75W idle).

## Why `--dpi 96` is in here

The bogus physical size makes X compute a fake `480x270mm` screen → **~203 DPI**.
Pango font sizes are in **points**, so points→pixels goes through DPI and every
font roughly doubles:

| X screen DPI | `pango:monospace 24` | i3 bar height |
|---|---|---|
| 203 (bogus) | 62px | **93px** |
| 96 (correct) | 32px | **44px** |

The panel is 48" 16:9 → ~41.8" wide → `3840 / 41.8 ≈ 92` true DPI, so **96 is the
honest value**, not a fudge. A modeset recomputes the screen size, so `--dpi 96`
must be re-applied after every one — hence it lives both here and in the i3
startup exec.

`Xft.dpi` is deliberately **not** touched: that belongs to `~/bin/display-zoom`,
which manages app scaling (normal 96 / far 132 / very-far 168) independently.

i3 caches font metrics at startup, so an already-running i3 needs `i3-msg restart`
to pick up a DPI change — but read the `exec` warning below first.

## Display power policy: never power off

Set 2026-08-08. The panel is **never** powered down; idle blanking is purely the
black software screensaver from `../monitortimeout/idle_monitor.py` at
`config.json`'s 3600s. A powered panel never drops the DP link, so there is
nothing to renegotiate on wake.

Enforced in `~/.config/i3/config`:
```bash
exec --no-startup-id xset s off dpms 0 0 0 -dpms
```
**Order matters.** `dpms 0 0 0` can itself enable DPMS, so `-dpms` goes last.
Zeroed timeouts mean that even if something re-enables DPMS it can never fire.

Verify with:
```bash
xset -q | grep 'DPMS is'      # want: DPMS is Disabled
```

### `xset dpms force on` is NOT read-only
It silently **enables** DPMS — xset calls `DPMSEnable()` before
`DPMSForceLevel()`. An earlier version of this script used it to wake the panel
and thereby re-armed the blanking it was pressed to fix. It now re-asserts
`-dpms` immediately afterward.

### `exec` vs `i3-msg restart`
`i3-msg restart` **re-runs `exec` lines.** The config used to carry two mutually
exclusive idle policies — `apply_timeout.py` (disables DPMS, blanks at 1h) and
`xset +dpms dpms 60 60 60` (blanks at 60s). Whichever finished last won, so the
effective timeout silently flipped between 1 minute and 1 hour. The 60s line is
gone. **Prefer `i3-msg reload`**, which re-reads config without re-running `exec`.

## Debugging over SSH (no screen)

The session runs under gdm autologin, so you need its DISPLAY + Xauthority.
`fix-display` works this out itself, but by hand:

```bash
I3PID=$(pgrep -x i3 | head -1)
export DISPLAY=$(tr '\0' '\n' < /proc/$I3PID/environ | sed -n 's/^DISPLAY=//p')
export XAUTHORITY=$(tr '\0' '\n' < /proc/$I3PID/environ | sed -n 's/^XAUTHORITY=//p')

xrandr --listmonitors    # what is actually lit
xset -q | grep 'DPMS is'
```

Screenshot the session to check whether it is rendering at all (a live desktop
with a black panel means link drop, not a crashed session):
```bash
import -window root -resize 1280x /tmp/screen.png
```

The relevant Xorg log on this box is **`~/.local/share/xorg/Xorg.0.log`** —
`/var/log/Xorg.0.log` is years stale.

Validate an i3 config edit without disturbing the running session:
```bash
i3 -C -c ~/.config/i3/config
```

## Related

- `../monitortimeout/` — the idle screensaver daemon and its timeout config
- `~/bin/display-zoom` — app scaling via `Xft.dpi` (normal/far/very-far)
- `~/.config/i3/DISPLAY-NOTES.md` — original 2026-06-03 debugging notes

## Self-recovery after a KVM switch (2026-12-16)

`kvm-watch` (user unit `kvm-watch.service`) polls `xrandr --current` every 3 s under i3 (no hardware
probe during idle) and runs `fix-display` when DP-2 is connected with no mode set. It does not catch
the case where X still believes a mode is set (use `$mod+Shift+d`).

On 2026-12-29 it was updated to also run `xrandr --query` (up to twice, 3 s apart) when the KVM USB
peripherals attach (`/dev/input/by-id` appears) and `DP-2` is not lit, so a missed HPD event after a
headless boot or KVM switch gets refreshed and relit automatically (or logged clearly as still
`disconnected` if the DP link itself did not come up).

On a rebuild:
`systemctl --user link ~/gdrive/life/devtools/displayfix/kvm-watch.service && systemctl --user enable --now kvm-watch`

### What the 2026-12-29 failure proved

- If `journalctl --user -u kvm-watch` logs `KVM USB present, but DP-2 still disconnected after probe`
  and `$mod+Shift+d` fails after 10 s with `DP-2 disconnected`, the KVM/DisplayPort video link did
  not come up electrically (USB switched, video did not). Neither `xrandr --query` nor `fix-display`
  can modeset a dead link; unplugging and replugging the KVM/DP connection restored `DFP-5: connected`
  and `kvm-watch` then lit `DP-2` automatically in 2 s.
- Do **not** trust `/sys/class/drm/card0-DP-2/status` or its `edid` file on this NVIDIA proprietary
  driver: it reports `disconnected` (0-byte EDID) even while `DP-2` is lit at `3840x2160@60`. Trust
  `xrandr` and `~/.local/share/xorg/Xorg.0.log`.
