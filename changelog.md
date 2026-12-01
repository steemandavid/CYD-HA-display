# 2026-06-12: CYD HA Control Display — First Flash & Display Fix

## Summary

Set up a Cheap Yellow Display (ESP32-2432S028) as an ESPHome-based Home Assistant
control panel. First flash over USB, then iterative OTA debugging to fix the display
driver (10+ compile/flash cycles). Display now works correctly. Button HA actions
and speaker/beep are still unresolved.

## System Info

| | Details |
|---|---------|
| **CYD Board** | ESP32-2432S028, ILI9341 display, XPT2046 touch |
| **CYD IP** | <CYD_IP> (Wi-Fi, OTA) |
| **Serial Port** | /dev/ttyUSB0 |
| **HA Instance** | Proxmox VM at <HA_IP> |
| **ESPHome** | 2026.5.3, venv at ~/esphome-cyd-venv |
| **Project dir** | ~/claudecode/projects/CYD-HA-display |

## 1. Environment Setup

- Created Python venv at `~/esphome-cyd-venv`, installed ESPHome 2026.5.3
- User `john` already in `dialout` group for serial access
- Created `secrets.yaml` with Wi-Fi creds and API key matched to HA's
  `/config/esphome/secrets.yaml` (fetched via SSH to HA VM)

## 2. First Flash (USB)

- Compiled and flashed `cyd-ha-control.yaml` over USB serial at `/dev/ttyUSB0`
- Device booted, joined Wi-Fi `<your-wifi-ssid>`, got IP <CYD_IP>
- Display showed "Verbruik --W" and three button labels — correct layout

## 3. YAML Fixes Applied (chronological)

| # | Issue | Fix |
|---|-------|-----|
| 1 | `rtttl` can't use `esp32_dac` output | Changed GPIO26 output from `esp32_dac` to `ledc` |
| 2 | LVGL blocks `rotation` in display config | Moved `rotation: 90` from ili9xxx to `lvgl:` block |
| 3 | Touch not responding | Restored `transform: swap_xy: true, mirror_y: true` on XPT2046 (hardware PCB wiring fix) |
| 4 | API key mismatch with HA | Replaced generated key with HA's existing key from `/config/esphome/secrets.yaml` |
| 5 | Power sensor reports in kW, not W | Added `* 1000.0f` in display label, threshold comparison, and color lambda |
| 6 | Display dimension mismatch (1/5th noise) | Tried `mipi_spi` with ESP32-2432S028 board preset → garbled |
| 7 | `mipi_spi` garbled output | Tried `mipi_spi` with ILI9341 chip model + transform → garbled |
| 8 | `mipi_spi` garbled (all variants) | Reverted to `ili9xxx` with `transform: swap_xy/mirror_x/mirror_y` → garbled |
| 9 | **Final fix** | Changed to `model: ILI9342` (landscape variant of ILI9341, 320×240 default) with no rotation or transform → **correct** |

### Key Discovery: ILI9342 Model

The `ILI9342` model in the `ili9xxx` driver uses the **same init sequence** as `ILI9341`
but defaults to 320×240 dimensions. Combined with the init sequence's MADCTL=0x48
(MX+BGR), this gives correct landscape output with no additional rotation needed.
The `mipi_spi` driver produces garbled output on this board regardless of configuration
— likely due to SPI protocol differences in its init sequence.

## 4. Current State of cyd-ha-control.yaml

```yaml
display:
  - platform: ili9xxx
    model: ILI9342              # key fix — landscape variant
    spi_id: spi_display
    cs_pin: GPIO15
    dc_pin: GPIO2
    invert_colors: false
    auto_clear_enabled: false
    update_interval: never

lvgl:
  rotation: 0                   # no LVGL rotation needed
  buffer_size: 25%              # no PSRAM
```

## 5. Unresolved Issues

### Buttons — HA actions not firing
- `on_click` trigger produces visual feedback (button grays out)
- But `homeassistant.action` calls produce **zero log output** (even at VERBOSE level)
- `homeassistant.action` IS the correct syntax for ESPHome 2026.x (confirmed in source)
- `on_click` IS a valid LVGL trigger (`CLICK` → `on_click` in `LV_EVENT_MAP`)
- **Next step**: Add `logger.log` to confirm automation fires; try `on_short_click` or
  `on_press`+`on_release` as alternatives; check if button widget needs `clickable: true`

### Speaker/beep — not tested
- GPIO26 LEDC output + rtttl configured but never triggered

### Touch calibration — not verified
- Using default XPT2046 calibration values from spec

## 6. Files Created/Modified

| File | Status |
|------|--------|
| `cyd-ha-control.yaml` | Modified (multiple fixes) |
| `secrets.yaml` | Created |
| `CLAUDE.md` | Created (project context) |
| Memory files in `.claude/projects/` | Created (display findings, project context) |

---

# 2026-06-12 (session 2): Buttons, Speaker & Toggle Fix

## Summary

Resolved the three remaining open items from session 1. Confirmed **buttons fire HA
actions** (the earlier "not working" was a false alarm + a missing HA-side permission),
confirmed the **speaker works**, verified **touch calibration is healthy**, and finally
changed the buttons from a momentary pulse to **`switch.toggle`** to match the existing HA
dashboard behavior. All work done over OTA at <CYD_IP>. Firmware is now feature-complete.

## 1. Buttons — root cause & fix

The session-1 symptom was "`on_click` grays the button but `homeassistant.action` produces no
log output." Diagnosis approach: instrumented button 1 (Garage OPENEN) with `logger.log` on
**all four** interaction triggers in a single flash, then tapped while capturing logs.

- First capture was empty — a **timing mismatch** (device still rebooting after OTA), not a fault.
- Second capture (firm taps) showed the **full chain firing**:
  `on_press → on_release → on_short_click → on_click → "action sent"`.
- So `on_click` *does* fire and `homeassistant.action` *does* run to completion.

Two real causes behind the original symptom:
1. The logger-instrumented build had **never actually been flashed + tapped** before — the
   session-1 conclusion was premature.
2. HA's per-device **"Allow the device to perform Home Assistant actions"** toggle was OFF,
   which silently drops action calls. User enabled it (HA → Settings → Devices → ESPHome →
   CYD) → buttons then triggered HA end-to-end.

Standardized all three buttons on **`on_short_click`** (fires on a deliberate tap, ignores
long-press) with a concise `logger.log` line each.

> **Gotcha:** ESPHome *sending* `homeassistant.action` ≠ HA *executing* it. The device's
> "Allow … to perform Home Assistant actions" integration toggle must be ON.

> **Note:** The xpt2046 `Touchscreen Update [x, y]` debug values are **raw ADC** (≈280–3860
> range), not screen pixels. They landed in-range and LVGL routed taps correctly →
> calibration is healthy.

## 2. Speaker — verified working

Power reads negative, so the `beep_loop` alarm (>1000 W for 5 s) never fires on its own to
test. Added a **temporary boot chime** to confirm the hardware:

```yaml
esphome:
  on_boot:
    priority: -100
    then:
      - delay: 3s
      - rtttl.play: "test:d=4,o=5,b=120:8c,8e,8g,8c6,8g,8c6"
```

Result: **audible chime heard**; logs confirmed GPIO26 LEDC channel 1 ramping to 1047 Hz,
rtttl gain 0.6. The over-threshold alarm uses the same `rtttl.play` path, so the mechanism is
proven. Removed the boot chime and reflashed clean.

## 3. Buttons changed momentary → toggle

User reported the actions behaved wrong vs. their HA dashboard, which uses **toggle**. The
buttons were doing a momentary pulse (`turn_on` → `delay 500ms` → `turn_off`). Changed all
three to a single `switch.toggle` call; removed the now-unused `pulse_ms` substitution and
updated the "momentary buttons" header comment. User confirmed: **fixed.**

```yaml
on_short_click:
  - logger.log: "Button: Garage OPENEN -> toggle switch.your_garage_open"
  - homeassistant.action:
      action: switch.toggle
      data:
        entity_id: switch.your_garage_open
```

Entities toggled: `switch.your_garage_open`, `switch.your_garage_close`,
`switch.your_door_lock`.

## 4. Final status

| Feature | Status |
|---------|--------|
| Display, power readout, Wi-Fi/API, OTA | ✅ (from session 1) |
| Buttons → HA actions (toggle) | ✅ confirmed end-to-end |
| Touch calibration | ✅ healthy |
| Speaker / beep | ✅ audible |
| Over-threshold alarm (>1000 W, 5 s) | ⚠️ mechanism proven, not field-triggered (power reads negative) |

## 5. Files Modified (session 2)

| File | Status |
|------|--------|
| `cyd-ha-control.yaml` | Buttons → `on_short_click` + `switch.toggle`; removed `pulse_ms`; temp boot-chime added then removed |
| `CLAUDE.md` | Status section updated (buttons/speaker/touch resolved, toggle note, HA-toggle caveat) |
| Memory `cyd-ha-project-context.md` | Updated to reflect resolved items + HA-action-permission gotcha |

---

# 2026-06-12 (session 3): Thresholds, Button Layout & Touch Mirror Fix

## Summary

UI/UX refinements. Split the single power threshold into separate label-color and buzzer
thresholds, redesigned the buttons from stacked full-width bars into a side-by-side row, and
fixed a left/right touch-axis mirror that the new layout exposed. All over OTA.

## 1. Power label color + buzzer thresholds (now independent)

Split the old single `power_threshold` substitution into two:

| Substitution | Value | Effect |
|--------------|-------|--------|
| `color_threshold` | `200` (W) | Label **green** below 200 W, **red** at/above |
| `buzzer_threshold` | `4000` (W) | Alarm beeps only above 4000 W (still 5 s debounce) |

Color lambda now `(x*1000 < color_threshold) ? green(0x34C759) : red(0xFF3B30)`; the
`power_high` binary_sensor compares against `buzzer_threshold`.

## 2. Buttons: stacked bars → side-by-side row

Old layout was three full-width (300×38) bars stacked vertically — wide, slim, hard to hit.
Replaced with three tall rectangles in a row across the lower screen:

- Each `100 × 116`, `align: TOP_LEFT`, at `x: 6 / 110 / 214`, `y: 110` (6px margins, 4px gaps)
- Labels given `width: 90` + `text_align: CENTER` so long Dutch text wraps cleanly

## 3. Touch left/right mirror fix

After the side-by-side change, the **outer two buttons triggered each other's actions**
(Garage OPENEN ↔ Deurslot WACHTKAMER); the middle one was fine. Root cause: the touch X axis
was mirrored, but that was **invisible in the old vertical layout** because only the Y
coordinate selected a full-width button. Fix: `mirror_x: false → true` in the xpt2046
`transform` (now `swap_xy: true, mirror_x: true, mirror_y: true`). Confirmed correct.

> **Lesson:** Validate touch X *and* Y mapping with widgets that actually span both axes — a
> wrong horizontal mirror hides completely behind a full-width vertical layout.

## 4. Files Modified (session 3)

| File | Status |
|------|--------|
| `cyd-ha-control.yaml` | Split thresholds (`color_threshold` 200 / `buzzer_threshold` 4000); green/red label lambda; buttons → side-by-side tall layout; `mirror_x: true` |
| `CLAUDE.md` | (carried) status reflects working state |
| Memory `cyd-display-driver-findings.md` | Added correct XPT2046 transform + the layout-hides-mirror lesson |

