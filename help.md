---
layout: page
title: Help
permalink: /help/
---

## On this page

**[FAQ](#faq)**
 –  [General](#general) · [Setup & Installation](#setup--installation) · [Behaviour & Controls](#behaviour--controls) · [Firmware & Updates](#firmware--updates) · [Advanced](#advanced) · [Timer](#timer)

**[Troubleshooting](#troubleshooting)**
 –  [Device & flashing](#device--flashing) · [Connection](#connection) · [Integration & entities](#integration--entities) · [Controls](#controls) · [Announcements & timer](#announcements--timer) · [File & config issues](#file--config-issues)

---

## FAQ

### General

**What is Pivot?**
Pivot is a firmware and Home Assistant integration that turns the Home Assistant Voice Preview Edition into a four-bank physical control dial.

Each bank represents a different control, allowing you to adjust or activate an assigned entity using a simple turn and press interaction.

---

**What is a "bank"?**
A bank is one of four control slots on the dial.

Each bank is assigned to a single entity, script, or scene, and you switch between them using press + turn.

---

**What can I control with Pivot?**
Pivot is designed to work with controllable Home Assistant entities.

Common examples include:
- Lights
- Media players
- Fans
- Covers
- Climate entities
- Input numbers
- Switches
- Scripts
- Scenes

It can also be extended further through automations.

---

**Does Pivot replace voice control?**
No. Pivot preserves the core voice functionality of the Voice Preview Edition, including wake word activation.

You can continue using voice as normal – Pivot simply adds a physical control layer alongside it.

---

**Does Pivot change how voice is triggered?**
Only while Control Mode is enabled. When Control Mode is on, single press toggles or activates the assigned entity instead of starting the voice assistant. When Control Mode is off (double press to toggle it), single press returns to starting the voice assistant exactly as it does in the stock firmware.

Wake word activation is always available regardless of Control Mode. If you want a manual voice trigger while staying in Control Mode, long press is left open for this purpose – see **How can I trigger voice from a button press in Control Mode?** in the [Advanced](#advanced) section.

---

**Can I switch between Pivot behaviour and the stock Voice Preview Edition behaviour?**
Yes. Double press toggles Pivot control mode on or off.

When control mode is enabled, the dial controls your assigned entities using Pivot's bank system. When control mode is disabled, the device behaves like a standard Voice Preview Edition again, including the default button actions (with the exception of double press).

This makes it easy to switch between Pivot and the stock experience at any time.

---

### Setup & Installation

**Do I need to flash custom firmware?**
Yes. Pivot requires flashing custom firmware to the Voice Preview Edition using ESPHome.

After the initial flash, updates can be installed wirelessly.

---

**Can I go back to the original firmware?**
Yes. You can re-flash the device with the stock Home Assistant firmware at any time.

---

**Do I need experience with ESPHome?**
No. The Getting Started guide walks through the process step-by-step.

---

**How do I point a Pivot device at a different VPE?**
Use **Reconfigure**. You need this when the VPE has been added to Home Assistant again – re-adopted in ESPHome, reset, or first added by IP address and later by name. That makes it a new device, and your Pivot entry stays linked to the old one, so the knob keeps working but the button stops.

1. Go to **Settings → Devices & Services → Pivot**.
2. Find your device's entry and open its menu (⋮).
3. Choose **Reconfigure**.
4. Pick the ESPHome device to use. Copies whose button can't be heard are marked **(unavailable)**, and other ESPHome devices are marked **(no button)** – choose the one with neither.
5. Submit. Pivot re-links the entry and reloads it.

**What is kept:** your device suffix, bank assignments, bank colours, every switch, and the Pivot device itself – including its area, any name you gave it, and automations that target the device.

**What to update afterwards:** any automation of your own that triggers on the *old* device's button entity directly. Automations using the `pivot_button_press` event need no change.

The firmware on the device you choose must use the same `device_suffix`, because Reconfigure does not change it – see [The device suffix mismatch](#the-device-suffix-mismatch--entities-have-wrong-ids). With firmware v0.0.38 or later, Reconfigure refuses a device built with a different suffix.

---

### Behaviour & Controls

**How do I use the dial?**
- Turn → adjust the active bank
- Press → activate or toggle
- Press + turn → switch banks

---

**How do I know which bank I'm on?**
The LED ring shows the active bank using its configured colour, and banks can optionally announce the assigned entity when you switch to them.

You can also triple press the button to have Pivot announce the current bank and its assigned entity.

---

**How do the LEDs work?**
Pivot uses the LED ring to communicate both identity and value:

- **Bank colour** → shows which bank is active
- **Value display** → shows the current value of adjustable entities
- **RGB lights** → reflect the light's colour
- **Non-RGB entities** → use the bank colour as the value indicator
- **Switches and garage doors** → a full ring when on or open, off when off or closed
- **Scenes and scripts** → briefly show the bank colour, then turn off

Each bank's colour can be customised from within Home Assistant, so you can choose colours that make sense for your setup.

---

**Why do the LEDs turn off on some banks?**
If a bank is assigned to a scene or script, there is no value or state to display, so the LED ring briefly shows the bank colour when selected, then turns off.

Switches, input_booleans and open/close-only covers (such as most garage doors) are different: the ring shows their state – a full circle in the bank colour when on or open, and off when off or closed. So on those banks, a dark ring means the entity is off or closed.

---

**What does "mirror light colour" mean?**
When enabled, the LED ring will match the colour of the assigned light.

When disabled, the LEDs use the bank's configured colour instead.

---

### Firmware & Updates

**How do I update the firmware?**
In Home Assistant:
- Go to **ESPHome Device Builder**
- Select your device
- Click **Install → Wirelessly**

---

**What's the difference between firmware and the integration?**
- **Firmware** controls the physical behaviour (dial input, LEDs, bank switching)
- **Integration** controls how Pivot interacts with Home Assistant (entities, automations, timers)

---

### Advanced

**How can I trigger voice from a button press in Control Mode?**
Long press is intentionally left open – outside the timer bank (where it cancels the timer), it is the one press type Pivot does not consume natively, so you can wire it up however you like.

A common use is starting a voice conversation on the device without speaking a wake word. To do this, create a Home Assistant automation using the example below, substituting your own device entity IDs.

> **Note:** There is a short pause between the long press and the microphone opening. This is because `assist_satellite.start_conversation` requires a `start_message` – the device speaks it before it starts listening. Even a very short message adds a small TTS round-trip delay. If you leave `start_message` blank, HA will reject the service call. The delay is typically less than a second but is noticeable.

```yaml
alias: Pivot – Long Press Start Conversation
description: Long press on any Pivot device starts a voice conversation on that device.
mode: parallel
max: 10

trigger:
  - platform: state
    entity_id:
      - event.your_device_button_press
      # add one line per device

condition:
  # A real press changes the state (the time of the press). The same state
  # with new attributes is the entity being renamed, not a press.
  - condition: template
    value_template: >-
      {{ trigger.from_state is not none
         and trigger.from_state.state not in ('unavailable', 'unknown')
         and trigger.from_state.state != trigger.to_state.state
         and trigger.to_state.attributes.event_type == 'long_press' }}

variables:
  satellite_map:
    event.your_device_button_press: assist_satellite.your_device_assist_satellite
    # keep this in sync with the trigger list above
  satellite: "{{ satellite_map[trigger.entity_id] }}"

action:
  - service: assist_satellite.start_conversation
    target:
      entity_id: "{{ satellite }}"
    data:
      start_message: " "
```

The trigger uses a plain state change (not filtered by `attribute`/`to`) because ESPHome event entities update their timestamp on every press – if you filter by `to: long_press`, the trigger only fires the first time and ignores all subsequent long presses. A plain state trigger also fires when the entity is renamed or the Voice PE reconnects, so the condition only lets a new press through.

> **Tip:** If you use the timer, a long press on the timer bank already cancels a running or paused timer, and this automation would run as well. To avoid that, add a condition so it only runs when the timer bank isn't the active bank.

---

**Can I use multiple Pivot VPE devices?**
Yes. Give each one its own `device_suffix` in its firmware YAML and add each to the Pivot integration as a separate device; they then run independently. Two dials built with the same suffix would drive and show one set of entities – with firmware v0.0.38 or later, Pivot raises a notice in **Settings → Repairs** if that happens.

---

**Can I rename my VPE?**
Mostly, yes – it depends on what you rename:

- **The device's name in Home Assistant** (the name shown on its device page) – always safe.
- **The device's name in ESPHome** (`device_name` in your YAML) – safe. Pivot picks up the new name by itself.
- **Removing the VPE and adding it to Home Assistant again** – this makes it a new device, and the Pivot entry stays linked to the old one: the knob keeps working but the button doesn't. Use **Reconfigure** on the Pivot entry to re-link it – see [How do I point a Pivot device at a different VPE?](#setup--installation) in the FAQ.
- **Pivot's entity IDs** – never rename these. The firmware finds them by your `device_suffix`, so a renamed entity ID breaks the connection. Change an entity's **Name** instead if you want a clearer label.

---

**Does Pivot work without internet?**
Yes. Pivot runs entirely locally within Home Assistant and ESPHome.

---

**What happens if Home Assistant restarts?**
Pivot restores its state and continues working once Home Assistant is available again.

---

### Timer

**Can I use Pivot as a timer?**
Yes. A bank can be assigned to a timer, allowing you to:
- Set duration with the dial
- Start/pause with a press
- Receive alerts when the timer finishes

See the [Timer](/pivot/timer/) page for setup instructions.

---

**Is the timer built-in?**
Yes. It's the Voice PE's own Home Assistant timer, so voice and dashboards share it with the dial. All it needs is a bank set as the timer bank – see the [Timer](/pivot/timer/) page.

---

## Troubleshooting

If you get stuck, or want to report a bug, download the integration's diagnostics first: **Settings → Devices & Services → Pivot → ⋮ → Download diagnostics**. The file has the device link, the firmware version your VPE reports and the state of every Pivot entity, which covers most of what's needed to work out what's going on. It doesn't include any passwords or keys, so it's fine to attach to a [GitHub issue](https://github.com/alistairmerritt/pivot-integration/issues).

### Device & flashing

### The device won't appear when connected via USB for flashing

First make sure you are using a good quality USB cable – some cables are charge-only and do not support data transfer. Try a different cable if you have one.

> **Tip:** There is a small switch inside the VPE case labelled **USB SELECT** with two positions: **ESP32** and **XU316**. It should be in the **ESP32** position by default. If your device is still not being detected, open the case and check this switch. Follow [Step 1 of the Nabu Casa disassembly guide](https://support.nabucasa.com/hc/en-us/articles/25938306296605-Disassembling-the-enclosure-of-Home-Assistant-Voice-Preview-Edition) to access it – you do not need to go further than Step 1 unless you have a custom case.

---

### Something went wrong with the firmware – how do I recover?

You can always restore the original stock Home Assistant Voice PE firmware by visiting [esphome.github.io/home-assistant-voice-pe](https://esphome.github.io/home-assistant-voice-pe/) in your browser and following the on-screen instructions. No tools or ESPHome installation required.

---

### ESPHome build fails with "'.' is an invalid character for names"

This happens when the `device_name` substitution in your device YAML includes the `.yaml` file extension. ESPHome device names cannot contain dots.

Open your device YAML in ESPHome and find the `substitutions:` block. The `device_name` value should be the name only – no extension, lowercase, using hyphens or underscores:

```yaml
substitutions:
  device_name: ha-voice-kitchen        # ✓ correct
  device_name: ha-voice-kitchen.yaml   # ✗ causes this error
```

Remove the `.yaml` suffix, save, and retry the build.

---

### Wireless install stops with "the device did not offer encryption"

The full message starts *"An OTA encryption key is configured but the device did not offer encryption; refusing to send the image in plaintext"*. Every wireless update to Pivot firmware must be encrypted with the device's `api_encryption_key`, and the firmware already on this device is too old to accept one: it was built with ESPHome older than 2026.9.0.

Install over USB this once instead – see [Flashing](/pivot/firmware/#flashing). Wireless installs work from then on.

### ESPHome build fails with "Invalid key format"

The `api_encryption_key` is missing, still the placeholder from the template, or not a valid key. It protects both the connection to Home Assistant and wireless updates, so Pivot will not build without one. Use the key ESPHome showed when you took control of the device, or generate one at [esphome.io](https://esphome.io/components/api.html#configuration-variables).

---

### Connection

### My VPE just has revolving blue lights after installing the firmware

The revolving blue light pattern means the device is trying to connect but hasn't succeeded yet. There are two likely causes:

**Encryption key mismatch** – check **Settings → Notifications** in Home Assistant. If there is an alert asking you to reconfigure a device, open it and enter the `api_encryption_key` from your firmware YAML's substitutions block.

**WiFi credentials issue** – if there is no notification in Home Assistant, the device may not be reaching your network at all. Open your firmware YAML in ESPHome and double-check that your `wifi_ssid` and `wifi_password` are correct, then reflash.

---

### The device won't connect to Home Assistant after flashing

After flashing the Pivot firmware for the first time, **fully power cycle your VPE** – disconnect it from power completely, wait a few seconds, then reconnect. A simple restart is not always enough. The device should then reconnect and appear in Home Assistant automatically.

---

### My VPE doesn't appear in the ESPHome application

If your device isn't showing up in ESPHome, you may need to take control of it first. Follow the [ESPHome getting started guide](https://esphome.io/guides/getting_started_hassio/) which walks through adding a device to the ESPHome application.

---

### Home Assistant asks for an encryption key

When Home Assistant asks for an encryption key, open your firmware YAML file and copy the `api_encryption_key` value from the substitutions block – paste that directly into the box Home Assistant is showing you.

---

### The device suffix mismatch – entities have wrong IDs

The `device_suffix` in your firmware YAML must match exactly what you entered in the integration setup. If they don't match, the firmware and integration will use mismatched entity IDs and won't communicate.

**How it shows up:** the button still works – a press toggles the assigned entity – but turning the knob does nothing, and settings you change on the Pivot device page don't reach the device. The knob and settings find Pivot's entities by suffix, while button presses are matched to the device itself, which is why one works without the other. (The opposite – knob works, button doesn't – has a different cause: see [The button press does nothing](#the-button-press-does-nothing).)

To check: go to **Settings → Devices & Services → Pivot → your device** and look at the entity IDs. They should all start with your `device_suffix`. If they don't match what the firmware expects, the easiest fix is to remove and re-add the Pivot integration using the correct suffix.

With firmware v0.0.38 or later you don't need to check by hand: the firmware reports its suffix (the **Pivot device suffix** sensor on the Voice PE's device page), and Pivot raises an error in **Settings → Repairs** while it differs from the entry's, or while two Voice PEs report the same one. When you add the device, Pivot fills in the firmware's suffix for you.

---

### Integration & entities

### Pivot says the firmware is too old or not Pivot firmware

**Settings → Repairs** shows *"… needs newer Pivot firmware"* while the Voice PE linked to a Pivot entry reports firmware the integration can't work with properly:

- **Pivot firmware older than the integration needs** – the notice names the version it found and the minimum. Open **ESPHome Device Builder**, select the device and choose **Install**. Its device YAML should say `ref: stable` under `packages:`.
- **Stock Voice PE firmware** (*"Nabu Casa Home Assistant Voice PE firmware …"*) – Pivot firmware isn't installed on this Voice PE yet. Follow [Getting Started](/pivot/getting-started/#step-3-flash-the-pivot-firmware).
- **Firmware that does not report a Pivot version** – Pivot firmware before v0.0.30, or other ESPHome firmware. Install the current Pivot firmware.

The notice clears itself when the device reconnects reporting a supported version. If an install is interrupted, the Voice PE keeps running the firmware it had, so the notice stays until an install completes.

---

### The integration says "Invalid handler specified" when I try to add it

This usually means HA has loaded stale cached files. Fix it from the UI:

1. Go to **Settings → System → Restart** and do a full restart (not just a quick reload)
2. Try adding the integration again

If it still fails after a full restart, the cache may need to be cleared manually via SSH:
```bash
rm -rf /config/custom_components/pivot/__pycache__
```
Then restart Home Assistant again.

---

### Nothing happens after installing everything

Start here before anything else:

1. Go to **Settings → Devices & Services → ESPHome → your VPE → ⚙️ Configure** and confirm **Allow the device to perform Home Assistant actions** is ticked. Without this, the firmware cannot report knob turns, bank switches or Control Mode changes to Pivot's entities, so nothing reaches the entities you assigned.
2. Go to **Settings → Devices & Services → Pivot → your device → Configure** and confirm at least one bank has an entity assigned.
3. Make sure you are in **Control Mode** – double press the button to toggle it on. The LED ring should change to show the active bank colour.

---

### Controls

### The knob turns but nothing happens

Work through these in order:

1. **Check the controls aren't locked** – on the Voice PE's device page, **Disable physical controls** must be off. See [Locking the controls](/pivot/firmware/#locking-the-controls).
2. **Check bank assignment** – go to **Settings → Devices & Services → Pivot → your device → Configure** and confirm the active bank has an entity assigned.
3. **Check the entity domain** – the entity must be a supported type: light, fan, media player, climate, number, input_number, or a cover that accepts a position. Scenes, scripts, switches, open/close-only covers such as most garage doors, and thermostats that only take a low/high range are passive (knob does nothing, button only).
4. **Check Control Mode is on** – go to **Settings → Devices & Services → Pivot → your device** and check that the **Control Mode** switch is on. You can also toggle it with a double press on the button.
5. **If the button works but the knob doesn't** – the `device_suffix` in your firmware YAML probably doesn't match the integration. See [The device suffix mismatch](#the-device-suffix-mismatch--entities-have-wrong-ids).

---

### The button press does nothing

1. **Check the controls aren't locked** – on the Voice PE's device page, **Disable physical controls** must be off. See [Locking the controls](/pivot/firmware/#locking-the-controls).
2. **Check bank assignment** – go to **Settings → Devices & Services → Pivot → your device → Configure** and confirm the active bank has an entity assigned.
3. **Check Control Mode is on** – the button only toggles entities in Control Mode. Double press to toggle it on.
4. **If the knob works but the button doesn't** – the Pivot entry is probably linked to an old copy of your VPE. This happens when the VPE is added to Home Assistant again: re-adopting it in ESPHome, re-adding it after a reset, or first adding it by IP address and later by name. The knob keeps working because it finds Pivot's entities by suffix, but button presses are matched to the specific device the Pivot entry was set up with – and that device no longer exists. Triple-press announcements go quiet for the same reason. Home Assistant tells you: a notice appears in **Settings → Repairs** saying Pivot can't hear the button.

   **To check:** go to **Settings → Devices & Services → ESPHome**. If your VPE appears twice, the copy whose entities are all unavailable is the old one. You can also open **Developer Tools → States**, find your VPE's `event.…_button_press` entity and press the button: if its time updates but nothing toggles, this is the cause.

   **To fix:** re-link the entry with **Reconfigure** – see [How do I point a Pivot device at a different VPE?](#setup--installation) in the FAQ for the steps and for what to update afterwards.

   If you're sure the unavailable copy is old, delete it from ESPHome first so it can't be picked by mistake.

---

### Announcements & timer

### Announcements are not working

1. Go to **Settings → Devices & Services → Pivot → your device** and check that the **Announcements** switch is on.
2. Go to **Configure** on the integration and confirm a text-to-speech service and speaker are selected, and that **Enable spoken announcements** is ticked.
3. Test your TTS service independently – go to **Developer Tools → Actions**, find `tts.speak`, select your TTS entity and media player, and send a test message. If this doesn't work, the issue is with your TTS setup rather than Pivot.

---

### The Voice PE restarts after I turn the knob a lot

If the bank has **Announce Value** on, this is a known Voice PE bug, not a Pivot one. Every time the knob settles, Pivot announces the value, and many announcements in a row can crash the Voice PE's audio playback in ESPHome 2026.6 and later. The device drops offline for a few seconds and comes back. Its ESPHome logs show a crash just before, such as `LoadProhibited` or `IllegalInstruction`.

Turn **Announce Value** off for banks you turn a lot. The LED ring still shows the value, and the other announcements are unaffected. The bug is tracked upstream in [home-assistant-voice-pe#613](https://github.com/esphome/home-assistant-voice-pe/issues/613); once ESPHome fixes it, updating the firmware is all you need.

---

### The dial doesn't start the timer

1. Check Control Mode is on and the timer bank is the active bank – presses on other banks, or outside Control Mode, don't touch the timer.
2. Check the bank is set to `timer` (**Configure → Bank Entity Assignment → Timer bank**).
3. Check your Voice PE has a **Timers** entity on its device page (**Settings → Devices & Services → ESPHome → your VPE**). It comes with Home Assistant 2026.12.
4. Look in **Settings → Repairs**. If Pivot says to remove old Pivot timer automations, delete them – Pivot leaves the timer alone while they're switched on.
5. A press within 3 seconds of stopping an alarm or cancelling a timer is ignored on purpose. Wait a moment and press again.

### Pivot doesn't say anything when I use the timer

Pivot's spoken feedback needs a **TTS entity** and **Media player** set in **Configure**, and **Mute Announcements** off. Timers started by voice are confirmed by Assist itself, not by Pivot.

---

### File & config issues

### The `device_suffix` field is greyed out or pre-filled with the wrong value

With firmware v0.0.38 or later, the config flow fills in the suffix the firmware reports, and refuses a different one. With older firmware it guesses from the ESPHome device name: if that doesn't match your firmware's actual suffix, clear the field and type the suffix manually – it must match the `device_suffix` substitution in your ESPHome YAML exactly.

---

## Diagnostic flowchart

Use this to quickly narrow down where a problem is.

```
Is the VPE showing a revolving blue LED pattern?
├── Yes → Connection problem
│   ├── Check HA for a notification asking for an encryption key
│   │   └── Yes → Enter the api_encryption_key from your firmware YAML
│   └── No notification → WiFi credentials issue
│       └── Check wifi_ssid / wifi_password in your ESPHome YAML and reflash
│
└── No (solid or pulsing colour, or off)
    │
    Is the VPE showing the active bank colour on the LED ring?
    ├── No → Control Mode is off
    │   └── Double press the button to enable Control Mode
    │
    └── Yes → Control Mode is on
        │
        Does turning the knob change the entity value?
        ├── No
        │   ├── Check bank has an entity assigned (Settings → Pivot → Configure)
        │   ├── Check the entity type is supported (light, fan, media player, climate, positionable cover, number, input_number)
        │   ├── Check "Allow device to perform HA actions" is enabled in ESPHome integration
        │   └── Button still works? → device_suffix mismatch (see Connection)
        │
        └── Yes – knob works
            │
            Does pressing the button toggle the entity?
            ├── No
            │   └── Pivot entry linked to an old copy of the VPE (see "The button press does nothing", step 4)
            │
            └── Yes – everything is working
```
