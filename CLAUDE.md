# CYD Home Assistant Control Display

## Overview
ESPHome firmware for a Cheap Yellow Display (CYD / ESP32-2432S028) acting as a wall control panel for Home Assistant.

## Hardware
- **Board**: ESP32-2432S028 ("Cheap Yellow Display"), ESP32 dual-core, 240 MHz
- **Display**: 2.8" 320×240 ILI9341, SPI
- **Touch**: XPT2046 resistive, separate SPI bus
- **Audio**: Speaker amp on GPIO26
- **Backlight**: GPIO21

## Project Files
- `cyd-ha-control.yaml` — Main ESPHome firmware config
- `secrets.yaml` — **single source of truth for ALL site-specific values** (git-ignored): Wi-Fi, API key, HA entity IDs, and IPs. Matches HA's `/config/esphome/secrets.yaml` for the API key.
- `secrets.yaml.example` — sanitized template committed in place of the real secrets
- `CYD-HA-Control-SPEC.md` — Original functional specification

## Public Repo / Secrets Convention
- Repo is **public** at https://github.com/steemandavid/CYD-HA-display
- No committed file may contain real site-specific data. The firmware pulls entities via
  ESPHome `!secret` (`!secret power_entity`, `garage_open_switch`, `garage_close_switch`,
  `doorlock_switch`, `claude_5h_entity`, `claude_reset_entity`, `zai_5h_entity`, `zai_reset_entity`,
  `temp_outside_entity`, `temp_inside_entity`);
  docs use placeholders (`<HA_IP>`, `<CYD_IP>`, `<your-wifi-ssid>`,
  `switch.your_garage_open`, etc.). Real values live only in local `secrets.yaml`.
- This is a plain (Syncthing-synced) dir with a git repo + GitHub remote — commit/push on changes.

## Key Technical Decisions

### Display Driver
- **Model: ILI9342** (not ILI9341) — same chip/init sequence but default 320×240 landscape dimensions
- `ili9xxx` platform (NOT `mipi_spi` — mipi_spi causes garbled output on this board)
- No `rotation` or `transform` needed — the ILI9342 model + LVGL `rotation: 0` gives correct landscape orientation
- LVGL blocks `rotation` in display config — use `model: ILI9342` to avoid needing it
- `buffer_size: 25%` (no PSRAM on CYD)
- **Colours are written BGR (R/B byte-swapped)** — the ILI9342 model sets `MADCTL=0x48` (BGR bit), so the panel swaps red/blue; the `col_*` substitutions pre-swap R/B to compensate. `color_order: BGR` has NO effect on the LVGL direct-buffer path (verified empirically — it left the output unchanged), so the swap must be handled in the colour values themselves. Without this, blue renders orange and red renders blue; green looked fine (nearly swap-symmetric), which hid the bug until blue/red were actually used (2026-06-13). The same BGR rule applies to the AI-row brand colours: `col_claude` (true `0xD97757` Claude clay → stored `0x5777D9`) and `col_zai` (true `0x5B8DEF` z.ai blue since the 2026-12-01 restyle → stored `0xEF8D5B`; was `0x1F63EC`).

### Alarm mute (2026-10-23)
- **Tap the main-page power card** to mute the over-ceiling `beep_loop` alarm (see "Over-ceiling alarm") for `mute_duration` (`8h` substitution); **tap again to unmute** early. Toggle plays the `play_tap` tick.
- State = `globals` bool `alarm_muted` (not restored → a reboot clears the mute). Timer = `mute_timer` script (`mode: restart`, `delay: 8h` → `unmute_alarm`); unmute-early = `script.stop: mute_timer` + `unmute_alarm`.
- `beep_loop` keeps looping while muted and only skips `rtttl.play`, so unmuting mid-alarm resumes beeping immediately. Only the alarm is muted — doorbell chime and tap ticks still sound.
- **Visual:** power card bg → `col_muted` (dark red, true `0x3A1C1E` since 2026-12-01) + an `LV_SYMBOL_MUTE` (`\uF026`, built into Montserrat) icon in `col_alert` at the card's top-right.