---

# 2026-06-12 (session 4): README, Secrets Centralization & Public GitHub Repo

## Summary

Packaged the project for a **public** GitHub repo. Wrote a full `README.md`, centralized
**all** site-specific values into git-ignored `secrets.yaml` (referenced from the firmware via
ESPHome `!secret`), sanitized every committed doc, scrubbed git history to a single clean
commit, and published publicly.

Repo: **https://github.com/steemandavid/CYD-HA-display** (public)

## 1. README + initial repo

Wrote `README.md` (features, hardware/pinout, getting-started, config, gotchas). Initialized
git, set identity `David Steeman <david@steeman.be>`, created a **private** repo and pushed.
`.gitignore` already excluded `secrets.yaml` + `.esphome/`.

## 2. Secrets centralization (user's idea)

Goal: keep sensitive data in one place. Realized via ESPHome `!secret`:

- Moved HA entity IDs + IPs into `secrets.yaml` (now the single source of truth: Wi-Fi, API
  key, `power_entity`, `garage_open_switch`, `garage_close_switch`, `doorlock_switch`,
  `ha_ip`, `cyd_ip`).
- Firmware references them with `!secret` (e.g. `entity_id: !secret garage_open_switch`);
  removed the `power_entity` substitution; genericized log strings + header comment.
- `secrets.yaml.example` mirrors it with placeholders.
- Committed `cyd-ha-control.yaml` now contains **zero** site-specific data. Config still
  validates.

> **Caveat (explained to user):** Markdown can't reference a config file (GitHub renders it
> static), so docs can't pull from `secrets.yaml` — they were sanitized in place instead.
> Nothing lost: real values live in local `secrets.yaml`.

## 3. Doc sanitization

`sed` over `README.md`, `CLAUDE.md`, `changelog.md`, `CYD-HA-Control-SPEC.md`, replacing only
real values (not generic HA services like `switch.toggle`):

| Category | Placeholder |
|----------|-------------|
| CYD / HA LAN IPs | `<CYD_IP>` / `<HA_IP>` |
| Wi-Fi SSID | `<your-wifi-ssid>` |
| Garage open/close switch entities | `switch.your_garage_open` / `..._close` |
| Door-lock switch entity | `switch.your_door_lock` |
| Power sensor entity | `sensor.your_power` |

Verified with `git grep` over the committed tree: no real IPs, SSID, entity names, Wi-Fi
password, or API key remain.

## 4. History scrub + go public

The first commit contained unsanitized values. Squashed to a single clean root commit
(`git commit --amend`) and `git push --force`. Token lacked `delete_repo` scope, so could not
delete+recreate; flipped visibility to public via `gh api -X PATCH … -F private=false`.

> **Residual caveat (user accepted):** the old commit (`6557236`) survives as a *dangling*
> object on GitHub until GC — unreachable via any ref, but fetchable by exact SHA until then.
> For a guaranteed clean slate: `gh auth refresh -s delete_repo` then delete + recreate.

## 5. Files Modified (session 4)

| File | Status |
|------|--------|
| `README.md` | Created, then revised for the secrets-centric approach |
| `secrets.yaml` | Extended to hold entity IDs + IPs (git-ignored) |
| `secrets.yaml.example` | Created/extended sanitized template |
| `cyd-ha-control.yaml` | Entities via `!secret`; generic log strings; removed `power_entity` sub |
| `CLAUDE.md` / `changelog.md` / `CYD-HA-Control-SPEC.md` | Sanitized in place; CLAUDE.md gained a public-repo/secrets convention section |
| `.gitignore` | (unchanged — already excluded `secrets.yaml`) |

---

# 2026-06-12 (session 5): Blog Post & Website Deployment

## Summary

