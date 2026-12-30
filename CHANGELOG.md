## [2.11.0] - 2026-12-30

### Added
- New `bubble_light_v2` button-card template (`dashboards/button_templates/bubble_light_v2.yaml`), layered on `bubble_base`: light on/off colours, a green locked-state tint with an `mdi:lock` padlock, a tap that toggles the light then releases its lock when turning it off, a guarded long-press that toggles the lock, and the two-row grid carrying the mushroom brightness slider and motion dot — a card is now just `type` / `template` / `section_mode` / `name` / `variables`
- All 17 light cards migrated onto it — 11 in House Lights, 4 in Garden, 1 in Lounge, 1 in Office — each regrouped into `horizontal-stack` rows with `show_state: false`
- Garden popup: "Sensors (Plant Moisture)" section with P1/P2/P3 soil-moisture chips (tappable for history), amber below 35% and red below 20%
- Garden popup: "Waste Collection Schedule" auto-entities list of General/Recycling/Organics sorted earliest-first, fed by three new template sensors in `template.yaml` (`general_waste_collection_date`, `recycling_collection_date`, `organics_collection_date`) that expose an ISO `collection_date` attribute so the list can sort
- Toolbar: Garden button (`mdi:flower-tulip-outline`, navigates to `#garden`) with a red badge dot while any plant sensor is below 20%
- Lounge popup: temp/humidity status chips, and the Lounge home room card now shows temperature/humidity emoji beside its name with colour-thresholded values in its label
- `motion-sensor-on` theme variable in both themes

### Changed
- Slider fill now overlays the background track exactly: mushroom sized it with a fractional `scale3d()` transform that the browser rasterises onto its own layer ~1px down and right of the track, so it is sized with `width: calc(var(--value, 0) * 100%)` instead, reached through a double card_mod shadow pierce into `mushroom-slider`
- Slider off-state track recoloured via `--bg-color-inactive` — mushroom switches to that variable when a light is off, so the existing `--bg-color` override never applied to it
- Smooth state transitions: `bubble_base` card/img_cell/icon at 0.5s, `room_button` and `scene` at 1s
- Dark theme darkened (`primary-background-color`, `card-background-color`, `selected-color`, `popup-header-background`) with `bubble-icon-glow-on` brightened to `rgb(81, 177, 255)`; light theme `bubble-icon-background-color` retuned to `rgb(220, 218, 218)`
- Battery popup rows read their name from the state's `friendly_name`, because HA's `formatEntityName()` ignores `customize.yaml` names for entities with unique IDs
- Separator spacing: shared `separator` decluttering template `margin_top` -10px → 8px, and the per-popup `margin_top: "-5px"` overrides dropped across Bedroom, Office, Lounge and Lights (some replaced with `separator_width: 100%`); redundant 30px gap cards removed from Bedroom and Office
- Light cards renamed and re-iconed (Spotlight 1/2, Porch Light, Loo, Foyer, Office)
- `AGENTS.local.md` documents that editing anything under `dashboards/**` requires `touch dashboards/ui-lovelace.yaml` to reload — this build has no `lovelace.reload_lovelace` service

### Removed
- `dashboards/button_templates/bubble_light.yaml`, superseded by `bubble_light_v2`; no references remain
- `light_row_v2` decluttering template (~175 lines) from `dashboards/includes/decluttering.yaml`

## [2.10.0] - 2026-12-15

### Added
- New automation to check state of google calendar. any change triggers new automation instead of once per day allowing for manual updates 

## [2.9.1] - 2026-12-15

### Added
- chip cards in office and bedroom popups. Office includes temp and humidity
and bedroom has temp, humidity and air quality

## [2.9.0] - 2026-12-15

### Added
- Printer ink levels in the Office popup: new shared include `dashboards/includes/printer_ink.yaml` (the conditional ink block, gated on `sensor.hp_color_laserjet_mfp_m277dw` being available), pulled into `popup_cards/office.yaml` behind its own gap card and separator alongside the existing block in `popup_cards/printers.yaml`, so both pop-ups render from one source