### UI restyle, all pages (2026-12-01, Tessera-inspired)
- Mocked up on a Design canvas first (main page: current vs new vs alarm/muted), implemented, then a 2nd round on user feedback ("colours too bland, gauges too small, do the other pages too"). **This supersedes the layout/colour details in the older per-page sections below** (Energy & Devices, Multi-page, AI usage rows, Alarm mute visuals).
- **Round 3 (colours "still dull"):** the dark tints looked grey on this TN panel, so cards/tiles are now **saturated vertical gradients** (`bg_color` = top `g_*_t`, `bg_grad_color` = bottom `g_*_b`, `bg_grad_dir: VER`) with white text (dark `col_dark_text` on the yellow/amber fills). Accent colours `col_ok/info/alert/heat/warm/cold/ice`. All BGR-swapped.
- **Theme:** every button defaults to a flat `col_tile` (radius 10, no shadow, `bg_grad_dir: VER` with grad = same colour); buttons override `bg_color` + `bg_grad_color`.
- **Icons:** MDI webfont, `mdi_20` (tiles + card headers) and `mdi_32` (light tile, temp page), only listed glyphs compiled. Codepoints from MDI `scss/_variables.scss`. LVGL built-ins have no padlock.
- **Main page:** the **power card itself** is the status gradient (green / blue / red / orange from `update_power_color`, stored in globals `power_color` + `power_color_b`), white value, white `power_bar` (EMS projection % of plafond) on a 30 % black track. Muted = flat `col_muted`; `unmute_alarm` re-runs `update_power_color` to restore it, and `update_power_color` skips the card while muted. AI = Claude coral / z.ai blue gradient cards 152x118, two 68-px `arc` rings each (white indicator on a deep brand track, % `montserrat_20`, "5u"/"week" in the gap, reset `montserrat_14`). Gate/door tiles 42 high (y 194), icon + caption only: garage blue gradient, Wachtkamer purple gradient.
- **Energie:** NET card neutral (flash icon; NET value green while exporting), solar card amber gradient (dark text), battery card green gradient, VS4-V1 yellow gradient tile 74x106 (lightbulb), EV stop buttons red gradient 152x54 with car icon.
- **Apparaten:** Was/Droog cards 113 wide (clear the Page button) **fill with a cyan / purple gradient while > 5 W** (`washer_card` / `dryer_card` updated from the Shelly `on_value`), neutral when idle. AIRCO rows have a **mode pill** (`ac_*_btn`, 106x34, radius 17) with `ac_*_label` *inside*; the climate text_sensors set pill colour (cool `col_ac_cool` blue, heat `col_ac_heat` orange, else `col_tile`) and text (white / grey). Tap logic (cool -> heat -> off) unchanged.
- **Temperatures = dial gauges:** each card has an LVGL `meter` (144 px, 240-degree scale, `rotation: 150`) with coloured band `arc` indicators + a white `line` needle (`temp_outside_needle` / `temp_inside_needle`, updated via `lvgl.indicator.update`, clamped to the range) and the value `montserrat_32` in the dial's bottom gap, coloured like its band. Buiten -10..40 (bands <=0 ice, 0-12 blue, 12-20 green, 20-26 amber, 26+ red); Binnen 10..30 (<18 blue, 18-23 green, 23-26 amber, 26+ red). In ESPHome 2026.5 the meter is emulated on LVGL 9 `lv_scale` (arcs = scale sections).
- **Page button:** chevron + 4 page dots (`page_dot_0..3`); each page's `on_load` calls `set_page_dots(page)`. Adding a page = add a dot + an `on_load`.
- **YAML gotcha:** a lambda containing `? :` must be quoted (`!lambda "return a ? b : c;"`) or YAML fails with "mapping values are not allowed here".
- Flash 72.6 % before the restyle -> 75.1 % after round 3 (gradients, meters, montserrat_32).
- **Rollback:** git tag `pre-restyle-2026-12-01`, plus `backups/2026-12-01-pre-restyle/` (git-ignored: yaml, secrets, `firmware.ota.bin` built 2026-11-18). Quickest: `esphome upload cyd-ha-control.yaml --device <CYD_IP> --file backups/2026-12-01-pre-restyle/firmware.ota.bin`, or `git checkout pre-restyle-2026-12-01 -- cyd-ha-control.yaml` then compile + upload.

### Stille Uren / quiet hours (2026-11-15)
- The CYD makes **no sound at all** during HA's Stille Uren: alarm `beep_loop`, doorbell chime and `play_tap` ticks are all skipped while `quiet_hours` is on.
- `quiet_hours` = `homeassistant` binary_sensor on `!secret quiet_hours_entity` = `input_boolean.text_to_speech_volume_muted`. That is HA's quiet-hours state: the 'TTS: Quiet hours mute/unmute (weekday/weekend)' automations switch it at the `input_datetime.stille_uren_*` times (21:00 to 09:30 weekdays, 21:00 to 10:00 weekend in Nov 2026). Changing those times in HA needs no reflash.
- Turning on also does `rtttl.stop` (cuts a beep in progress). No HA state yet (boot, HA offline) -> state false -> sound allowed.
- `beep_loop` keeps looping while quiet (like the 8 h mute), so the alarm resumes at the unmute time if still over the ceiling.
- Verified 2026-11-15 21:37: pressing `button.your_cyd_doorbell_chime` during quiet hours logged "Doorbell chime suppressed (stille uren)".