Wrote and published a blog post about the CYD HA Control Display project on
[steeman.be](https://www.steeman.be/). Deployed to production via FTP.

## 1. Blog post

Created `/home/john/claudecode/projects/website-steeman.be/content/posts/turning-a-cheap-yellow-display-into-a-home-assistant-wall-panel.md`:

- **Title:** "Turning a Cheap Yellow Display into a Home Assistant Control Panel"
- **Categories:** Electronics, DIY, ESP32, Home Assistant
- **Image directory created:** `static/images/CYD-HA-Display/` (no photos yet — TODO placeholders in post)

### Sections written

1. **Opening** — the real motivation: kids at the front door, wanting a desk panel for power consumption and door/garage control
2. **What is a CYD?** — board overview for readers unfamiliar with it
3. **What I wanted it to do** — three requirements (power display, buttons, alarm)
4. **Why ESPHome?** — framework rationale
5. **The build** — four gotchas (ILI9342 display model, touch mirror_x, ledc vs esp32_dac for speaker, kW vs W units)
6. **The firmware** — YAML architecture with beep alarm code snippet
7. **Building this with Claude Code** — the entire firmware was AI-generated, no hand-written code; iterative debugging workflow
8. **What you need to build one** — bill of materials table (~€8 CYD, USB cable, optional 3D printer), software requirements, link to GitHub repo
9. **Mounting it on the wall (or desk)** — [MakerWorld wall mount](https://makerworld.com/en/models/2655345-wall-mount-for-cyd-cheap-yellow-display-xtouch) by kenzoteke
10. **HA permissions** — the hidden "Allow device to perform actions" toggle
11. **First flash and OTA** — USB then wireless
12. **Lessons learned**
13. **Resources** — links to GitHub repo, ESPHome docs, LVGL, HA, CYD pinout, MakerWorld case, TiltBox post

### Edits after initial draft

- Added wall mount section (MakerWorld model by kenzoteke)
- Rewrote opening to tell the real story (kids at front door, desk control panel)
- Changed "waiting room lock" → "front door lock" throughout
- Added Claude Code section — no hand-written code
- Added "What you need to build one" section with BOM table
- Added GitHub repo links throughout

## 2. Deployment

Built Hugo site (`hugo --gc --minify`, 142 pages) and uploaded 30 files to `ftp.steeman.be` via curl:

- New post page, main index, RSS/sitemap, posts index, 4 category page sets (Electronics, DIY, ESP32, Home Assistant), all pagination pages

**Live at:** https://www.steeman.be/posts/turning-a-cheap-yellow-display-into-a-home-assistant-wall-panel/

## 3. Files Modified

| File | Status |
|------|--------|
| `website-steeman.be/content/posts/turning-a-cheap-yellow-display-into-a-home-assistant-wall-panel.md` | Created (blog post) |
| `website-steeman.be/static/images/CYD-HA-Display/` | Created (empty — photos TODO) |

---

# 2026-06-13 (session 6): Dark Theme, 3-Tier Power Colours & the ILI9342 Red/Blue Swap

## Summary

UI overhaul of the CYD panel: retuned the alarm/gain, redesigned the power readout into a
dark **Home Assistant-style** card with a **3-tier green/blue/red** value, recoloured the
buttons to HA blue, and chased down a stubborn **red/blue colour-channel swap** that turned
out to be unrecoverable from config (the real fix is BGR-encoded colour constants). Also a
full documentation review/sync. All work over OTA at <CYD_IP>.

## 1. Tuning

| Setting | Before | After |
|---------|--------|-------|
| `buzzer_threshold` (over-power alarm) | 4000 W | **3000 W** |
| rtttl `gain` (speaker volume) | 60% | **10%** |

## 2. Power value — vibrant colours → 3-tier

Original label colours were "very bland". Moved to a 3-tier scheme driven by two
substitutions — red intentionally tracks `buzzer_threshold`, so the number turns red exactly
when the alarm is about to arm:

| Power | Colour | Hex (true RGB) |
|-------|--------|----------------|
| < 200 W (`color_threshold`) | vibrant green | `0x39FF14` |
| 200–3000 W | HA blue | `0x03A9F4` |
| ≥ 3000 W (`buzzer_threshold`) | vibrant red | `0xFF1744` |

Implemented as an `if / else if / else` lambda (was a 2-way ternary).

## 3. Buttons — Home Assistant blue + label fix

- Button theme recoloured to HA blue: `bg_color 0x03A9F4` → grad `0x0288D1`, white text.
- Door-lock label `"Deurslot WACHTKAMER"` → `"Deurslot WACHT KAMER"` (added space so the long
  Dutch text wraps cleanly in the 90 px-wide label). Updated the matching `logger.log` string
  and the README button table.

## 4. Dark theme

White (LVGL default) screen background replaced with a dark HA-style surface:

- Screen background: `0x101418` (deep blue-black) — set on `main_page`
- Card panel behind the power readout: `0x1A2028`, `bg_opa: COVER`, `radius: 8`
- "Verbruik" subheader text: grey `0xAAAAAA` → soft blue-grey `0xB0BEC5`

## 5. The red/blue colour-swap saga (key gotcha)

After the dark-theme flash, colours were wrong: **blue rendered orange, red rendered blue,
green looked fine.** Diagnosis:

- It's a **clean R/B byte-swap**: `0x03A9F4` (blue) → `0xF4A903` (orange); `0xFF1744` (red) →
  `0x4417FF` (blue). Green is nearly swap-symmetric, which is why nobody noticed earlier
  (low power is always green).
- Root cause: the `ili9xxx` `model: ILI9342` preset sets **`MADCTL=0x48` with the BGR bit**,
  so the panel swaps red/blue of every pixel it receives.

**First fix attempt — `color_order: BGR` on the display — FAILED.** It left the output
identical. Proven by elimination: for `color_order` to be effective, *some* assumption about
the default would have to make "default" and "BGR" differ — but both produced the same
swapped output. So `color_order:` is a **no-op on the LVGL direct-buffer path** (LVGL owns
the screen via `update_interval: never`, bypassing the ili9xxx colour-order handling).

**Real fix — write all colours BGR (R/B byte-swapped).** An R/B swap is its own inverse, so
pre-swapping each constant makes the panel's swap cancel out. Centralised as `col_*`
substitutions with the true colour commented, so they stay maintainable:

```yaml
col_bg: "0x181410"        # -> true 0x101418  dark screen
col_card: "0x28201A"      # -> true 0x1A2028  power card panel
col_label: "0xC5BEB0"     # -> true 0xB0BEC5  "Verbruik" subheader
col_low: "0x14FF39"       # -> true 0x39FF14  green  (power < 200 W)
col_mid: "0xF4A903"       # -> true 0x03A9F4  HA blue (200-3000 W, buttons)
col_high: "0x4417FF"      # -> true 0xFF1744  red    (power >= 3000 W)
col_btn_bot: "0xD18802"   # -> true 0x0288D1  button gradient bottom
```

Confirmed visually: 171 W / −30 W green, 2314 W blue, 3774 W red, buttons HA blue.

## 6. OTA workflow — clearing stuck processes

The first OTA attempt hung. Cause: **three `esphome run` processes left over from Jun 12**
were still alive and holding the ESPHome build lock — the new compile was blocked (2 s CPU,
not compiling), not slow. Device itself was fine (ping 0% loss, OTA port 3232 open).

- `pkill -f "bin/esphome run"` to clear them; confirmed no stale build mutex (the only
  `.lock` is `dependencies.lock`, a manifest, not a process lock).
- Switched from `esphome run` (which waits on an interactive "show logs?" prompt — the likely
  reason the Jun 12 processes hung) to **`esphome compile` then `esphome upload --device`**,
  output redirected to a live log file (`< /dev/null` to satisfy any prompt). Reliable.

## 7. Documentation review

Full review of `CLAUDE.md`, `README.md`, `CYD-HA-Control-SPEC.md`, `changelog.md`:

- Fixed stale values from this session (4000→3000 W, 60%→10% gain) across CLAUDE.md/README.
- Added a "Historical note" banner to the SPEC pointing to CLAUDE.md/changelog as the source
  of truth (the SPEC is the original, pre-build spec and intentionally diverges).
- Recorded the BGR red/blue-swap gotcha in CLAUDE.md (Display Driver) and README (gotchas) —
  corrected twice, since the first version wrongly claimed `color_order: BGR` was the fix.
- Verified the public-repo secret convention: `git grep` over tracked files shows no real
  IPs/SSIDs/entities leaked.

## 8. Files Modified

| File | Status |
|------|--------|
| `cyd-ha-control.yaml` | Threshold 3000 W; gain 10%; dark theme (screen + card); 3-tier colour lambda; HA-blue buttons; `Deurslot WACHT KAMER`; **`col_*` BGR colour substitutions** (the R/B-swap fix) |
| `CLAUDE.md` | Status → 2026-06-13; gain 10%; BGR red/blue-swap gotcha; 3-tier thresholds; fixed `your_garage_open/close` typo |
| `README.md` | Alarm 3000 W; 3-tier colour + dark card features; BGR gotcha; `Deurslot WACHT KAMER` |
| `CYD-HA-Control-SPEC.md` | Added "Historical note" divergence banner |
| `changelog.md` | This session-6 entry |

---

## 9. Blog post update & deploy (steeman.be)

Updated the existing steeman.be post (created in session 5) to reflect this session's
changes, then rebuilt and deployed.

Post edits (`website-steeman.be/content/posts/turning-a-cheap-yellow-display-into-a-home-assistant-wall-panel.md`):

- Alarm threshold 4000→3000 W; speaker gain 60%→10%.
- Added a **"Colours — the fourth gotcha (and the sneakiest)"** section telling the ILI9342
  red/blue-swap story for a general reader (blue→orange, red→blue, green fine; `color_order`
  a no-op; the BGR fix).
- UI description rewritten: dark theme + 3-tier green/blue/red value + HA-blue buttons.
- Line count "260" → "270-odd".

Deploy: `hugo --gc --minify` (142 pages), then curl FTP upload of **22 changed files** to
ftp.steeman.be — the post page plus homepage, RSS, sitemap, posts index, and the 4 category
pages (diy/electronics/esp32/home-assistant) with their pagination. 0 failures. Verified live:
HTTP 200, "3000 W" present, "fourth gotcha" present, "4000 W" gone. (Confirmed the post
appears only on the homepage, so no `page/2+` upload was needed.)

Git: the post was **untracked** in the website repo (session 5 deployed it but never committed
it). Committed just that one file — explicit `git add` of the single `.md`, never `git add .`,
because the website repo has 1101 modified files (the `old-site/` binary churn) — and pushed
(`5e2fbb6` → `website-steeman.be` main).

---

# 2026-06-19 (session 7): AI Usage Row (cc + z.ai quota cells)

## Summary

Added a 4-cell AI-usage row between the power card and the buttons, mirroring the new HA "AI
usage" dashboard: each provider (Claude, z.ai) gets a 5h-% cell and a reset-countdown cell,
colour-coded with the real brand colours. To make room the power card dropped its "Verbruik"
label and shrank; the buttons shifted down. The two reset cells read HA **template sensors**
because ESPHome can't import timestamp entities as numbers. All work over OTA at <CYD_IP>.

## 1. Layout rework (320×240)

Removed the "Verbruik" subheader to free a row, then redistributed vertically:

| Region | Before | After |
|---|---|---|
| Power card | y6 h96 (label + value) | y4 h64 (value only) |
| AI row | — | y70 h58 (NEW) |
| Buttons | y110 h116 | y130 h106 |

AI row = 4 display-only `obj` cells, 74×58, at x 6/84/162/240 (6px side margins, 4px gaps).

## 2. The four cells

| Cell | Colour | Source |
|---|---|---|
| cc 5h      | Claude clay #D97757 | `sensor.your_claude_5h_usage` (%) |
| cc reset   | Claude clay #D97757 | NEW HA template: minutes to session reset |
| z.ai 5h    | z.ai blue #1F63EC   | `sensor.your_zai_5h_quota` (%) |
| z.ai reset | z.ai blue #1F63EC   | NEW HA template: minutes to 5h reset |

Provider name is in the caption (`cc` / `z.ai`) as well as the colour.

## 3. Brand colours (sourced from real assets)

- Claude **#D97757** — confirmed from Anthropic's official Claude Code skills repo.
- z.ai **#1F63EC** — the dominant blue in the official `logo.svg`
  (`https://z-cdn.chatglm.cn/z-ai/static/logo.svg`); the logo has no purple despite the
  "blue-purple gradient" reputation, which comes from marketing UI.
- Both written BGR per the existing convention: `col_claude` 0x5777D9, `col_zai` 0xEC631F.

## 4. Reset countdowns — HA template sensors (the timestamp gotcha)

ESPHome's `homeassistant` sensor imports a timestamp entity as an **ISO string** (verified — not
a usable epoch), so the reset cells can't compute "time until reset" on-device from the raw
reset-time entities. Chosen approach: HA template sensors that output minutes-to-reset, which
ESPHome reads as a plain number and formats as `HuMM` (e.g. `1u23`).

- `sensor.your_claude_reset_minutes` ← the Claude session-reset-time entity
- `sensor.your_zai_reset_minutes` ← the z.ai 5h-reset-time entity
- Jinja: `{% set r = states('<src>')|as_datetime %}{% if r %}{{ ((r-now()).total_seconds()/60)|round(0)|int }}{% else %}unknown{% endif %}`

Defined in a YAML package (`packages/ai_usage_countdowns.yaml`), written to the HA config SMB
mount + mirrored in the `hass-ai-usage-monitoring` project. Packages load only at startup, so this
needs an HA restart (disarm the alarm first — alarm + Telegram + Frigate live on this box, per the
AI-usage-monitoring caveat). That restart conveniently also drops the CYD's API connection so
ESPHome re-subscribes and the reset cells populate immediately (no separate device reboot).
Verified post-restart: the Claude reset sensor read 14 min, the z.ai reset sensor 94 min.
(The `ha_mcp_tools` services exist over MCP but their returns didn't serialize through the
wrapper; writing the package file over the SMB mount was the clean path. UI Helpers would also
have worked without a restart, but the YAML package is reproducible + version-mirrored.)

## 5. Firmware (cyd-ha-control.yaml)

- `col_claude`/`col_zai` BGR substitutions.
- 4 homeassistant sensors (`claude_5h`, `claude_reset`, `zai_5h`, `zai_reset`), each `on_value`
  → `lvgl.label.update`; `%` cells `%.0f%%`, reset cells `HuMM`, `isnan(x)`→`--`, negatives clamped to 0.
- Power card: label removed, h 64, value `CENTER` (**gotcha:** `CENTER_MID` is not a valid LVGL
  align token — caught at compile; the token is just `CENTER`).
- AI cells: value `montserrat_24` at `TOP_MID y:0`, caption `montserrat_14` at `BOTTOM_MID y:0`,
  `pad_all: 0` (see §8). Buttons shifted to y 130 / h 106.

## 6. Secrets

4 new `!secret` entity keys (`claude_5h_entity`, `claude_reset_entity`, `zai_5h_entity`,
`zai_reset_entity`) in `secrets.yaml` + sanitized `secrets.yaml.example`. Site-specific entity
IDs (incl. the Claude `david_pro` one) live only in the git-ignored `secrets.yaml`.

## 7. Files Modified

| File | Status |
|---|---|
| `cyd-ha-control.yaml` | `col_claude`/`col_zai`; 4 sensors + AI row; power card 64/no-label; buttons shifted |
| `secrets.yaml` / `secrets.yaml.example` | +4 AI entity keys |
| `CLAUDE.md` | AI usage row subsection; `col_claude`/`col_zai`; status 2026-06-19; secrets list |
| `README.md` | Features (AI row); secrets block; gotcha (template/timestamp) |
| `changelog.md` | This session-7 entry |
| HA `packages/ai_usage_countdowns.yaml` (+ `hass-ai-usage-monitoring` mirror) | 2 template sensors: minutes-to-reset for Claude + z.ai (loads at HA restart) |

## 8. Layout tuning after first flash (two iterations)

The first flash (cells 74×50, value `montserrat_28`) showed the value and caption **overlapping**
on every card, plus a faint **grey horizontal strip** along the bottom of each card. Two rounds:

1. Grew cells 50→58 px (taking 8 px from the buttons: 114→106), reduced the value font 28→24
   (~10% as requested), pinned the number to the cell top. Still overlapped.
2. Root cause: **LVGL `obj` default padding** — it both shrinks the area children align into (so
   `TOP_MID`/`BOTTOM_MID` collided) and draws an auto-scrollbar band (the "grey strip") when content
   nears the padded inset. **Fix: `pad_all: 0`** on each card — documented to remove the `obj`
   scrollbar band. With padding gone the value anchors to the true top and the caption to the true
   bottom with a clear gap. (ESPHome LVGL widgets docs; HA community: "Setting `pad_all: 0` removes
   the scrollbar.")

Final cell layout: `74×58, pad_all: 0`, value `montserrat_24` `TOP_MID y:6`, caption
`montserrat_14` `BOTTOM_MID y:-6` — a 3rd tuning round nudged both 6 px toward center
(value ↓6, caption ↑6) to kill the edge-hugging + excess gap left by `pad_all: 0`;
~6 px top/bottom margins, ~8 px gap between value and caption. Confirmed good by user.

## 9. Status
- ✅ Firmware compiled + OTA-flashed (final layout with `pad_all: 0` addressing the reported overlap + scrollbar band).
- ✅ HA template sensors live (Claude 14 / z.ai 94 min verified post-restart); CYD re-subscribed on the restart, all 4 cells populated.
- ✅ Claude values cross-checked against claude.ai → Settings → Usage (agree). z.ai has no public usage dashboard to cross-check; values come from the z.ai API package (`packages/zai_usage.yaml`).
- ✅ Layout confirmed good by user after 3 tuning rounds (overlap → scrollbar band → edge-hugging/excess gap). Final: value `TOP_MID y:6`, caption `BOTTOM_MID y:-6`. Committed as a follow-up after the initial `/finished`.

---

# 2026-06-19 (session 8): Blog post — AI usage row + photos

## Summary
Updated the steeman.be CYD blog post to document session 7's AI-usage row, added photos, and
deployed. **No firmware changes** — `cyd-ha-control.yaml` untouched.

## 1. Post content (website-steeman.be)
- New **"An AI usage row"** section: the cc/z.ai 5h-% + reset-countdown cells, brand colours
  (Claude clay `#D97757`, z.ai blue `#1F63EC`), with two new gotchas continuing the post's
  through-line — **"Timestamps — the fifth gotcha"** (ESPHome imports HA timestamp entities as
  ISO strings → countdowns computed by HA template sensors) and **"LVGL object padding"**
  (`pad_all: 0` kills the value/caption collision + the grey scrollbar band). Cross-link to the
  AI-usage-monitoring post.
- Wove the AI row into the "The firmware" UI description; bumped post date 2026-06-12 →
  2026-06-19; "270-odd" → "450-odd" lines; added a lessons bullet (watch how ESPHome imports an
  entity's type) and a Resources cross-link.

## 2. Photos (`static/images/CYD-HA-Display/`)
| File | Placement |
|---|---|
| `cyd-ai-usage-row.jpg` (today — shows the 4 cells) | AI section + hero `image:` |
| `cyd-power-and-buttons.jpg` | "The firmware" UI shot |
| `cyd-in-case.jpg` | "Mounting" / 3D-printed case |
| `cyd-board.png` (bare ESP32-2432S028 render) | "What is a CYD?" intro |
- Each full + 600 px `thumb`; board thumb saved as **JPEG (39 KB)** — the PNG thumb was 298 KB
  (RGBA flattened on white, visually identical).
- Held back `IMG_20260613_191109` (softest, near-duplicate of the other June-13 shots).

## 3. Deploy (steeman.be)
- `hugo --gc --minify` (143 pages) + `scripts/deploy.sh --no-build` (lftp mirror via `~/.netrc`).
- Two deploy rounds (second added the board render). Verified live: post + all images HTTP 200.
- **Gotcha:** steeman.be is CDN-cached (Anubis; `x-cache-status: HIT`). Right after a deploy the
  bare URL serves the *previous* version for minutes — verify with a `?v=` cache-bust or
  `Cache-Control: no-cache` header (→ `MISS`, true `last-modified`). Saved to memory
  `steeman-be-deploy-cache-verification`. Also: Hugo does not clean `public/`, so a renamed
  thumbnail left an orphan `cyd-board thumb.png` that `lftp -n` re-uploaded; removed it locally +
  via FTP `DELE` (now 404).

## 4. Files
| File | Status |
|---|---|
| `website-steeman.be/content/posts/turning-…wall-panel.md` | Updated — committed `3c02bb3` → website repo `main` |
| `website-steeman.be/static/images/CYD-HA-Display/*` | 8 image files added — committed `3c02bb3` |
| CYD `changelog.md` | This session-8 entry |

---

# 2026-06-23 (session 9): Doorbell Chime — CYD Plays on Doorbell Press

## Summary

The CYD's speaker now chimes when any of the 4 front-door doorbell buttons
(`binary_sensor.your_doorbell_1..4` on ESP-209) is pressed. The CYD amp is
RTTTL-only (no MP3), so it answers with a generated ~3 s **3× ding-dong** rather
than the doorbell MP3 that ESP-221 plays. The chime is driven from the existing
HA doorbell automation and is **purely additive** — ESP-221 MP3, Telegram ping,
and Dutch TTS all stay as-is.

## 1. Design decision (user-chosen)

Two options were offered; user picked **HA-automation-driven + additive**:
- **HA automation drives the CYD** (not CYD self-subscribing): the CYD exposes a
  "Doorbell Chime" button; HA presses it.
- **Keep the ESP-221 chime** (not replace): CYD is an additional chime.

## 2. Firmware (cyd-ha-control.yaml)

Added a template `button` that plays the tune on press:

```yaml
button:
  - platform: template
    name: "Doorbell Chime"
    icon: "mdi:bell-ring"
    on_press:
      - logger.log: "Doorbell chime (from HA)"
      - rtttl.play: "Doorbell:d=4,o=5,b=120: c6,g5,16p,c6,g5,16p,c6,g5"
```

Tune: 3× ding-dong — C6 (1047 Hz) "ding" → G5 (784 Hz) "dong" (perfect fourth),
repeated three times over **~3.25 s** (@120 BPM: 2×(0.5+0.5+0.125) + (0.5+0.5)).
Three repeats so it's insistent enough to notice, vs. a single easy-to-miss chime.
No new secrets — the CYD doesn't subscribe to anything; HA tells it when.

Compiled + OTA-flashed with ESPHome 2026.5.3 (`~/esphome-cyd-venv`): 65 s compile,
8 s OTA to `<CYD_IP>`. Flash 67.8 %. `esphome compile` then `upload --device`
(not `run` — hangs on the logs prompt).

## 3. HA automation (id `1686663509022` 'TTS: deurbel ingedrukt')

Added `button.press` as the **first action** so the chime fires immediately on
press (before the ESP-221 play_media sequence + delays):

```yaml
actions:
  - target:
      entity_id: button.your_cyd_doorbell_chime
    data: {}
    action: button.press
  - data: ...            # telegram, esp_221 play_media x4, TTS — unchanged
```

> **Entity-id gotcha:** the CYD device is registered in HA as
> `<room>_cyd_control_display` (HA registers it with a location/room prefix), so the
> button entity is `button.your_cyd_doorbell_chime` — **not**
> the `button.cyd_control_...` the firmware name alone would suggest. Confirmed
> by `list_entities`, not assumed.

Backed up `automations.yaml` (`.bak-…-cyd-chime`) before editing; `automation.reload`
after.

## 4. Verification

- `button.press` on the chime entity returns ok; **user heard the ding-dong** —
  HA → CYD → rtttl path confirmed end-to-end.
- `automation.your_doorbell_announcement` reloaded, state `on`.

## 5. Caveat — ESP-209 (doorbell source) offline

`device_tracker.your_doorbell_node` = `unavailable` since 2026-06-22, so the 4 doorbell
entities are not currently in HA's state machine. The automation (and therefore
the chime) will fire on a real press the moment ESP-209 is back online. The
button-press test above proves the CYD half independently.

## 6. Files Modified

| File | Status |
|---|---|
| `cyd-ha-control.yaml` | + template `button` "Doorbell Chime" → rtttl 3× ding-dong |
| HA `automations.yaml` | + `button.press` first action in 'TTS: deurbel ingedrukt' (id 1686663509022); backed up + reloaded |
| `secrets.yaml` | (unchanged — no new secrets) |
| `CLAUDE.md` | + Doorbell-chime section + status |
| `changelog.md` | This session-9 entry |

---

# 2026-06-29 (session 10): Multi-page UI + Temperature Page

## Summary

Restructured the display into **pages**: `main_page` keeps today's content (power + AI row +
gate buttons), and a new **`temp_page`** shows the two temperatures side by side. A
**"Pagina" button on the `top_layer`** (always-on-top) is visible on every page; tapping it
runs `lvgl.page.next` to cycle pages. This makes adding a future 3rd page a one-line append to
`lvgl: pages:`. The earlier idea (a small temp panel beside the power card) was superseded by
this page-based approach at the user's request.

Temperatures: outside = `sensor.your_outside_temperature` (Esp-216 "Temperatuur buiten"),
inside = `sensor.your_inside_temperature` (Esp-213 "binnen"), both °C (~22.8 / 26.6 °C at build time).
Real entity IDs live only in git-ignored `secrets.yaml`.

## 1. Why pages instead of a side panel
The user proposed using the new top-right panel as a **page-flip button** rather than a temp
readout: page 1 = current content, page 2 = temperatures, easily extensible. Cleaner than
cramming two temps into a 74×64 strip, and it leaves room for more pages later.

## 2. LVGL page navigation (API verified against the ESPHome LVGL cookbook)
- **`top_layer:`** — a transparent "always-on-top" page; widgets here render on *every* page.
  The cookbook recommends it specifically to avoid repeating a nav widget on each page. The
  "Pagina" button lives here → one button, visible/tappable on all pages.
- **Page actions:** `lvgl.page.next:` / `lvgl.page.previous:` / `lvgl.page.show: <id>`. The
  button uses `on_short_click` → `lvgl.page.next` (matches the gate buttons' trigger style).
- **`lvgl: pages:`** is now a list of two (`main_page`, `temp_page`); the first is the boot
  page. Adding a page = append an entry; the top-layer button keeps cycling.

## 3. Page 1 (`main_page`) — power card shrunk
Power card `obj` went `TOP_MID w300` → `TOP_LEFT x:6 w230` (x6→236) so the top-right 74×64 is
clear for the Page button. `power_label` (`montserrat_48`, `CENTER`) re-centres inside 230;
"12345 W" (~200 px) still fits. AI row (y70) and the three buttons (y130) are unchanged.

## 4. Page 2 (`temp_page`) — two side-by-side cards
User-approved layout: two `col_card` panels side by side, 152×232 each (6-px margins, 4-px gap
→ 6+152+4+152+6 = 320).
- **Buiten** (left, outside): label `montserrat_14` `col_label` at `TOP_LEFT`, value
  `id=temp_outside_label` `montserrat_40` white `CENTER`.
- **Binnen** (right, inside): same; label pinned `TOP_LEFT` to clear the floating Page button,
  value `CENTER` (sits mid-card, *below* the button's y4–68 → no overlap even though both occupy
  the right card).
- Value font `montserrat_40` (not 48): 48 was too wide for `-5.0°` in a 152-px card. `montserrat_40`
  is a real built-in size; ESPHome compiles a built-in font on reference. Fallback if a compile
  ever rejects it: `montserrat_30` (used in the cookbook). Caught pre-flash, so no OTA wasted.

## 5. ° symbol
Renders fine — LVGL's built-in Montserrat fonts include 0xB0 (the cookbook thermometer example
uses `"%.1f°C"` with `montserrat_48`). Only a *custom* ESPHome `text_font` would drop it; none
here. Format `%.1f°`; `isnan(x)` guard → `--°`.

## 6. Sensors + secrets
Two `homeassistant` sensors (`temp_outside`, `temp_inside`) mirror the existing AI-cell pattern
(`on_value` → `lvgl.label.update`, `isnan` guard). They update their `temp_page` labels
regardless of the active page, so values are current when you flip to page 2. Two new
`!secret` keys (`temp_outside_entity`, `temp_inside_entity`) in `secrets.yaml` (real
entity IDs) + sanitized placeholders in `secrets.yaml.example`.

## 7. Files Modified

| File | Status |
|---|---|
| `cyd-ha-control.yaml` | + `top_layer` Pagina button (`lvgl.page.next`); `pages:` → `main_page` + `temp_page`; power card 300→230; + 2 temp sensors |
| `secrets.yaml` | + `temp_outside_entity`, `temp_inside_entity` (real entity IDs) |
| `secrets.yaml.example` | + the same two keys (placeholders) |
| `CLAUDE.md` | + "Multi-page UI + Temperature page" section; temp entities in secrets list; status → 2026-06-29 |
| `README.md` | intro + Features (temp page); secrets example; gotcha (top_layer/`lvgl.page.next`, ° in built-in font) |
| `changelog.md` | This session-10 entry |

## 8. Toolchain repair — PlatformIO `esptool` (the build detour)
The first `esphome compile` failed at the final image step with
`ModuleNotFoundError: No module named 'esptool'` (`*** [.pioenvs/cyd-control/bootloader.bin]
Error 1`). Root cause: PlatformIO's penv had a **dangling editable install** of `esptool 5.2.0`
whose target dir `~/.platformio/packages/tool-esptoolpy` no longer existed, so `import esptool`
resolved to nothing. (Pre-existing breakage — the last flash, 2026-06-23, worked; the package dir
was deleted sometime after.) **Not** caused by the YAML changes — ESPHome validated the config and
generated C++ fine; only the `esptool` image-conversion step broke.

Fix:
```bash
~/.platformio/penv/bin/python -m pip uninstall -y esptool   # drop the dangling editable record
~/.platformio/penv/bin/python -m pip install esptool        # real install → esptool 5.3.1
```
Verified: `import esptool` → 5.3.1; the build's `esptool.py` wrapper runs (harmless `.py`
deprecation warning). The recompile then **succeeded** in 30 s. If this recurs, repeat the two
pip commands.