### Changed
- `popup_cards/printers.yaml` slimmed by ~290 lines: the inline ink-level block replaced by `!include ../includes/printer_ink.yaml`
- Printer and vacuum toolbar buttons in `bottom_tools.yaml` switched from a templated `styles.card.display` hide/show to native `visibility:` conditions (`sensor.hp_color_laserjet_mfp_m277dw` not unavailable; `input_boolean.purifier_vacuum` not off)
- `switch.office_wall_r` (Desk Wall R — NAS power) in the Office popup is now status-only: `tap_action` and `hold_action` set to `none` so it cannot be toggled from the GUI, and the card renders at `opacity: 0.6` to match the existing unavailable-state dimming; switching it off still requires a graceful powerdown first
- Dropped `initial: off` from `input_boolean.its_christmas` in `configuration.yaml`, so its state persists across restarts instead of being reset on boot

## [2.8.0] - 2026-12-07

### Added
- Subwoofer button in the Lounge popup (`switch.smart_switch_s3`, `bubble_lookalike`, `mdi:speaker`) for manual toggling while Spotify plays over Wi-Fi, where no entity reports soundbar power
- Subwoofer follows AV scenes in the Lounge flow: `switch.turn_on` wired to the movie/wii/music outputs of the scene dispatch, plus a new AV-only `Scenes still on?` check (movie/wii/reading) firing `switch.turn_off` when the last AV scene ends; Chill and Whatsapp deliberately excluded from that check
- Printer button in the Office popup (`switch.smart_switch_s4`, `bubble_base`, HP M277dw as attribute entity)
- `Living Room Shield Master` universal media player in `configuration.yaml`, selecting between the NVIDIA Shield and Android TV child by playback state

### Changed
- Lovelace resource URLs migrated from `/hacsfiles/` to `/local/community/`
- `bubble_base` state display reworked: charging states (`charging`/`discharging`/`full`/`not_charging`) render as sentence-cased labels and map onto the on/off colour states; the null-entity check now runs first
- Office room-card temp/humidity label now applies its computed colours to the spans (they were calculated but never emitted) and the red threshold moved 29 → 30 °C to match the bedroom card
- Xmas scene card indentation fixed in `home_cards/scenes.yaml` (was a list under `card:`, now a mapping) and its duplicate `entity` variable dropped
- Home view restructured in `ui-lovelace.yaml`: scene bar, room grid, petrol card, toolbar and all popups now nest under one vertical-stack
- Bedroom popup empty column replaced by a 40px gap card, with commented-out mobile-charge buttons staged; Office popup gap card commented out; Lounge popup empty column replaced by the subwoofer button
- Waste-day button card background now sets `background-color: var(--selected-color)`

### Removed
- Inert diagnostic nodes from the Lounge flow: two unwired state-check functions and three `Poll Shield Box` poll-state nodes left over from the soundbar investigation
- The two dead state-driven subwoofer nodes (the `media_player.soundbar` trigger and its power-check function), superseded by the scene-driven approach

## [2.7.0] - 2026-10-19

### Added
- `TV Bring-up` subflow in the Lounge flow: one parameterised bring-up (`tv_source` / `sound_mode` / `sound_volume` env vars) shared by the Movie and Wii scenes, with `tv_auto_on` set on entry and cleared after source select
- Xmas scene rows in the engine (plugs on/off) plus its goldenHour and 23:30 eztimers, added with `suspended: true` pending December
- Decision notes in `AGENTS.local.md`: Xmas standalone (excluded from mutual exclusion, none-on reset and midnight), `tv_auto_on` kept because the TV-polling guards halt on it, Shield poll re-added for ADB lag, scene→lights links wired deliberately, and the backup's generic subflow collection
- `node_red_backup_nodes.json` export for the Backup Nodes tab in the node-red-flows backup repo

### Changed
- Lounge tab rebuilt around a data-driven scene engine: one 6-scene trigger → `Scene Engine` function → per-scene dispatch switches, replacing 18 triggers and cascading state checks; green plug auto-scene, midnight 00:06 reset and per-user Spotify carried over unchanged
- Status text is now cleared only by the none-on check (live had 4 racing clear calls), always cleared on last-scene-off and at midnight; `unavailable`/`unknown` switch states are ignored instead of triggering teardown
- Fixed the none-on `ha-get-entities` list: `input_boolean.whatsapp_switch` (was `input_boolean.whatsapp`) and the stray space in ` input_boolean.reading_switch`
- Scene → Lights links wired: movie/music/chill → light 60%, wii → light 70%, chat → light 100%, Reset Room Lights → scene cascade, polling "Lights Low" pair → Wii? cascade; `Poll Shield Box` re-added for Shield ADB state lag
- `splitter.js` subflow collection made explicit and now logged per run (`subflows [Light On, Light Off (1), TV Bring-up]`); Backup Nodes tab mapped to stop the unmapped-tab warning; node-red-flows README table updated