### Speaker
- Uses `ledc` output on GPIO26 (NOT `esp32_dac` — rtttl doesn't support esp32_dac)
- RTTTL gain at 10%

### Doorbell chime (2026-06-23)
- The CYD chimes a 3× ding-dong (~3.25 s) when any of the 4 front-door doorbell buttons on ESP-209 (`binary_sensor.your_doorbell_1..4`) is pressed.
- **Driven from HA, not self-subscribed**: a template `button` "Doorbell Chime" in the firmware does `rtttl.play` on press (`Doorbell:d=4,o=5,b=120: c6,g5,16p,c6,g5,16p,c6,g5` — C6 "ding" → G5 "dong", perfect 4th, ×3); HA's doorbell automation (id `1686663509022` 'TTS: deurbel ingedrukt') presses it as its **first action** so the chime fires immediately (before the ESP-221 MP3 + delays).
- HA button entity is `button.your_cyd_doorbell_chime` — the device is registered in HA as `<room>_cyd_control_display` (NOT `cyd_control_…`); confirm via `list_entities`, don't assume.
- **Additive** — ESP-221's doorbell MP3, Telegram, and the Dutch TTS in the same automation are unchanged.
- The CYD amp is RTTTL-only (no MP3), so it can't replay the ESP-221 doorbell `.mp3`; it plays a generated melody instead.
- Caveat: needs ESP-209 online to trigger on a real press (ESP-209 was offline 2026-06-23); press `button.your_cyd_doorbell_chime` directly from HA to test the chime independently.

### Power Sensor
- `sensor.your_power` reports in **kW** (not W) — multiplied by 1000 in lambdas
- **Power value colour (2026-11-18, mirrors the Awtrix rule):** computed by the `update_power_color` script, run from the `on_value` of `power_combined`, `ems_projection` and `ems_ceiling` (so it updates when the EMS values change, not only on live power).
  - **Red** (`col_high`) = EMS projection **>=** plafond (immediate, no debounce): using more now raises this month's capacity bracket.
  - Within the bracket: **green** < `color_threshold` (**2500 W**, live power ×1000), **blue** at/above.
  - **Orange** (`col_error`, true `0xFF9100`) = projection or plafond missing/NaN. The beep stays **silent** in that case.
  - `red_threshold` (3000 W) was removed. Edge case: projection == plafond is red but does not beep (beep needs `>`).

### Over-ceiling alarm (2026-10-25)
- `beep_loop` is armed by `binary_sensor` `power_high` ("Kwartierprojectie boven plafond"), true when the **EMS projected end-of-quarter peak > EMS ceiling** (5 s `delayed_on`). Beeps **only** when projection > plafond; missing/NaN on either -> silent. Replaces the old live-power > 3000 W trigger.
- Projection = `ems_projection_entity` (`sensor.ems_kwartier_budget` — the EMS dashboard's "geprojecteerd einde kwartier", **kW**); ceiling = `ems_ceiling_entity` (`sensor.ems_plafond`, **kW**, dynamic — follows the monthly capacity bracket, 6.8 kW in Oct 2026). Both kW → compared directly, no ×1000. Missing/NaN on either → no alarm.
- Identified from the EMS Lovelace dashboard (`.storage/lovelace.ems`, "⚡ Kwartier" markdown card: `proj = states('sensor.ems_kwartier_budget')`). The sensor is defined in HA `packages/ems_p1_pwm.yaml`.
- The binary sensor rename created a new HA entity (`…_kwartierprojectie_boven_plafond`); the old `…_power_above_threshold` is orphaned — nothing in HA referenced it (grep'd), so it can be deleted from the entity registry.

### Touch (XPT2046)
- Transform: `swap_xy: true, mirror_x: true, mirror_y: true` — correct combo for this PCB
- A wrong `mirror_x` stays hidden while widgets are full-width-stacked (only Y selects the
  widget); it only surfaces with side-by-side widgets, as flipped left/right taps
- This is a *touch* transform, separate from the display (the display needs no transform)

### Home Assistant
- HA runs on Proxmox VM at `<HA_IP>`
- ESPHome secrets at `/config/esphome/secrets.yaml` on HA
- CYD adopted in HA ESPHome integration, API connected
- Wi-Fi SSID: `<your-wifi-ssid>`

### AI usage rows (2026-06-19; weekly cells added 2026-09-30)
- **Two display-only rows** between the power card and the buttons on `main_page` — each 4 × 74-wide cells, h 48:
  - **Row 1** (y 70): `cc 5h` / `cc reset` / `z.ai 5h` / `z.ai reset` — 5h % + reset countdown. Claude cells = clay `#D97757` (`col_claude`), z.ai = blue `#1F63EC` (`col_zai`).
  - **Row 2** (y 122): `cc week` / `cc reset` / `z.ai week` / `z.ai reset` — **weekly** % + weekly reset countdown. The whole row is weekly, so its "reset" captions read as weekly-reset (keeps captions ≤ 10 chars so they fit 74 px).
- The `%` cells import HA usage sensors directly (`claude_5h_entity`, `zai_5h_entity`, `claude_week_entity`, `zai_week_entity`) — the weekly % entities are plain % sensors (`sensor.claude_usage_david_pro_week_usage`, `sensor.z_ai_weekly_quota_used`), no template needed.
- **Weekly reset cells** (2026-10-01): same HA-template pattern as the 5h resets — 2 new sensors in `packages/ai_usage_countdowns.yaml` (`sensor.claude_weekly_minutes_to_reset`, `sensor.z_ai_weekly_minutes_to_reset`) computing minutes until the weekly reset timestamps. Shown as **`NdHH`** (days+hours, e.g. `5d13`) — a week at `HuMM` (`168u00`) would overflow a 74 px cell. Needed the HA restart (packages load at startup only).
- **`cc 5h` reset cell showing `--` with 0 % usage is normal** (2026-10-01): Anthropic sessions — and their reset time — only exist *while active*. When no session is running, `sensor.claude_usage_david_pro_session_reset_time` is `unknown` (check `sensor.claude_usage_david_pro_session_limit_usage` → `is_active: false`), so the template outputs `unknown` → cell shows `--`. It self-heals within a poll cycle once usage resumes; z.ai's rolling quota always has a reset time, so its cell never blanks.
- **Reset cells need a computed value:** ESPHome's `homeassistant` sensor imports timestamp entities as an **ISO string**, not a usable number — so the countdowns are **HA template sensors** (`claude_reset_entity`, `zai_reset_entity`) outputting minutes-to-reset via `((states(...)|as_datetime - now()).total_seconds()/60)|round`. Defined in a YAML package (`packages/ai_usage_countdowns.yaml`, on the HA config mount + mirrored in the `hass-ai-usage-monitoring` project) — packages load only at startup, so creating/editing needs an HA restart (disarm the alarm first; alarm + Telegram + Frigate live on this box). On restart the CYD reconnects and re-subscribes, so the cells populate immediately. ESPHome formats minutes as `HuMM` (e.g. `1u23`); `isnan(x)` guard → `--`.
- Cells are display-only (not buttons) → touch routing is unaffected.
- **Layout after weekly row (2026-09-30):** the 3 gate/door buttons were shrunk 106→62 tall and moved y 130→174 to fit row 2; AI cells shrank 58→48 tall (value `y:1` / caption `y:-1` offsets keep the same interior spacing).
- **LVGL `obj` padding gotcha:** the cells need `pad_all: 0`. LVGL `obj` widgets have default padding that both shrinks the area children align into (so a `TOP_MID` value and a `BOTTOM_MID` caption collide) and draws a grey auto-scrollbar band along the bottom. `pad_all: 0` kills both. Final cell layout: 74×58, value `montserrat_24` at `TOP_MID`, caption `montserrat_14` at `BOTTOM_MID`.

### Multi-page UI + Temperature page (2026-06-29)
- The display is **multi-page** (4 pages; `temp_page` is now the **last**): `main_page` (power + AI row + gate buttons), then `energy_page`, `devices_page`, and `temp_page` (two side-by-side temperature cards). A **"Pagina" button on the `top_layer`** (always-on-top transparent page; top-right 74×64) is visible/tappable on *every* page; `on_short_click` → `lvgl.page.next` cycles to the next page. Adding a page = append to `lvgl: pages:`; the button keeps cycling through all of them. (`top_layer` is the cookbook's pattern to avoid repeating a nav widget on each page.)
- **Page-flip actions:** ESPHome LVGL exposes `lvgl.page.next:` / `lvgl.page.previous:` / `lvgl.page.show: <id>`. **Verify:** `lvgl.page.next` must wrap from the last page back to the first — if it doesn't, the last page's button is dead and we switch to an explicit `lvgl.page.show`.
- **Page 4 / last (`temp_page`):** `Buiten` (outside, `temp_outside_entity` = `sensor.your_outside_temperature`) and `Binnen` (inside, `temp_inside_entity` = `sensor.your_inside_temperature`) side by side — two 152×232 `col_card` panels (6-px margins, 4-px gap → 6+152+4+152+6 = 320). Value `montserrat_40` white, `align: CENTER` (sits mid-card, *below* the top-right Page button so no overlap; 48 was too wide for `-5.0°` in a 152 px card). Label `montserrat_14` `col_label` at `TOP_LEFT` to clear the button. Format `%.1f°`; `isnan(x)` → `--°`.
- **Power card shrunk** 300→230 wide, left-aligned (`align: TOP_LEFT, x:6`) on `main_page`, to leave the top-right 74×64 clear for the Page button. `power_label` re-centres inside 230. AI row + buttons unchanged.
- **° symbol:** renders in the built-in Montserrat fonts (LVGL's default font range includes 0xB0). Only a *custom* ESPHome font would drop it — there is none here. (Cookbook thermometer example uses `"%.1f°C"` with `montserrat_48`.)
- **Font note:** `montserrat_40` is a real built-in size; ESPHome compiles a built-in font on reference. If a compile ever rejects it, `montserrat_30` (used in the cookbook) is the fallback. Only one new font added → flash is fine (was 67.8 %).
- Sensors update their `temp_page` labels via `on_value` regardless of the active page, so values are current when you flip to the temp page (same as power/AI on page 1).

### Energy & Devices pages (2026-06-29)
- Two more pages appended to `lvgl: pages:` — **page 2 `energy_page`** ("Energie": NET grid power + average, two solar power readings (SolarLog + Solarman, W), home-battery charge/discharge, two EV **stop-buttons**) and **page 3 `devices_page`** ("Apparaten": washing machine + dryer power, three AC modes). The `top_layer` Pagina button cycles **4** pages (main → Energie → Apparaten → temp → main); `temp_page` is now **last** (moved from page 2 on user request); `lvgl.page.next` wraps fine.
- **NET reuses the existing `power_combined` sensor** (`!secret power_entity`, ESPHome `id: power_combined`) — a 2nd `lvgl.label.update: id: energy_net_label` was added to its `on_value`, so one sensor feeds both the main-page W card and the Energie W readout (same ×1000 kW→W conversion). **No duplicate sensor.**
- **9 new `homeassistant` sensors** (power_avg, solar_power, solar_solarman, marstek_charge, marstek_discharge, enyaq_power, vin_power, shelly0_power, shelly1_power). **Power figures shown in W** — NET, the average, and the Solarman solar reading are kW-native ×1000 → W (matching the main-page power card); SolarLog + battery + Shelly are already W. The `ZON` card therefore shows **two live solar readings** (SolarLog + Solarman) instead of live + today. `isnan(x)` → `--` (the ID.4 EV (`vin_*` entities) is currently `unavailable` → shows `--`, button is a no-op).
- **Climates need a `text_sensor`** (firmware's first): a climate entity's state is a mode *string* (`cool`/`off`/…) that a numeric `sensor` can't hold, so 3 `text_sensor: - platform: homeassistant` import them; `on_value` (`x` is `std::string`) maps mode → short Dutch code (`KOEL`/`WARM`/`AUTO`/`VENT`/`DROOG`/`UIT`) + colour (cool=`col_mid`, heat=`col_high`, else=`col_label`). This is the string-state analogue of the AI-row timestamp gotcha — verify the platform compiled (it did; all 3 subscribed in the boot log).
- **EV stop-buttons** (page 3): red (`col_high`), each shows the charger's live kW + a `STOP` label; `on_short_click` calls `switch.turn_off` (**not** `toggle`) + `rtttl.play "beep:…16e6"` (same beep note as `beep_loop`). Direct stop, no confirm (user-chosen). Same `homeassistant.action` path as the gate buttons — the per-device "Allow the device to perform Home Assistant actions" toggle is already ON.
- **Light toggle (page 2, top-right gap — 2026-07-01):** a 74×74 square button filling the gap *under the Pagina button* and right of the ZON/BATT cards (`x:240, y:70` — matches the Pagina button's width/x, 6-px right margin). `on_short_click` → `switch.toggle` on `verlichting_vs4_switch` (`switch.verlichting_vs4_v1`, a lighting switch) — same blind-toggle pattern + `homeassistant.action` path as the gate buttons (no on/off state feedback; beeps on tap like every action button); inherits the blue button theme. It is action-only, so like the gate buttons it produces no boot-log line.
- **Tap feedback — all action buttons play a soft UI tick (2026-07-02, retuned twice same-day):** every interactive button (gate buttons Garage OPENEN/SLUITEN + Deurslot, VS4-V1, 3 AC toggles, 2 EV stop-buttons) ends its `on_short_click` with `- script.execute: play_tap`. That script plays a **short, high, soft tick** — `tap:d=4,o=7,b=240:32c` (C7 2093 Hz, ~31 ms, gain 0.025) — deliberately distinct from the over-ceiling alarm `beep_loop` (E6 1319 Hz, 150 ms, gain 0.10). The **Pagina** page-flip button is the sole exception (silent). **Volume mechanism:** `rtttl` has *no per-play gain action* (verified in the venv `components/rtttl` — `play` takes only the song string; `gain:` is one global component setting, id `buzzer`), so `play_tap` calls the component's public C++ `set_gain()` from a lambda — drops to 0.025 for the tick, `delay: 120ms`, restores 0.10 so the alarm/doorbell keep full volume. C7 is the highest valid RTTTL note (`MAX_OCTAVE=7`). Tunable in the `play_tap` script: gain, note, BPM.
- **AC mode toggle (page 4 / devices_page — 2026-07-02):** each of the 3 AC status readouts (Woonkamer/Overloop/Slaapkamer) is now tappable — a transparent overlay `button` sits over each `ac_*_label` (108×36, card-relative x:200, y:32/70/108; clear of the top-right Pagina button, which ends at abs y:68 vs the rows at abs y≈108+). `bg_opa: TRANSP` + `border_width: 0` so the label shows through unchanged (only the tap area + LVGL press-feedback are added); the label keeps its `id`, so the existing `text_sensor` `on_value` update is untouched. **Status labels are at card-relative `x: 200`** (aligned under the button) — not the original `x: 230`: the wide **W** in `WARM` (and `DROOG`/`AUTO`) overflowed the 78 px from x:230 to the card's right edge (308) and triggered the AIRCO card's `obj` scrollbar (latent until the toggle first set heat mode — the ACs had always been cooling). x:200 gives ~108 px and lands the text exactly under the tap button. `on_short_click` **cycles cool → heat → off → cool** via `climate.set_hvac_mode`. **Secret-safe branching:** `entity_id` must stay a static `!secret` (it can't be resolved inside a C++ `!lambda` — secrets are YAML-time, lambdas are verbatim C++), so the next mode is chosen by an `if`/`else if`/`else` chain on `id(climate_*).state` rather than a templated `data:` map. Any non-cool/non-heat mode (auto/vent/dry/off) → cool. The readout reflects the *confirmed* mode once HA updates the climate (no optimistic flip, to avoid showing a mode the AC rejected). The 3 ACs are Midea units (`climate.midea_ac_*`, confirmed in the boot log). No new secrets (climate keys reused) and no new fonts → flash 72.4→72.6 %.
- **Layout:** page 2 (Energie) stacks NET card (w230, clears the top-right Pagina) + ZON card + BATT card + 2 EV buttons (152×78, y158) **+ a light-toggle button in the top-right gap under the Pagina button**. Page 3 (Apparaten) = Wasmachine/Droogkast cards (152×66) + a full-width AIRCO card (308×160, 3 rows). The **right-side cards pin caption+value `TOP_LEFT`** so they clear the top-right Pagina button — same trick as `temp_page`'s Binnen card (a centred value in a short card sits under the button).
- One new BGR colour: `col_solar` (`0x00B5F5` → true `0xF5B800` amber). Battery charge=`col_low` green, discharge=`col_mid` blue. **No new fonts** (reuses `montserrat_14`/`_24`) → flash only 71.8→72.4 %.
- All entity **units were confirmed live via HA** before formatting (don't assume kW/W — `power_combined`, the average, the EVs, and the Solarman solar reading are kW; SolarLog/battery/Shelly are W). 15 new `secrets.yaml` keys (9 sensors + 2 EV switches + 3 climates) + `verlichting_vs4_switch` (light toggle, added 2026-07-01); `power_combined` reuses `power_entity`.

## Current Status (2026-06-29)
- ✅ Display: correct orientation, full 320×240, clear image
- ✅ Power readout: live kW→W conversion working
- ✅ Wi-Fi + HA API: connected and stable
- ✅ OTA: working at <CYD_IP>
- ✅ **Buttons: firmware confirmed working** — diagnostic build with `logger.log` on `on_press`/`on_release`/`on_short_click`/`on_click` proved the full chain fires on a firm tap, and `homeassistant.action` runs to completion ("action sent" logged). Earlier "no log output" was a false alarm: that instrumented build had never actually been flashed+tapped. Buttons use `on_short_click` and call `switch.toggle` (one tap flips state, matching the HA dashboard — they are NOT momentary pushes). **Caveat:** ESPHome sending the action ≠ HA executing it — verify the per-device "Allow the device to perform Home Assistant actions" toggle is ON (HA → Settings → Devices → ESPHome → CYD), and confirm the switch entities (`switch.your_garage_open/close`, `switch.your_door_lock`) physically respond.
- ✅ Touch: healthy — calibration in-range and (after `mirror_x: true`) left/right taps route to the correct side-by-side button.
- ✅ UI: three buttons laid out side by side (tall rectangles) across the lower screen; power label green <200 W / red ≥200 W.
- ✅ Speaker/beep: working — boot-chime test (rtttl on GPIO26 LEDC, gain 60%) produced audible sound, log confirmed the LEDC note ramp. The over-threshold `beep_loop` alarm uses the same `rtttl.play` path so the mechanism is proven; the live >3000 W alarm hasn't been field-triggered yet (power currently reads negative).
- ✅ UI & tuning (2026-06-13): **dark theme** (screen `0x101418` + card panel `0x1A2028`); power value **3-tier** — green <200 W, blue 200–3000 W, red ≥3000 W; **colours written BGR** to compensate for the ILI9342 MADCTL red/blue swap (`color_order` is a no-op on the LVGL path — see Display Driver); buttons recolored to Home Assistant blue (`bg_color 0x03A9F4` → grad `0x0288D1`); door-lock label is now `Deurslot WACHT KAMER` (added space wraps cleanly). `buzzer_threshold` lowered 4000→3000 W; rtttl `gain` lowered 60%→10%.
- ✅ AI usage row (2026-06-19): 4-cell row (`cc 5h`/`cc reset` Claude-clay + `z.ai 5h`/`z.ai reset` z.ai-blue) inserted between the power card and the buttons; power card dropped its "Verbruik" label and shrank 96→64 px, buttons shifted down (y 110→122). `%` cells import HA usage sensors; reset cells import HA template sensors (minutes-to-reset). Cells are display-only — touch unaffected. See "AI usage row".
- ✅ Doorbell chime (2026-06-23): CYD plays a 3× ding-dong (~3.25 s) on doorbell press — template `button` "Doorbell Chime" in firmware + `button.press` as the first action in the 'TTS: deurbel ingedrukt' automation (id `1686663509022`). Additive — ESP-221 MP3, Telegram, and TTS kept. User confirmed audible. Pending: ESP-209 is currently offline, so real-press triggers wait on its return (test the chime by pressing `button.your_cyd_doorbell_chime` directly).
- ✅ Multi-page UI + temperature page (2026-06-29): display flips between `main_page` (power/AI/buttons) and a new `temp_page` (Buiten/Binnen temperatures side by side) via a `top_layer` "Pagina" button (`lvgl.page.next`). Power card shrunk 300→230 to clear the button. Temps from `temp_outside_entity` (outside) + `temp_inside_entity` (inside) — real IDs only in git-ignored `secrets.yaml`. Compiled (Flash 71.8 %), OTA-flashed, **user-confirmed perfect** — page flip + `lvgl.page.next` wrap + `°` rendering all good. See "Multi-page UI + Temperature page".
- ✅ Energy & Devices pages (2026-06-29): two more pages — `energy_page` (NET power reusing `power_combined` + avg + solar + battery + 2 EV stop-buttons) and `devices_page` (washer/dryer + 3 AC modes). Power shown in W (kW-native readings ×1000); climates via the firmware's first `text_sensor` block; EV buttons `switch.turn_off` + beep. Compiled (Flash 72.4 %), OTA-flashed; boot log confirms all 9 new sensors + 3 text_sensors subscribed, clean boot, no errors. **Visual/tap verification pending user** (4-page cycle wrap, AC chips show `KOEL`, EV stop-tap — test the unavailable ID.4 (`vin_*`) button first as a safe no-op). See "Energy & Devices pages".
- ✅ Light toggle on energy page (2026-07-01): 74×74 blue button in the top-right gap under the Pagina button (right of ZON/BATT), `switch.toggle` on `switch.verlichting_vs4_v1`. Compiled (Flash 72.4 %), OTA-flashed, clean boot (all sensors live, no errors). **Visual/tap verification pending user** (button renders top-right on page 2; tap toggles the light).
- ✅ AC mode toggle on devices page (2026-07-02): the 3 AC status readouts are tappable — tap cycles cool→heat→off→cool via `climate.set_hvac_mode` (secret-safe `if`-branching). Compiled (Flash 72.6 %), OTA-flashed, clean boot (all 3 climate text_sensors subscribed, no errors). **Tap verification pending user** (tap a KOEL readout → flips to WARM/heat; the Midea ACs support cool/heat/off). See "AC mode toggle".
- ✅ Tap feedback on all action buttons (2026-07-02, retuned twice same-day): all action buttons (gate, VS4-V1, AC, EV) call a `play_tap` script → soft **C7 2093 Hz ~31 ms tick at gain 0.025**, distinct from the E6 over-power alarm (volume set/restored via a `set_gain()` lambda, since `rtttl` has no per-play gain action; C7 is the max RTTTL octave). **Pagina excepted** (silent). Compiled (Flash 72.6 %), OTA-flashed, clean boot (rtttl gain 0.1, no errors). **Audio verification pending user** (tap → soft high tick; tunable in `play_tap`).
- ✅ Weekly AI usage cells (2026-09-30): row 2 under the existing AI row — `cc week` (clay) + `z.ai week` (blue), 152×48 each, importing the HA weekly % sensors directly (units verified live: both %). Gate/door buttons shrunk 106→62 tall (y 130→174) to make room. Compiled, OTA-flashed; boot log confirms both weekly sensors subscribed with live states (9 % / 13 %). **Visual verification pending user** (row 2 renders, values populate, buttons still tappable at reduced height).
- ✅ Weekly reset countdowns (2026-10-01): row 2 split into 4 × 74 cells matching row 1 — `cc week | cc reset | z.ai week | z.ai reset`. Two new HA template sensors (`*_weekly_minutes_to_reset`) in `packages/ai_usage_countdowns.yaml` (live + `hass-ai-usage-monitoring` mirror); format `NdHH`. HA restarted (user-approved) → sensors live (Claude 5d13, z.ai 0d12); CYD re-subscribed after restart. **User-verified OK** — the one oddity (`cc 5h` reset showing `--`) is correct upstream behaviour: no active Claude session → no reset time (see AI usage rows).

- ✅ Alarm mute (2026-10-23): tap the main-page power card → over-power alarm muted 8 h (`mute_duration`), tap again → unmute; muted = dark-red card + 🔇 icon top-right. Compiled, OTA-flashed, clean boot. **Tap/visual verification pending user** (also check the icon doesn't touch wide readings like `-3500 W`). See "Alarm mute".

- ✅ Alarm trigger → EMS (2026-10-25): beeps when the EMS projected end-of-quarter peak exceeds the EMS plafond (was: live power > 3000 W). Both sensors subscribed live (0.91 vs 6.80 kW), clean boot. **Field verification pending** (needs a real over-ceiling quarter). See "Over-ceiling alarm".

- ✅ Power colour follows the capacity bracket (2026-11-18): red = EMS projection >= plafond, green/blue split at 2500 W within the bracket, orange = EMS data unavailable; `red_threshold` removed. Compiled, OTA-flashed, clean boot (proj 5.28 vs plaf 5.90 kW). **Visual verification pending user.** See "Power value colour".

- ✅ UI restyle, all pages (2026-12-01): vivid palette, tinted cards, bigger AI ring gauges, icon tiles, MDI icons, AC mode pills, temperature colours, page dots. Round 1 (main page) user-approved; round 2 feedback: colours dull + gauges small; round 3 (saturated gradients, temperature dial gauges) compiled (Flash 75.1 %), OTA-flashed, clean boot. **Visual verification of round 3 pending user.** Rollback tag `pre-restyle-2026-12-01`. See "UI restyle".

- ✅ Stille Uren (2026-11-15): CYD silent (alarm, doorbell, tap ticks) while HA's `input_boolean.text_to_speech_volume_muted` is on. Compiled, OTA-flashed, doorbell press during quiet hours verified suppressed. See "Stille Uren / quiet hours".

## ESPHome Environment
- Venv: `~/esphome-cyd-venv`
- Version: ESPHome 2026.5.3
- Serial port: `/dev/ttyUSB0` (first flash only, then OTA)
- Build/flash: `esphome compile` then `esphome upload … --device <cyd_ip>` (NOT `run` — it hangs on the "show logs?" prompt).
- **PlatformIO `esptool` breakage (2026-06-29):** a compile failed at `bootloader.bin` with `ModuleNotFoundError: No module named 'esptool'` — the penv had a dangling editable `esptool` install pointing at a deleted `~/.platformio/packages/tool-esptoolpy`. Fix: `~/.platformio/penv/bin/python -m pip uninstall -y esptool && ~/.platformio/penv/bin/python -m pip install esptool` (→ real `esptool 5.3.1`). Repeat if it recurs.