## 9. Status
- ✅ **Compiled** (Flash **71.8 %**, up from 67.8 % — `montserrat_40` + page 2 added ~50 KB; RAM
  15.4 %). Confirms `montserrat_40`, `lvgl.page.next`, `top_layer`, `temp_page`, and the `°`
  symbol all compiled.
- ✅ **OTA-flashed** to `<CYD_IP>` (8.7 s); device rebooted and reconnected to HA (its entities —
  `binary_sensor.…_power_above_threshold`, `light.…_backlight`, `button.werkkamer_…_doorbell_chime`
  — are back). No regression.
- ✅ **Temps cross-checked** in HA: outside (Esp-216) **25.6 °C**, inside (Esp-213) **27.2 °C** →
  page 2 should read `25.6°` / `27.2°`.
- ✅ **User-confirmed perfect** on the screen: page 1 (power card narrowed, "Pagina" button
  top-right), tap → page 2 with the two temp cards, `°` renders, tap again → back to page 1
  (`lvgl.page.next` wraps as expected).

# 2026-06-29 (session 11): Energy & Devices pages — full house energy monitor

## Summary
Added two more pages so the CYD can **monitor the house's energy usage**. The Pagina button now
cycles **4** pages: main → temp → **Energie** (page 3) → **Apparaten** (page 4) → main. Page 3
shows grid net power (+ average), solar (live + today), home-battery charge/discharge, and two
**EV stop-buttons** (tap = stop charging + beep). Page 4 shows washer/dryer power + 3 airco
modes. User chose **two sub-pages** (one readable 320×240 screen can't hold 13 readouts + 2
buttons + 3 chips) and **direct stop + beep** for the EV buttons (no confirm).