### Removed
- Original Lounge scene section (superseded by the engine); the TV-polling section was carried over into the rebuilt tab

## [2.6.0] - 2026-10-15

### Added
- Vacuum alert button in `bottom_tools.yaml`: `mdi:air-filter` icon, shown only while `input_boolean.purifier_vacuum` is on, with a red badge dot; navigates to `#room_bedroom`

### Changed
- Printer and vacuum toolbar buttons unwrapped from `conditional` cards into direct button-card children, with show/hide moved to a templated `styles.card.display`. The conditional wrappers were being stretched to an equal share by the `horizontal-stack` (they had no `width` to trigger button-card's `flex: 0 0 auto` self-limit), leaving a gap between the two icons
- Both buttons gained `triggers_update` for the entity their `display` template reads, so they hide/show live rather than only on a dashboard reload
- Electric blanket popup icon background now uses `var(--bubble-icon-background-color)`

### Removed
- VACUUM ALERT overlay from the bedroom room card (`bedroom.yaml`) — the `vac` custom field and its styling, superseded by the toolbar button

## [2.5.0] - 2026-10-15

### Added
- Three `problem` binary sensors in `template.yaml`: `tech_storage_low` (any storage bar >= 90% used), `printer_ink_low` (any cartridge <= 10%), `battery_very_low` (any battery <= 10%)
- Red warning badge dots on the tech, battery and printer buttons in `bottom_tools.yaml`, driven by those sensors; battery button icon switched to `mdi:battery-low`

### Changed
- Plug entity updates: lounge pedestal fan now `switch.tuya_pink_2`; office fan now `switch.plug_purple_2`; office heated-throw and lounge heater cards commented out pending their new entities
- Tech popup renamed "Device Storage" and restructured into NVIDIA SHIELD / SYNOLOGY (DS216+II) / QNAP (TS-264) cards, each with its own icon and header
- Storage bars restyled: square 15px bars, 12-15px labels at full opacity, tighter inset shadow
- Battery popup restyled: square 15px bars, 14px name/state at full opacity; filter now hides only batteries above 99% (was 30%)
- Battery friendly names in `customize.yaml` no longer repeat the "Battery" suffix; added Office Temp/Humidity
- Printers popup heading -> "Ink Levels", icon hidden, header uses primary text colour
- Bedroom/office heat emoji now scale to 🔥🔥 / 🔥🔥🔥 at 30/33 °C
- Sizing tweaks: room card 152px, room button 41px, scene button 66px, separator label 15px; fan button icon logic corrected; blanket state labels bold

### Fixed
- Template sensors hardened against unavailable entities (Shield/TV source, soundbar/TV volume, plug power, Ryde temperature now `°C`); removed duplicated `shield_source`
- `tv_volume` now reads `media_player.lg_webos_smart_tv`
- Printer button condition uses `state_not: Unavailable` consistently; dropped invalid `device_class: volume` from `number_of_lights_on`

## [2.4.0] - 2026-10-06

### Added
- New `batteries` popup card (`#room_batteries`) holding the low-battery list moved out of the tech popup, opened by a new always-on battery button in `bottom_tools.yaml`
- New `printers` popup card (`#room_printers`) holding the HP Color LaserJet ink levels moved out of the tech popup, opened by a new printer button in `bottom_tools.yaml` conditional on `sensor.hp_color_laserjet_mfp_m277dw` being available
- Both new popups wired into `ui-lovelace.yaml`

### Changed
- Tech popup (`popup_cards/tech.yaml`) now contains only the Server Storage card

## [2.3.0] - 2026-09-22

### Added
- Electric blanket controls in bedroom popup: Dawn + Graham on/off switches with body/feet power level (0–6) and timer selects, conditional off/on cards
- Bedroom room card: four-zone animated SVG heat visualization (intensity-scaled glow, rings, expanding waves per zone), Dawn left / Graham right, accent background circle replacing bed icon
- Theme vars: electric-blanket-card-dawn/graham (dark + light), bubble-timer-color-on

### Changed
- room_card template: default `i` custom-field sizing for SVG room art
- bubble_base: softened on-state img_cell inset shadow
- Light theme card background and bubble on-icon tweak; dark theme timer colour

### Removed
- dashboards/home_cards/banner.yaml

## [2.2.1] - 2026-09-16

### Fixed
- Rewrote `dishwasher_start` script to pass options directly to `start_program` — options were not available when set separately via `set_program_option`

## [2.2.0] - 2026-09-05

### Added
- Dishwasher program sensors (name, description, icon) from Home Connect entity mappings
- Dishwasher state-sync template sensors for program, extra dry, hygiene plus, speed perfect
- `dishwasher_start` script for selecting program and options, then starting the dishwasher
- Kitchen popup card expanded with dishwasher controls, program selection, and status display
- New `bottom_tools.yaml` hamburger menu card with sidebar toggle and tech room navigation
- Decluttering templates for dishwasher control rows and status displays

### Changed
- Replaced `menu.yaml` with `bottom_tools.yaml` for bottom toolbar navigation
- Reformatted automations for consistent indentation and style
- Updated kitchen dashboard card with dishwasher integration
- Minor theme tweaks (dark and light)

### Removed
- `dashboards/home_cards/menu.yaml` (replaced by `bottom_tools.yaml`)

## [2.1.1] - 2026-08-17

### Removed
- Node-RED flow JSON files moved out of this repo into their own repository ([node-red-flows](https://github.com/littlestotty-labs/node-red-flows)) — this instance is primarily driven by Node-RED automation, and that repo now holds the flow files.

### Added 
- New dev environment in fedora/vscode to access ha and opencode via openChamber and ssh-remote extensions.
- Migration of opencode, hab, ha-mcp-server and zigporter from opencode addon to ssh addon
- inclusion of init-command symlinks via root so all migration survives updates and resets.

### Changed
- Minor tweak to Kitchen room to accomodate dishwasher status.

## [2.1.0] — 2026-08-06

### Added
- Waste collection card and `waste_day_button` template (`waste_collection_schedule`, Ryde NSW)
- Menu card for dashboard navigation
- Light and scene button templates (`light`, `scene`, `bubble_light`, `bubble_scene`)
- `custom-brand-icons` and Mushroom Better Sliders Lovelace resources

### Changed
- Screenshots replaced with PNG versions
- Light entity references renamed (lobby, stairs, office, lounge)

### Removed
- `home_cards_flat/` flat dashboard variant (11 files)
- `grahams_dash.yaml`, `room_card_flat.yaml`
- `popup_cards/weather.yaml`
- Stale `.bak` files (`automations.yaml.bak`, `ui-lovelace.yaml.bak`)

## [2.0.0] — 2026-06-12

### Added
- Decluttering storage bars for battery/usage tracking
- Light row grid template (`light_row_v2`) with motion sensor badge
- Landing motion combined binary sensor
- Slider gradient theme variables for light/dark modes

### Changed
- Room popups modularised into `dashboards/popup_cards/`
- Decluttering templates split into `dashboards/includes/`
- Theme input field colours for better light/dark contrast

### Removed
- Deprecated `light_row` bubble-card slider template

## [1.3.0] — 2026-06-06

### Added
- Tech popup with clearer storage readouts
- Node-RED dashboard changes
- OpenCode integration for AI-driven config management

### Fixed
- Theme input field styling (idle/hover/focus states)

## [1.2.0] — 2026-04-30

### Added
- OpenCode refactor tests and automation scripts
- Header documentation for all YAML files

### Changed
- Refactored dashboard configuration for AI tool compatibility

## [1.1.0] — 2026-03-22

### Added
- Room card refactor with standalone pop-up cards
- Split room cards and templates into sub-files
- Decluttering-card templates for reusable button rows

### Changed
- Migrated from inline bubble-card configs to decluttering templates
- Restructured `dashboards/` directory for modularity

## [1.0.0] — 2026-03-20

### Added
- Initial Home Assistant configuration
- Dashboard YAML mode with Lovelace resources
- Theme files (grahams-dark, grahams-light)
- Bubble Card pop-ups for room controls
- Room accent colour variables
- Light row slider with lock override
- Scene toggle buttons
- Weather chip
- Media player controls (Shield, LG TV, soundbar)
- NSW fuel price sensors
- Emby media player integration
- Input boolean helpers for automation flags
- License (MIT)
