---
layout: page
title: Integration
permalink: /integration/
---

The Pivot HA integration provisions all required entities for a Pivot device, handles button toggle and spoken announcements natively, and shows a one-time notification on first setup with links to import the optional timer blueprints.

> **Requires Home Assistant 2025.8.0 or later.** This is a hard requirement: the integration's options flow uses `OptionsFlowWithReload`, which does not exist before 2025.8.0, so on older releases Pivot fails while loading or configuring.

Install from the Marketplace (**Settings → Marketplace → Add from link**; HACS on Home Assistant before 2026.11) using [alistairmerritt/pivot-integration](https://github.com/alistairmerritt/pivot-integration). See [Getting started](/pivot/getting-started/#step-4-install-the-pivot-integration). For a full breakdown of what the integration does, what it reads, and what it writes, see the [Architecture](/pivot/architecture/) page.

---

## Entities

### Number entities

| Entity | Purpose |
| --- | --- |
| `number.{device_suffix}_bank_1_value` | Bank 1 value (0–100%) |
| `number.{device_suffix}_bank_2_value` | Bank 2 value (0–100%) |
| `number.{device_suffix}_bank_3_value` | Bank 3 value (0–100%) |
| `number.{device_suffix}_bank_4_value` | Bank 4 value (0–100%) |
| `number.{device_suffix}_active_bank` | Active bank (1–4) |

### Switch entities

| Entity | Purpose |
| --- | --- |
| `switch.{device_suffix}_control_mode` | Control Mode vs Normal (voice) Mode |
| `switch.{device_suffix}_show_control_value` | Keep gauge LEDs permanently visible in control mode |
| `switch.{device_suffix}_dim_when_idle` | Dim gauge LEDs to 50% after 2 s of inactivity (requires Show Control Value) |
| `switch.{device_suffix}_announcements` | System Announcements – enable/disable bank-change TTS announcements |
| `switch.{device_suffix}_mute_announcements` | Temporarily mute all spoken announcements (bank-change, value, triple-press, and timer) without changing other settings |
| `switch.{device_suffix}_bank_1_mirror_light` | Bank 1–mirror assigned RGB light colour |
| `switch.{device_suffix}_bank_2_mirror_light` | Bank 2–mirror assigned RGB light colour |
| `switch.{device_suffix}_bank_3_mirror_light` | Bank 3–mirror assigned RGB light colour |
| `switch.{device_suffix}_bank_4_mirror_light` | Bank 4–mirror assigned RGB light colour |
| `switch.{device_suffix}_bank_1_announce_value` | Bank 1–announce the entity value via TTS after the knob settles |
| `switch.{device_suffix}_bank_2_announce_value` | Bank 2–announce the entity value via TTS after the knob settles |
| `switch.{device_suffix}_bank_3_announce_value` | Bank 3–announce the entity value via TTS after the knob settles |
| `switch.{device_suffix}_bank_4_announce_value` | Bank 4–announce the entity value via TTS after the knob settles |

### Text entities

| Entity | Purpose |
| --- | --- |
| `text.{device_suffix}_bank_1_entity` | Entity assigned to Bank 1 |
| `text.{device_suffix}_bank_2_entity` | Entity assigned to Bank 2 |
| `text.{device_suffix}_bank_3_entity` | Entity assigned to Bank 3 |
| `text.{device_suffix}_bank_4_entity` | Entity assigned to Bank 4 |
| `text.{device_suffix}_tts_entity` | TTS service used by announcements and the Timer blueprint (diagnostic, written from integration settings) |
| `text.{device_suffix}_media_player_entity` | Speaker used by announcements and the Timer blueprint (diagnostic, written from integration settings) |

> **Bank assignments live in these text inputs.** The `bank_N_entity` text entities are the single source of truth for what each bank controls. The configure dialog (**Settings → Devices & Services → Pivot → Configure**) is a convenient editor for them – with an entity picker and the timer-bank selector – but editing the text inputs directly is fully supported and persists across restarts. That includes changing them **from automations**: for example, an automation can point a bank at different lights depending on the time of day. One caveat: the field validates the entity ID *format* but not that the entity exists, so a typo leaves the bank silently doing nothing – the configure dialog's picker avoids this.

> **Reserved value:** Setting a bank entity to `timer` (lowercase) marks that bank as a timer bank for use with the [Pivot Timer blueprint](/pivot/timer/). When the timer is idle, the knob sets the duration – turning it adjusts the countdown length and announces the selected time when the knob settles. While running, the LED gauge shows the remaining time as a live countdown managed by the blueprint. Any other value is treated as a Home Assistant entity ID.

> **TTS and media player entities** are written automatically from the values you configure in the integration settings (**Settings → Devices & Services → Pivot → your device → Configure**). The announcement logic and Timer blueprint read from these entities at runtime – you only need to set TTS and speaker once, in the configure dialog.

### Binary sensor entities

| Entity | Purpose |
| --- | --- |
| `binary_sensor.{device_suffix}_bank_1_passive` | On when Bank 1 entity is a scene, script, switch, input_boolean or open/close-only cover (knob disabled) |
| `binary_sensor.{device_suffix}_bank_2_passive` | On when Bank 2 entity is a scene, script, switch, input_boolean or open/close-only cover (knob disabled) |
| `binary_sensor.{device_suffix}_bank_3_passive` | On when Bank 3 entity is a scene, script, switch, input_boolean or open/close-only cover (knob disabled) |
| `binary_sensor.{device_suffix}_bank_4_passive` | On when Bank 4 entity is a scene, script, switch, input_boolean or open/close-only cover (knob disabled) |

### Colour entities

| Entity | Purpose |
| --- | --- |
| `light.{device_suffix}_bank_1_color_light` … `bank_4_color_light` | Colour picker for each bank – set the bank's ring colour from any light control |
| `text.{device_suffix}_bank_1_color` … `bank_4_color` | The colour each bank's ring currently shows, as `#RRGGBB` (the mirrored light colour when Mirror Light is on) |
| `text.{device_suffix}_bank_1_configured_color` … `bank_4_configured_color` | The bank's own chosen colour, used by the Bank Indicator when switching banks and restored when Mirror Light is turned off |

### Timer entities

These entities are provisioned per device. The duration, state and end entities are **disabled by default**: enable them in the HA entity registry if you want to use the [Pivot Timer](/pivot/timer/) feature. The two restore entities are enabled already.

| Entity | Purpose |
| --- | --- |
| `number.{device_suffix}_timer_duration` | Timer duration in minutes (1–60, default 25) |
| `select.{device_suffix}_timer_state` | Timer state – `idle`, `running`, `paused`, or `alerting` (alarm firing) |
| `text.{device_suffix}_timer_end` | Internal – stores the countdown end time while the timer is running |
| `text.{device_suffix}_timer_restore_show_value` | Internal – snapshots Show Control Value so it can be restored after the timer ends (used only if a bank is assigned). Categorised as diagnostic, so it appears in a separate section from the other timer entities on the device page |
| `text.{device_suffix}_timer_restore_dim` | Internal – snapshots Dim LEDs When Idle so it can be restored after the timer ends. Also diagnostic |

> **Do not rename Pivot entity IDs.** The firmware and integration use your `device_suffix` to build entity IDs at runtime. Renaming any of these entities in Home Assistant will break the connection between the firmware and the integration. If you need to label entities more clearly, change the entity's **Name** – not its **Entity ID**.

---

## Mirror light colour

Each bank has an optional **Mirror light colour** switch (`switch.{device_suffix}_bank_N_mirror_light`). When enabled for a bank that is assigned to an RGB light, the bank's LED ring colour will match the current colour of that light instead of the fixed default bank colour.

- **Mirror on, knob idle** – LED ring uses the light's current RGB colour, updating whenever the light changes.
- **Mirror on, knob turning (value change)** – the gauge arc shows the light's current colour as it updates the brightness or volume, just as at idle.
- **Mirror on, bank switching (press + turn)** – the Bank Indicator quadrant shows the bank's configured colour (Blue/Orange/Green/Purple or your custom colour from the picker), not the light colour, so you can tell which bank you are on even when all your lights are the same colour (e.g. white).
- **Mirror on, light off** – LED ring stays at the last mirrored colour until the light comes back on.
- **Mirror off** – LED ring shows the colour set in the bank's colour picker. If you haven't changed it, this will be the default bank colour (Blue, Orange, Green, or Purple).

This is a persistent per-bank setting, not a temporary effect. It only applies to RGB lights – if the assigned entity is not a compatible RGB light, the bank falls back to its default colour automatically.


---

## Dim LEDs when idle

When **Dim LEDs When Idle** is enabled, the control mode gauge dims to 50% brightness after 2 seconds of no interaction and returns to full brightness the moment you touch the device again.

- **Idle** means no knob turns, button presses, or bank switches for 2 seconds.
- **Waking** is instant – LEDs snap back to full brightness on the first interaction.
- **Fading** to dim is smooth – a 1.5 second transition so there is no sudden flicker.
- This is a **pure brightness modifier** – it does not change colours, values, or any other behaviour.

> **Requires Show Control Value to be on.** Dim when idle has no effect if the gauge is not permanently visible. Enable **Show Control Value** first, then enable **Dim LEDs When Idle**.

---

## Announcements

Pivot can speak the name of the active bank and the current value of a bank's entity via TTS. Announcements are configured directly in the integration – go to **Settings → Devices & Services → Pivot → your device → Configure**, select a text-to-speech service and speaker, and tick **Enable spoken announcements**.

Three announcement types are supported:

- **Bank change** – speaks the assigned entity's name whenever you switch banks (Control Mode only). Requires the **System Announcements** switch to be on.
- **Triple press** – re-announces the current bank's entity name. Works regardless of the System Announcements switch – only **Mute Announcements** silences it.
- **Value announcement** – speaks the entity's current value after the knob settles (~600 ms debounce). Each bank has a dedicated **Announce Value** switch (`switch.{device_suffix}_bank_N_announce_value`) – only banks with this switch on will announce.

Supported domains and what is spoken for value announcements:

| Domain | Announcement |
| --- | --- |
| `climate` | *"Temperature 22 degrees"* (reads `temperature` attribute) |
| `cover` | *"50 percent open"* (reads `current_position` attribute). Not announced for open/close-only covers such as garage doors, where the knob does nothing |
| `light` | *"Brightness 60 percent"* (knob value) |
| `media_player` | *"Volume 40 percent"* (knob value) |
| `fan` | *"Speed 60 percent"* (knob value) |
| `number` | *"Set to 25 watts"* (entity state + unit) |

Value announcements only fire when the knob is physically turned – changes made by external automations, dashboards, or voice commands are not announced.

> **Known issue: rapid value announcements can restart the Voice PE.** Turning the knob a lot on a bank with **Announce Value** on sends announcements back to back, and that can crash the Voice PE, which then restarts. Occasional announcements are fine, and banks without Announce Value aren't affected. This is a bug in the Voice PE's audio playback in ESPHome 2026.6 and later, not in Pivot: stock Voice PEs crash the same way with other spoken audio. It's tracked upstream in [home-assistant-voice-pe#613](https://github.com/esphome/home-assistant-voice-pe/issues/613). Until it's fixed, turn **Announce Value** off for banks you turn a lot – the LED ring still shows the value.

### Muting announcements

**Mute Announcements** (`switch.{device_suffix}_mute_announcements`) silences all TTS from announcements and the timer blueprint without changing any other setting. Useful for quiet hours or when the device is in a shared space.

---

## Supported entity domains

When an assigned entity is changed externally – by a voice command, another dashboard, an automation, or a physical switch – Pivot automatically syncs the new state back into the bank value. The LED gauge will update to reflect the change without any additional configuration.

| Domain | Knob (Control Mode) | Button press |
| --- | --- | --- |
| `light` | Brightness % | Toggle on/off |
| `media_player` | Volume (0–100%) | Play/pause |
| `fan` | Speed % | Toggle on/off |
| `climate` | Temperature (entity min – max) | Toggle on/off |
| `cover` (accepts a position – blinds, shutters) | Position % | Toggle open/close |
| `cover` (open/close only – most garage doors) | – | Toggle open/close |
| `input_number` / `number` | Value scaled to entity min – max | – |
| `switch` / `input_boolean` | – | Toggle |
| `scene` | – | Activate |
| `script` | – | Run |

> **Passive banks.** Switches, input_booleans, scenes, scripts and open/close-only covers are passive: there is no value for the knob to control, so the knob does nothing and the button does the work. Whether a cover is open/close-only is decided by whether it accepts a position (its `SET_POSITION` feature), not by whether it reports one.
>
> **Passive banks with an on/off state show it on the ring.** For a switch, input_boolean or open/close-only cover, the ring is a full circle in the bank colour when the entity is on or open, and off when it is off or closed. It updates live, however the entity changes. Scene and script banks have no state, so their LEDs stay off. The bank colour ring still appears briefly while pressing and turning to switch banks as normal. The status ring needs integration v0.0.90 and firmware v0.0.27; with older firmware, passive banks show no LEDs.

---

## Events

Pivot fires the following events on the HA event bus.

### `pivot_bank_changed`

Fired whenever the active bank changes.

| Field | Description |
| --- | --- |
| `suffix` | Device suffix |
| `bank` | New active bank (1–4) |
| `bank_entity` | Entity assigned to the new active bank (empty string if unassigned) |

---

### `pivot_knob_turn`

Fired whenever the knob is turned in Control Mode – except on passive banks (scenes, scripts, switches, input_booleans and open/close-only covers), where the knob does nothing, and on a timer bank, which fires `pivot_timer_duration_set` instead.

| Field | Description |
| --- | --- |
| `suffix` | Device suffix |
| `bank` | Active bank (1–4) |
| `bank_entity` | Entity assigned to the active bank |
| `value` | New value (0–100) |
| `delta` | Change since last turn (positive = clockwise) |

### `pivot_button_press`

Fired on every button press regardless of mode.

| Field | Description |
| --- | --- |
| `suffix` | Device suffix |
| `bank` | Active bank (1–4) |
| `bank_entity` | Entity assigned to the active bank |
| `press_type` | `single_press`, `double_press`, `triple_press`, or `long_press` (plus `easter_egg_press`, from the stock VPE easter egg) |
| `control_mode` | `true` if in Control Mode |

### `pivot_timer_duration_set`

Fired when the knob sets the timer duration on a timer bank while the timer is idle.

| Field | Description |
| --- | --- |
| `suffix` | Device suffix |
| `bank` | The timer bank (1–4) |
| `duration` | New duration in minutes |

### `pivot_timer_due`

Fired at the moment a running timer reaches its end time. The Pivot - Timer Control blueprint uses it to start the alarm on time. Not fired for a paused or cancelled timer.

| Field | Description |
| --- | --- |
| `suffix` | Device suffix |

> See [Custom Automations](/pivot/automations/) for examples using these events.

---

## Built-in press behaviours

| Press type | Built-in behaviour |
| --- | --- |
| `single_press` | In Control Mode: toggles or activates the active bank's assigned entity (requires entity assigned; handled natively by the integration). Outside Control Mode: starts the voice assistant (handled by firmware, no integration action) |
| `double_press` | Toggles Control Mode on/off |
| `triple_press` | Announces the active bank's assigned entity name via TTS (if announcements configured) |
| `long_press` | No built-in behaviour |

Automations triggered by these events always stack on top of built-in behaviour – they do not replace it. If you want a press that only runs your automation:

- Use `long_press` – no built-in behaviour regardless of entity assignment
- Leave the bank entity field empty and use `single_press` – with no entity assigned, Pivot has nothing to toggle

→ [Custom Automations](/pivot/automations/) – examples and patterns for building your own.

---

## Re-linking the device (Reconfigure)

Each Pivot entry is linked to one ESPHome device – the one it takes button presses from. If the VPE is added to Home Assistant again (re-adopted in ESPHome, reset, or first added by IP address and later by name), it becomes a new device and the entry stays linked to the old one: the knob keeps working, but button presses and triple-press announcements stop.

To re-link it (integration v0.0.91 and later), go to **Settings → Devices & Services → Pivot**, open the menu (⋮) on the entry, choose **Reconfigure**, and pick the device whose button is available – copies whose button is unavailable are marked. Only the link changes: the suffix, bank assignments and all settings are kept. The firmware on the device you pick must use the same `device_suffix`.

**Pivot warns you when this happens.** A notice appears in **Settings → Repairs** when the linked device or its button no longer exists, or when the device is clearly online – it just sent a knob turn or bank switch – but the button Pivot is listening to has been unavailable for over a minute. A VPE that is simply switched off never triggers it. The notice clears itself once the button can be heard again.

After re-linking, update anything that points at the old device's button entity directly: the **Button event entity** input of your Pivot Timer automation, and any automation of your own that triggers on that entity. Automations built on the `pivot_button_press` event keep working, because it is addressed by suffix.

Renaming the device in ESPHome does not need a re-link: Pivot looks up the device's current ESPHome name each time it pushes settings.