## 1. Entities & units — confirmed live via HA before formatting
Every entity's `unit_of_measurement` was read from HA (don't assume kW/W):

| Readout | Secret key (see `secrets.yaml.example`) | Unit |
|---|---|---|
| NET | `power_entity` (reused) | kW |
| NET gem. | `power_avg_entity` | kW |
| SolarLog | `solar_power_entity` | W |
| Solarman | `solar_solarman_entity` | kW |
| Batt laadt | `marstek_charge_entity` | W |
| Batt levert | `marstek_discharge_entity` | W |
| Enyaq | `enyaq_power_entity` | kW |
| ID.4 | `vin_power_entity` | kW (**unavailable**) |
| Wasmachine | `shelly0_power_entity` | W |
| Droogkast | `shelly1_power_entity` | W |
| Airco ×3 | `climate_woonkamer/overloop/slaapkamer_entity` | mode str |

**All power figures shown in W** — NET, the average, and the Solarman solar reading are
kW-native × 1000 → W (matching the main power card); SolarLog + battery + Shelly are already W.
The `ZON` card now shows **two live solar readings** (SolarLog + Solarman) instead of live +
today. `isnan(x)` → `--`, which covers the unavailable ID.4 EV (`vin_*` entities).

## 2. Reuse — NET is the existing power sensor
The entity behind `!secret power_entity` is already the main-page power sensor (ESPHome
`id: power_combined`). Rather than duplicate it, a 2nd `lvgl.label.update: id: energy_net_label`
was added to its `on_value` — one sensor feeds both the main-page W card and the Energie kW
readout. No new secret key for it.

## 3. Climates via `text_sensor` (firmware's first)
A climate entity's state is a mode *string* (`cool`/`off`/…), which the numeric `homeassistant`
`sensor` can't hold (→ `NaN`). Added a new top-level `text_sensor:` block with 3
`platform: homeassistant` entries; `on_value` (`x` is `std::string`) maps mode → Dutch code
(`KOEL`/`WARM`/`AUTO`/`VENT`/`DROOG`/`UIT`) + colour (cool=`col_mid`, heat=`col_high`,
else=`col_label`). This is the string-state analogue of the AI-row timestamp gotcha — verified
the platform compiles and all 3 subscribe at boot (it does).

## 4. EV stop-buttons (page 3)
Two red (`col_high`) buttons, each showing the charger's live kW + a `STOP` label.
`on_short_click`: `logger.log` + `homeassistant.action: action: switch.turn_off` (NOT `toggle`)
+ `rtttl.play "beep:d=4,o=5,b=100:16e6"` (same beep note as `beep_loop`). Direct stop, no
confirm (user-chosen). Same action path as the gate buttons; the per-device "Allow the device to
perform Home Assistant actions" toggle is already ON.

## 5. Layout
- **Page 3 `energy_page`:** NET card (w230, clears top-right Pagina) + ZON card + BATT card +
  2 EV buttons (152×78, y158).
- **Page 4 `devices_page`:** Wasmachine/Droogkast cards (152×66) + full-width AIRCO card
  (308×160, 3 mode rows).
- Right-side cards pin caption+value `TOP_LEFT` to clear the Pagina button (a centred value in a
  short card sits under the button) — same trick as `temp_page`'s Binnen card.
- One new BGR colour `col_solar` (`0x00B5F5` → true `0xF5B800` amber). Battery charge=`col_low`
  green, discharge=`col_mid` blue. **No new fonts** (reuses `montserrat_14`/`_24`).

## 6. Secrets
15 new keys in `secrets.yaml` (real) + `secrets.yaml.example` (placeholders): 9 sensors, 2 EV
switches, 3 climates. `power_combined` reuses `power_entity`.

## 7. Files modified
| File | Change |
|---|---|
| `cyd-ha-control.yaml` | `col_solar` sub; reuse `power_combined` + 9 new sensors; `text_sensor`×3; `energy_page` + `devices_page` |
| `secrets.yaml` / `secrets.yaml.example` | +15 keys |
| `CLAUDE.md`, `README.md` | new pages, features, secrets, gotchas |
| `changelog.md` | this session 11 |

## 8. Status
- ✅ **Compiled** (Flash **72.4 %**, +0.6 from 71.8; RAM 15.9 %). No new fonts. The `text_sensor`
  platform compiled clean.
- ✅ **OTA-flashed** to `<CYD_IP>` (8.8 s); clean boot ("Boot seems successful; resetting boot
  loop counter"), no errors.
- ✅ **Boot log confirms wiring:** all 9 new sensors (`power_avg`, `solar_power`, `solar_solarman`,
  `marstek_charge/discharge`, `enyaq_power`, `vin_power`, `shelly0/1_power`) + the reused
  `power_combined` AND all 3 `homeassistant.text_sensor`s (`climate_woonkamer/overloop/slaapkamer`)
  subscribed and receiving states (e.g. `power_combined: -2.29` kW, exporting on a sunny day).
- ⏳ **Visual/tap verification pending user:** 4-page cycle wrap; AC chips render `KOEL` (all 3
  currently `cool`); EV stop-tap — **test the ID.4 (`vin_*`) button first** (its switch is
  `unavailable`, so `switch.turn_off` is a HA no-op → safe to confirm the log + beep fire);
  leave the Enyaq (charging at 5.5 kW) for a deliberate stop. That stop-button is labelled
  **`ID.4`** (a VW ID.4).

# 2026-06-29 (session 12): Move temperature page to last in the cycle

## Summary
User asked to make the temperature page the **last** page. The Pagina button cycles pages in
`lvgl: pages:` list order, so this was a reorder of that list — no nav logic change. Cycle is now
**main → Energie → Apparaten → temp → main** (was main → temp → Energie → Apparaten → main).

## Change
`cyd-ha-control.yaml` `pages:` block: moved the `temp_page` definition from position 2 (just after
`main_page`) to the end (after `devices_page`). Renumbered the in-file `PAGE N` comment headers to
match the new order (Energie=2, Apparaten=3, Temperatures=4). Pure move — no widget/sensor changes,
so flash stayed 72.4 %.

## Doc cleanup
Dropped hard-coded page numbers from the secrets section comments (both `secrets.yaml` and
`.example`) and README — they now say `(energy_page)` / `(devices_page)` / `(temp_page)` instead of
`(page N)`, so they won't go stale on future reorders. Updated CLAUDE.md + README cycle-order /
page-number references to the new order. (Sessions 10–11 changelog entries left as-is — they're an
accurate historical record of the order at those sessions.)

## Status
- ✅ Compiled (Flash 72.4 %) + OTA-flashed to `<CYD_IP>`; clean boot, no errors.
- ⏳ **User to confirm** the Pagina button now lands on Energie (not temperatures) after the main
  page, and reaches temperatures last.

---

# 2026-07-01 (session 13): Energy page — light-toggle button (VS4-V1)

## Summary

Added a **light-toggle button** to the Energie page (`energy_page`), filling the small square
gap directly under the always-on-top **Pagina** button and to the right of the ZON / BATT cards.
A tap toggles `switch.verlichting_vs4_v1` (blind toggle, same path as the garage/door-lock
buttons). User confirmed it works, then asked to shorten the on-screen label
"Verlichting VS4" → **"VS4-V1"**. All work over OTA at `<CYD_IP>`.

## System Info
- **CYD device (OTA target):** `192.168.1.74`
- **HA instance:** `steemanha.duckdns.org` (Proxmox VM at `192.168.1.199`)
- **ESPHome:** 2026.5.3, venv at `~/esphome-cyd-venv`

## 1. The gap (placement analysis)
On `energy_page` the layout is all left-stacked cards (x 6–236): NET (y4 h54), ZON (y62 h48),
BATT (y114 h40), then two EV stop-buttons (y158 h78). The Pagina button (on `top_layer`) sits
top-right at `x:240, y:4, w:74, h:64` (y 4→68). So below it (y > 68) the right strip
x:240–314 is empty down to the EV buttons (y 158) — a ~74 × 90 free zone. A **74 × 74 square**
at `x:240, y:70` fills it cleanly: matches the Pagina button's width and 6-px right margin,
sits beside both the ZON and BATT cards, leaves a 14-px gap above the EV buttons.

## 2. The button (firmware)
A plain `- button:` (inherits the global HA-blue button theme, like the gate buttons — no
colour override). Label `montserrat_14`, `width: 64`, `text_align: CENTER` so it wraps. Action
is the proven gate-button chain: `on_short_click` → `logger.log` + `homeassistant.action:
switch.toggle` on `!secret verlichting_vs4_switch`.

```yaml
- button:
    align: TOP_LEFT
    x: 240
    y: 70
    width: 74
    height: 74
    widgets:
      - label:
          text: "VS4-V1"
          align: CENTER
          width: 64
          text_align: CENTER
    on_short_click:
      - logger.log: "Button: VS4-V1 -> toggle verlichting_vs4_switch"
      - homeassistant.action:
          action: switch.toggle
          data:
            entity_id: !secret verlichting_vs4_switch
```

Design choices (deliberate, matching existing conventions):
- **Blind toggle, no state feedback** — the garage/door-lock buttons don't reflect on/off
  either; a light could, but that's a separate feature (state would need a `binary_sensor`
  subscription + colour update). Kept consistent + simple.
- **No beep** — beeps are reserved for the destructive EV *stop* actions; a benign light
  toggle is silent, like the gate buttons.
- **Action-only** → no `homeassistant` sensor to subscribe, so (like the gate buttons) it
  produces no boot-log line.

## 3. Label iteration
First flash labelled the button **"Verlichting VS4"** (wraps to 2 lines in the 64-px label).
User confirmed the toggle works, then asked to shorten it to **"VS4-V1"** (fits one line).
Both the label `text:` and the matching `logger.log` string were changed together (the gate
buttons keep label and log in sync; did the same here).

## 4. Secrets (public-repo convention)
`switch.verlichting_vs4_v1` is a real entity → must be a `!secret`, never inline in the
committed firmware. New key in both the real (git-ignored) and sanitized files:
- `secrets.yaml`: `verlichting_vs4_switch: switch.verlichting_vs4_v1`
- `secrets.yaml.example`: `verlichting_vs4_switch: switch.your_lighting_vs4`

## 5. Verification
- ✅ **Compiled** (Flash **72.4 %**, unchanged — no new fonts/sensors; the button reuses the
  existing theme). RAM 15.9 %.
- ✅ **OTA-flashed** twice (initial + label change), 8.6 s each, `OTA successful`.
- ✅ **Clean boot** (log captured via `esphome logs`): API connected in 0.080 s, Wi-Fi
  `Connected: YES`, Noise encryption on, all sensors streaming live state
  (`power_combined -0.27`, `solarman 1.86`, `outside_temperature 25.38`, …), **no errors /
  no boot loop**.
- ✅ **User-confirmed working** — button renders top-right on page 2 and toggles the light.

> **HA-MCP caveat:** `get_state` / `list_entities` on `switch.verlichting_vs4_v1` returned only
> `1` — the known HA-MCP return-serialization issue (see session 7's AI-countdowns work). So the
> target entity's existence couldn't be confirmed programmatically; the user's tap test doubled
> as that confirmation.

## 6. Files modified
| File | Change |
|---|---|
| `cyd-ha-control.yaml` | + light-toggle `button` on `energy_page` (`x:240 y:70 74×74`, `switch.toggle`); label `VS4-V1` |
| `secrets.yaml` | + `verlichting_vs4_switch: switch.verlichting_vs4_v1` (real) |
| `secrets.yaml.example` | + `verlichting_vs4_switch: switch.your_lighting_vs4` (placeholder) |
| `CLAUDE.md` | + light-toggle bullet (energy page), layout note, secrets count, status line (2026-07-01) |
| `README.md` | Features bullet (light toggle on energy page) + secrets example key |
| `changelog.md` | This session-13 entry |

---

# 2026-07-02 (session 14): Devices page — tappable AC mode toggle (cool/heat/off)

## Summary
Made each of the 3 AC status readouts on `devices_page` (Apparaten) **tappable**. A tap
**cycles cool → heat → off → cool** and calls HA `climate.set_hvac_mode`. The status text
itself is visually unchanged — the tap is captured by transparent overlay `button`s sitting
over the existing labels. No new secrets, no new fonts. All work over OTA at `192.168.1.74`.

## System Info
- **CYD device (OTA target):** `192.168.1.74`
- **HA instance:** Proxmox VM at `192.168.1.199`
- **ESPHome:** 2026.5.3, venv at `~/esphome-cyd-venv`
- **ACs:** Midea units — `climate.midea_ac_*` (woonkamer/overloop/slaapkamer)

## 1. Approach — overlay button, not label conversion
The status readouts are plain `label:` widgets whose `id`s (`ac_woonkamer_label` etc.) the
`text_sensor` `on_value` updates (text + colour). Rather than convert a label to a clickable
widget (and lose the clean `lvgl.label.update` path), a **transparent `- button:`** is laid
*over* each label:

```yaml
- button:
    align: TOP_LEFT
    x: 200          # card-relative; covers the status text at x:230
    y: 32           # 32 / 70 / 108 for the 3 rows
    width: 108
    height: 36
    bg_opa: TRANSP  # invisible — the label shows through
    border_width: 0
    on_short_click: [ ... cycle cool/heat/off ... ]
```

- `bg_opa: TRANSP` + `border_width: 0` → visually identical to before; only the hit area +
  LVGL press-feedback are added. The label keeps its `id`, so the `text_sensor` update is
  **untouched**.
- Buttons are declared *after* the labels in the AIRCO card's `widgets:` list → render on top
  → capture taps. (LVGL also skips non-clickable labels during hit-testing, so order is
  belt-and-braces.)
- Placement clears the top-right **Pagina** button: Pagina covers abs y:4–68; the AC rows sit
  at abs y≈108+ (card at y:76 + row offsets), so no tap-theft.

## 2. The cycle — secret-safe branching
`on_short_click` cycles cool → heat → off → cool via `climate.set_hvac_mode`. The wrinkle:
**`entity_id` must stay a static `!secret`.** ESPHome `!secret`s resolve at YAML-load time;
they are *not* available inside a `!lambda` (the lambda body is verbatim C++). And
`homeassistant.action`'s `data:` can't mix a static `entity_id` with one templated `hvac_mode`.
So the next mode is selected by an `if` / `else if` / `else` chain on the text_sensor's
current state, each branch carrying a fully static `data:` block:

```yaml
- if:
    condition:
      lambda: return id(climate_woonkamer).state == "cool";
    then:
      - homeassistant.action:
          action: climate.set_hvac_mode
          data: { entity_id: !secret climate_woonkamer_entity, hvac_mode: "heat" }
  else:
    - if:
        condition: { lambda: return id(climate_woonkamer).state == "heat"; }
        then:
          - homeassistant.action: { action: climate.set_hvac_mode,
              data: { entity_id: !secret climate_woonkamer_entity, hvac_mode: "off" } }
        else:
          - homeassistant.action: { action: climate.set_hvac_mode,
              data: { entity_id: !secret climate_woonkamer_entity, hvac_mode: "cool" } }
```

(In the firmware itself the `data:` blocks are written block-style, not flow-style — flow +
`!secret` is parser-finicky; block form is safe. Shown flow-style here for brevity.)

- Cycle: **cool → heat → off → cool**. Any non-cool/non-heat state (auto/vent/dry/off/`--`) →
  cool.
- **No optimistic flip** — the label updates from the climate's confirmed state (HA pushes the
  new mode back through the `text_sensor`), so the readout never shows a mode the AC rejected.
  The button press animation gives immediate feedback in the meantime.
- 3 ACs (woonkamer/overloop/slaapkamer) → 3 identical button blocks, differing only in id /
  secret / y.

## 3. Files modified
| File | Change |
|---|---|
| `cyd-ha-control.yaml` | + 3 transparent overlay `button`s on `devices_page` AIRCO card; each `on_short_click` cycles cool/heat/off via `climate.set_hvac_mode` (secret-safe `if`-branching) |
| `CLAUDE.md` | + "AC mode toggle" bullet (devices page) + status line (2026-07-02) |
| `README.md` | Devices-page feature bullet now notes the AC readouts are tappable |
| `changelog.md` | This session-14 entry |

No `secrets.yaml` / `secrets.yaml.example` change — the climate entity keys already exist.

## 4. Status
- ✅ **Compiled** (Flash **72.6 %**, +0.2 from 72.4; RAM 16.3 %). No new fonts. The `if`-branch
  + lambda-condition + `!secret`-in-`data` structure all validated. `esptool 5.3.1` held up
  (no PlatformIO breakage this time).
- ✅ **OTA-flashed** to `192.168.1.74` (9.0 s); `OTA successful`.
- ✅ **Clean boot** (log via `esphome logs`): API connected in 0.10 s, Wi-Fi Connected: YES,
  all sensors + **all 3 `homeassistant.text_sensor`s** (`climate_woonkamer`/`overloop`/
  `slaapkamer` → `climate.midea_ac_*`) subscribed and streaming live state; only the two
  benign `[W][app]` chip-rev/SRAM1 advisory lines, no errors / no boot loop.
- ⏳ **Tap verification pending user:** tap a `KOEL` readout → should flip to `WARM` (heat) and
  the Midea AC should switch to heating; tap again → `UIT` (off); again → `KOEL`. The Midea
  climates support cool/heat/off, so all three branches are valid targets.

## 5. Follow-up — WARM overflow fix (same session)
User reported that switching an AC to `WARM` made the text run off the right edge and the
AIRCO card showed a scrollbar. Cause: the status labels were at card-relative `x: 230`, leaving
only 78 px to the card's right edge (308) — the wide **W** in `WARM` (and `DROOG`/`AUTO`)
overflowed it, and the AIRCO card `obj` drew a scrollbar (latent until the toggle first set
heat mode; the ACs had always been cooling, so `WARM` was never rendered before). Fix: moved
the 3 status labels `x: 230 → x: 200`, aligning them under the existing tap buttons (which
were already at x:200, width:108) — ~108 px of room, no button change needed. Recompiled +
OTA-flashed (Flash 72.6 %), clean boot, 0 errors, all 3 climates subscribed.

---

# 2026-07-02 (session 15): Auditive feedback — all action buttons beep on tap

## Summary
Every interactive button now plays a short beep on tap, matching the Enyaq/Vin EV stop-buttons.
Added `rtttl.play "beep:d=4,o=5,b=100:16e6"` (an E6 16th-note — the same note as the `beep_loop`
over-power alarm) as the **last** `on_short_click` action to: Garage OPENEN, Garage SLUITEN,
Deurslot WACHT KAMER, VS4-V1, and the 3 AC mode toggles. The 2 EV stop-buttons already had it.
The **Pagina** page-flip button is intentionally **excluded** (no beep on every page change).
This broadens the old "beeps reserved for destructive EV stops" convention.

## 1. The beep
`rtttl.play: "beep:d=4,o=5,b=100:16e6"` — a single E6 (~1319 Hz) 16th-note at 100 BPM (~150 ms).
Same string already used by `beep_loop` (the >3000 W alarm) and the Enyaq/Vin buttons, so the
note + gain (10 %) are consistent device-wide. Placed **last** in each `on_short_click` (after
the `homeassistant.action`), matching the EV buttons' order — the action fires off to HA, then
the beep gives immediate feedback.

## 2. Buttons updated (7) + already-had-it (2) + excluded (1)
| Button | Before | After |
|---|---|---|
| Garage OPENEN / SLUITEN / Deurslot | silent | + beep |
| VS4-V1 (light toggle) | silent | + beep |
| AC Woonkamer / Overloop / Slaapkamer | silent | + beep (after the cool/heat/off `if`) |
| Enyaq / Vin EV stop | beep | unchanged |
| **Pagina** (page flip) | silent | **silent** (excluded) |

## 3. Implementation notes
- Switch buttons (garage / deurslot / VS4): beep appended at 14-space indent (their
  `on_short_click` items live at 14).
- AC buttons: beep appended at 20-space indent (deeper — nested inside the AIRCO card). A single
  `replace_all` on `hvac_mode: "cool"` added it after all 3 AC `if`/else blocks at once, since
  they share an identical final `cool` branch.
- **Typo caught before flashing:** the first Deurslot edit wrote `b:100` (colon) instead of
  `b=100`. RTTTL's header is `key=value` pairs comma-separated, then a `:` before the melody — a
  `b:100` would malform the header. Fixed and grepped to confirm no `b:100` remains.

## 4. Files modified
| File | Change |
|---|---|
| `cyd-ha-control.yaml` | + `rtttl.play "beep:…"` to 7 buttons' `on_short_click` (last action) |
| `CLAUDE.md` | + "Tap feedback — all action buttons beep" bullet; VS4 bullet no longer says "no beep"; status line (2026-07-02) |
| `changelog.md` | This session-15 entry |

No `secrets.yaml` / firmware-logic change — purely additive audio feedback.

## 5. Status
- ✅ **Compiled** (Flash **72.6 %**, unchanged — adding `rtttl.play` actions adds ~0). RAM 16.3 %.
- ✅ **OTA-flashed** to `192.168.1.74` (9.3 s); `OTA successful`.
- ✅ **Clean boot** (log via `esphome logs`): API connected in 0.12 s; the only beep-related lines
  are the benign `[C][rtttl:078]: Rtttl: / Gain: 0.100000` config dump (gain 10 %); no errors, no
  boot loop. (RTTTL parses at play-time, not boot, so the beep itself is exercised only on a tap.)
- ⏳ **Audio verification pending user:** tap each of the 7 newly-beeping buttons and confirm the
  short beep; confirm the Pagina button stays silent.

---

# 2026-07-02 (session 16): Retune tap beep — softer, shorter, distinct from the alarm

## Summary
The session-15 tap beep shared the same E6 note and the same global rtttl gain as the over-power
`beep_loop` alarm, so it sounded like a quiet copy of the alarm. On request, reworked it into a
**soft, short, lower-pitched blip** that's clearly distinct. All 9 action buttons (gate ×3,
VS4-V1, AC ×3, EV ×2) now call one `play_tap` script.

## 1. The new tap sound
| | Tap (new) | Over-power alarm (`beep_loop`) |
|---|---|---|
| Note | A5 (880 Hz) | E6 (1319 Hz) |
| Duration | ~62 ms (32nd note) | ~150 ms (16th note) |
| Gain | 0.05 | 0.10 |

RTTTL: `tap:o=5,b=120:32a5` (32nd-note A5 @ 120 BPM). Lower pitch + ~40% the duration + half the
gain → a soft "tick", not a beep.

## 2. Per-play volume — the rtttl gain constraint
`rtttl` exposes no per-play gain: `rtttl.play` takes only the song string, and `gain:` is a
single global component setting (id `buzzer`, `gain: 10%`) — verified in the venv's
`components/rtttl/rtttl.h` (it has a public `set_gain(float)` method but ESPHome exposes only
`play`/`stop`/`is_playing` as actions). So a quieter tap can't come from the RTTTL string alone.
The `play_tap` script calls `set_gain()` from a lambda:

```yaml
script:
  - id: play_tap
    mode: restart
    then:
      - lambda: id(buzzer)->set_gain(0.05);   # soft for the blip
      - rtttl.play: "tap:o=5,b=120:32a5"
      - delay: 120ms
      - lambda: id(buzzer)->set_gain(0.10);   # restore — alarm/doorbell keep full volume
```

The 120 ms `delay` lets the ~62 ms blip finish at the low gain before restoring; `mode: restart`
handles rapid double-taps (the last run always restores). Restore keeps `beep_loop` and the
doorbell at 0.10 — only a ~120 ms window per tap where another sound would briefly inherit 0.05
(negligible).

## 3. Wiring — one script, 9 callers
The 9 action buttons' `on_short_click` now end with `- script.execute: play_tap` (replacing the
inline `rtttl.play "beep:…16e6"`). To swap the 9 identical inline lines without touching the
alarm (which used the same string), the alarm's RTTTL *title* was renamed `beep:` → `alarm:`
(the title is ignored in playback, so the alarm sounds identical), then the remaining 9
`rtttl.play "beep:…"` tokens were `replace_all`-ed to `script.execute: play_tap`. Doorbell and
alarm behaviour unchanged.

## 4. Files modified
| File | Change |
|---|---|
| `cyd-ha-control.yaml` | + `play_tap` script (set_gain 0.05 → blip → restore 0.10); 9 action buttons → `script.execute: play_tap`; alarm RTTTL title `beep:`→`alarm:` (sonically identical) |
| `CLAUDE.md` | "Tap feedback" bullet rewritten for the soft blip + the gain mechanism; status bullet retuned |
| `changelog.md` | This session-16 entry |

## 5. Status
- ✅ **Compiled** (Flash **72.6 %**, ~unchanged). The `id(buzzer)->set_gain()` lambda compiled —
  confirms `set_gain` is reachable on the `Rtttl` component.
- ✅ **OTA-flashed** to `192.168.1.74` (8.9 s); `OTA successful`.
- ✅ **Clean boot**: 0 errors; rtttl reports `Gain: 0.100000` (the restored level). No regression.
- ⏳ **Audio verification pending user:** tap an action button → expect a soft, short, low blip
  (not the alarm-like beep). Tunable in `play_tap`: gain `0.05`, note `32a5`, BPM `120`.

## 6. Further retune (same session) — higher, shorter, quieter
User asked for another 50% volume cut, a much higher pitch, and shorter. Changed the `play_tap`
tone: gain 0.05 → **0.025**; note A5 880 Hz → **C7 2093 Hz** (`tap:d=4,o=7,b=240:32c`); duration
~62 ms → **~31 ms** (32nd note @ 240 BPM). Verified C7 is valid before flashing: the RTTTL parser
caps octave at `MAX_OCTAVE = 7` and the `NOTES[]` table includes C7 = 2093 Hz (index 37 of 49);
octave 8 would be rejected. Recompiled + OTA-flashed; clean boot (0 errors, rttl gain 0.1
restored). Final tap sound = a soft, short, **high** tick — clearly distinct from the E6 alarm.
User confirmed "Perfect".

# 2026-10-01 (session 17): Weekly AI usage cells + weekly reset countdowns

## Summary

Extended the main-page AI usage area from one row to two: weekly usage % for
both providers, then (second change) weekly reset countdowns styled after the
5h reset cells. Gate/door buttons shrunk to make room. One HA restart was
needed to load the new weekly-countdown template sensors. User verified
everything OK; the `cc 5h` reset cell showing `--` was diagnosed as correct
upstream behaviour (no active Claude session).

## 1. Weekly usage cells (row 2) — 2026-09-30

- Both HA weekly entities are **plain % sensors**, imported directly like the
  5h cells (no HA template needed):
  - `sensor.claude_usage_david_pro_week_usage` (9 % at the time)
  - `sensor.z_ai_weekly_quota_used` (13 %)
- New secrets: `claude_week_entity`, `zai_week_entity` (+ example file).
- Layout: row 2 at y 122 (initially 2 × 152-wide cells), row 1 shrank
  58 → 48 px tall (value `y:1` / caption `y:-1` keeps the same interior
  spacing), gate/door buttons shrunk 106 → 62 tall and moved y 130 → 174.
- Commit `f93294e`, pushed.

## 2. Weekly reset countdowns — 2026-10-01

- Row 2 split into **4 × 74-wide cells mirroring row 1**:
  `cc week | cc reset | z.ai week | z.ai reset` — the whole row is weekly, so
  the "reset" captions stay ≤ 10 chars and keep their proven 74 px fit.
- Two new HA template sensors (same pattern as the 5h countdowns, since
  timestamp entities arrive as ISO strings ESPHome can't compute on):
  - `sensor.claude_weekly_minutes_to_reset` ← `..._weekly_reset_time`
  - `sensor.z_ai_weekly_minutes_to_reset` ← `sensor.z_ai_weekly_reset_time`
  - Added to `/mnt/homeassistant/config/packages/ai_usage_countdowns.yaml`
    (live, via SMB) + the `hass-ai-usage-monitoring` project mirror.
- **Format `NdHH`** (days+hours, e.g. `5d13`): a week at the 5h `HuMM` format
  would render `168u00` and overflow a 74 px cell.
- New secrets: `claude_week_reset_entity`, `zai_week_reset_entity`.
- **HA restart required** (packages load at startup only) — user-approved,
  alarm disarmed first. After restart both sensors live (7981 min / 772 min)
  and the CYD re-subscribed automatically.
- Commits `d368b6c` (CYD repo) + `bbf4b99` (monitoring repo), both pushed.

## 3. "cc 5h reset shows `--`" — diagnosis (not a bug)

- After the restart the cell showed `--`. Root cause: the Claude account had
  **no active 5h session** (overnight lapse) →
  `sensor.claude_usage_david_pro_session_reset_time` = `unknown`
  (confirmed via `..._session_limit_usage` → `is_active: false`, usage 0 %).
- Anthropic sessions only exist while active, so there is legitimately no
  countdown; the template correctly outputs `unknown` → `--`.
- Self-heals within a poll cycle once Claude usage resumes. z.ai's rolling
  quota always has a reset time, so its cell never blanks.
- Left as `--` (honest "no countdown exists"); user informed, no change made.

## Notes / Caveats

- Row-1 weekly caption reuse: row 2 "reset" captions read as weekly-reset —
  intentional, documented in the YAML comment block.
- `montserrat_24` + `montserrat_14` in a 48 px cell needs value `y:1` /
  caption `y:-1` offsets — 2 px slack, verified rendering fine.
- Live HA packages are reachable via SMB at `/mnt/homeassistant/config`
  (john-ai workstation mount); mirror lives in the
  `hass-ai-usage-monitoring` repo and differs from live only in header comment.

---

# 2026-10-23 (session 18): Alarm mute — tap the power card to silence the over-power beep for 8 h

## Summary

Made the main-page power card (the only non-button area) a mute toggle for the
over-power alarm: one tap mutes for 8 h, a second tap unmutes early. Mute state is
visible on the card itself. Compiled, OTA-flashed, clean boot.

## 1. Firmware changes (`cyd-ha-control.yaml`)

- **New substitutions:** `mute_duration: "8h"`, `col_muted: "0x1A1A4A"` (BGR → true
  `0x4A1A1A` dark red).
- **New `globals`:** `alarm_muted` (bool, `restore_value: false` → a reboot clears it;
  the CYD has no RTC/time component, so remaining mute time can't survive a reboot).
- **`beep_loop`:** still loops while `power_high` is on, but wraps `rtttl.play` in
  `if !alarm_muted` — so unmuting mid-alarm resumes beeping on the next 3 s cycle.
- **New scripts:** `mute_timer` (`mode: restart`: set flag, card → `col_muted`, show
  icon, `delay: ${mute_duration}`, then `unmute_alarm`) and `unmute_alarm` (clear flag,
  card → `col_card`, hide icon).
- **Power card:** `obj` got `id: power_card`, `clickable: true`, `scrollable: false`,
  and an `on_short_click` toggle (`if alarm_muted` → `script.stop: mute_timer` +
  `unmute_alarm`, else `mute_timer`), ending with `play_tap` like all action buttons.
- **Indicator:** hidden `mute_icon` label — `LV_SYMBOL_MUTE` (``, built into
  Montserrat), `montserrat_14`, `col_high`, `TOP_RIGHT` x:-4 y:2.

## 2. Build / deploy

- `esphome compile` OK, `esphome upload --device <CYD_IP>` → OTA successful; boot log
  clean (no errors/warnings, sensors re-subscribed).
- Commit `0f4555d` pushed (firmware + CLAUDE.md section).

## Notes / Caveats

- Only the over-power alarm is muted — doorbell chime and tap ticks still sound (by design).
- **Pending user verification:** tap → dark-red card + 🔇 icon; tap again → normal.
  The 14 px icon might touch very wide readings (e.g. `-3500 W`) — move it if so.

---

# 2026-10-25 (session 19): Alarm trigger → EMS projected quarter-hour peak vs plafond

## Summary

The beep no longer fires on live power > 3000 W. It now fires when the EMS's
**projected end-of-quarter peak** exceeds the **EMS ceiling (plafond)** — currently
6.8 kW, and it tracks the monthly capacity bracket automatically.

## Changes

- Found the entities from the EMS dashboard ("⚡ Kwartier" card in
  `.storage/lovelace.ems`): "geprojecteerd einde kwartier" = `sensor.ems_kwartier_budget`
  (kW), plafond = `sensor.ems_plafond` (kW, 6.8).
- Two new `homeassistant` sensors `ems_projection` / `ems_ceiling` (secrets
  `ems_projection_entity`, `ems_ceiling_entity`; placeholders in `secrets.yaml.example`).
- `power_high` lambda → `projection > ceiling` (NaN/missing → false), 5 s debounce kept;
  renamed "Kwartierprojectie boven plafond". `beep_loop` + 8 h mute unchanged.
- `buzzer_threshold` → `red_threshold` (3000 W, now colour-only for the power card).
- Compiled (Flash 72.9 %), OTA-flashed; boot log shows both EMS sensors live
  (0.91 / 6.80 kW), clean boot.

## Notes

- Old HA entity `…_power_above_threshold` is orphaned (unreferenced) — safe to delete.
- Live trigger not yet field-tested (needs a real over-ceiling quarter).
- Docs follow-up: remaining "over-power" wording for current behaviour in README/CLAUDE.md
  changed to "over-ceiling" (historical status entries left as-is).

---

# 2026-11-15 (session 20): Stille Uren — CYD silent during HA quiet hours

## Summary

The CYD now never makes a sound during HA's **Stille Uren** (quiet hours): over-ceiling
alarm, doorbell chime and tap ticks are all skipped while quiet hours are active.

## Changes

- Located HA's quiet-hours state: `input_boolean.text_to_speech_volume_muted`, switched
  by the 'TTS: Quiet hours mute/unmute (weekday/weekend)' automations at the
  `input_datetime.stille_uren_*` times (now 21:00 to 09:30 weekdays, 21:00 to 10:00 weekend).
  Other HA automations (TTS etc.) already use it as an "is it quiet?" condition.
- New secret `quiet_hours_entity` (placeholder `input_boolean.your_quiet_hours` in
  `secrets.yaml.example`).
- New `homeassistant` binary_sensor `quiet_hours` (internal). `on_press` → `rtttl.stop`
  (cuts a tune in progress) + log; `on_release` → log.
- Guards on all 3 `rtttl.play` paths: doorbell button (`if` + "suppressed" log),
  `beep_loop` (`!alarm_muted && !quiet_hours`), `play_tap` (whole body inside `if`).
- Compiled, OTA-flashed; boot log shows the sensor subscribed to the boolean.
- **Live test 21:37:** pressed the doorbell chime button from HA during quiet hours →
  log `Doorbell chime suppressed (stille uren)`.
- Docs: CLAUDE.md section "Stille Uren / quiet hours" + status line, README feature bullet.
  Commit `620b776`, pushed.

## Notes

- No HA state yet (boot / HA offline) → treated as not quiet → sound allowed.
- `beep_loop` keeps looping during quiet hours, so an ongoing over-ceiling alarm resumes
  beeping at the unmute time.
- Changing the quiet-hours times in HA needs no reflash.
- The doorbell button's real HA entity is `button.<room>_cyd_control_display_doorbell_chime`;
  the docs' `button.your_cyd_doorbell_chime` is a placeholder (a service call to it
  returns ok but does nothing).

---

# 2026-11-18 (session 21): Power colour follows the EMS capacity bracket

## Summary

The main-page power value's red colour now follows the capacity bracket (same rule as the
Awtrix clock got today) instead of a fixed 3000 W: red when the EMS projected end-of-quarter
reaches the EMS plafond. The beep alarm stays tied to projection > plafond only.

## Changes

| Case | Colour | Beep |
|---|---|---|
| projection or plafond missing/NaN | orange (`col_error`, true `0xFF9100`) | silent |
| projection < plafond, live < 2500 W | green (`col_low`) | no |
| projection < plafond, live >= 2500 W | blue (`col_mid`) | no |
| projection >= plafond | red (`col_high`), immediate | only when projection > plafond for 5 s |

- New script `update_power_color` (`mode: queued`) sets `power_label` `text_color`; called
  from the `on_value` of `power_combined`, `ems_projection` and `ems_ceiling`.
- `color_threshold` 200 → **2500 W** (user request); `red_threshold` removed.
- `power_high` / `beep_loop` logic unchanged (already proj > plaf, NaN → false); comment
  clarified.
- Compiled, OTA-flashed; clean boot, proj 5.28 kW vs plaf 5.90 kW (not red, no beep).
- README + CLAUDE.md updated. Commit `cebd978`, pushed.

## Notes

- Edge case: projection == plafond shows red but does not beep (beep needs `>`).
- `sensor.ems_kwartier_budget` updates every ~1-2 s, so the colour script runs often; cheap,
  no warnings in the log.
- Visual verification pending user (orange only appears if an EMS sensor drops out).

---

# 2026-12-01 (session 22): UI restyle, all pages (Tessera-inspired)

## Summary

User asked whether `tessera-maxgramser.on-forge.com` could make the interface nicer. Tessera
turned out to be a complete replacement firmware (AGPL, ESPHome-based, drag-and-drop tile
editor), not a theme, so we kept our firmware and borrowed its look. Mocked up the main page
on a Design canvas (current vs new vs alarm/muted), then implemented it and, over three more
feedback rounds, restyled all four pages.

## 1. Backup / rollback point (before any change)

| What | Where |
|---|---|
| Git tag (pushed) | `pre-restyle-2026-12-01` (= commit `b074896` state of the yaml) |
| Local copy (git-ignored via new `/backups/` rule) | `backups/2026-12-01-pre-restyle/`: `cyd-ha-control.yaml`, `secrets.yaml`, `firmware.ota.bin`, `firmware.factory.bin` (built 2026-11-18 21:41) |

Rollback:
```bash
esphome upload cyd-ha-control.yaml --device <CYD_IP> --file backups/2026-12-01-pre-restyle/firmware.ota.bin
# or
git checkout pre-restyle-2026-12-01 -- cyd-ha-control.yaml && esphome compile ... && esphome upload ...
```

## 2. Design iterations

| Round | Commit | Change | User feedback |
|---|---|---|---|
| Mockup | (Design canvas artifact) | main page: current / new / alarm-muted, 2x scale | "Looks great, implement" |
| 1 | `0c4252d` | main page: dark cards, ring gauges for AI usage, projection bar under power value, icon tiles, page dots on Pagina | colours bland, gauges small, do other pages |
| 2 | `964f638` | vivid palette, AI rings 52 -> 68 px, tiles icon + caption only (42 high), energy/devices/temp pages restyled, AC mode pills | colours still dull, temps should be a gauge |
| 3 | `63f250d` | saturated gradient fills on cards/tiles, power card filled with status colour, temps as LVGL meter dials | backgrounds too aggressive |
| 4 | `0677f5f` | **calm flat neutral backgrounds, vivid foreground** (values, icons, rings, pill rings, bolder dial bands + needles) | (final) |

**Design rule now documented in CLAUDE.md:** calm backgrounds, vivid elements; don't
reintroduce coloured fills without asking.

## 3. Final implementation details

- **Palette:** `col_card` (all cards), `col_tile` (all buttons, set in the theme), `col_track`;
  accents `col_ok/info/alert/warn/heat/warm/yellow/cold/ice/cyan/purple/claude/zai`. Old
  `col_low/mid/high/error/btn_bot` removed. All still BGR-swapped.
- **Main page:** power value + `power_bar` (EMS projection % of plafond, clamped) both in the
  status colour via the `power_color` global set in `update_power_color`. AI: Claude / z.ai
  cards 152x118 with two 68-px `arc` rings each (`*_5h_arc`, `*_week_arc`), brand-coloured
  fill/title/%. Tiles at y 194, 42 high: blue up/down arrows "Garage", purple padlock "Wachtkamer".
- **Page button (top_layer):** chevron + 4 dots `page_dot_0..3`, updated by each page's
  `on_load` -> `set_page_dots(page)` script.
- **Energie:** NET green while exporting, solar amber, battery green/blue, VS4-V1 bulb tile,
  EV stop tiles with red car icon + STOP.
- **Apparaten:** Was/Droog cards narrowed to 113 px (no longer under the Pagina button), value
  cyan/purple while > 5 W. AC rows are **pills** (`ac_*_btn` 106x34, label inside); climate
  text_sensors colour text + 2-px border (cool blue, heat orange, else grey). Tap logic unchanged
  (on_short_click blocks carried over verbatim).
- **Temperatures:** LVGL `meter` dials (144 px, 240 deg, rotation 150) with 9-px band arcs, 5-px
  white needle (`temp_*_needle`, `lvgl.indicator.update`, clamped), value `montserrat_32` in the
  gap coloured like its band. Buiten -10..40, Binnen 10..30.
- **Icons:** MDI webfont via `font: file: type: web` (`mdi_20`, `mdi_32`), only listed glyphs.
- Flash 72.6 % -> 75.0 %. Every round compiled, OTA-flashed, clean boot (no `[E]` lines).
- README + CLAUDE.md updated (new "UI restyle" section supersedes older layout/colour notes).

## Notes

- **YAML gotcha:** a lambda with `? :` must be quoted (`!lambda "return a ? b : c;"`), else
  "mapping values are not allowed here".
- MDI codepoints looked up in the MDI repo's `scss/_variables.scss` (e.g. lock-outline F0341,
  home-battery F1901, car-electric F0B6C, home-thermometer F0F54).
- ESPHome 2026.5 emulates `meter` on LVGL 9 `lv_scale` (arc indicators = scale sections);
  `lvgl.indicator.update` only changes value/opa, not colour.
- Saturated full-area fills looked aggressive and dark tints looked grey on this TN panel;
  neutral background + vivid foreground was the accepted balance.
- **Visual verification of round 4 pending user** (dial label spacing, icons, AC pill borders).
