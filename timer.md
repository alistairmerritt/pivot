---
layout: page
title: Timer
permalink: /timer/
---

Pivot includes a timer: a Pomodoro session, a cooking countdown, or a focus block. Set it with the dial, by voice or from a dashboard – they all control the same timer.

## On this page

- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Using the dial](#using-the-dial)
- [Voice](#voice)
- [Dashboard](#dashboard)
- [More than one timer](#more-than-one-timer)
- [Timer entities](#timer-entities)
- [Template sensors](#template-sensors)
- [Controlling the timer alarm](#controlling-the-timer-alarm)
- [Tips](#tips)

---

## How it works

Pivot's timer is the Voice PE's own Home Assistant timer. Since Home Assistant 2026.12, a Voice PE keeps its timers in a **Timers** entity on its device page. The Voice PE counts them down on the LED ring and rings when one finishes, and voice, dashboards and automations can all start, pause and cancel them.

Pivot adds the dial on top. One bank is your timer bank: turn the dial to choose how long, press to start. There's nothing else to install – no blueprints or automations.

- **Dial** – set the duration, then start, pause, resume and cancel with the button
- **LED ring** – counts the timer down second by second, whichever bank you're on
- **Alarm** – the built-in alarm sound and pulsing ring when time is up. Press the button or say *"stop"* to end it
- **Spoken feedback** – Pivot says the duration as you turn the dial, and confirms each press (needs a TTS service and speaker set in Pivot's **Configure** screen)
- **Voice** – Home Assistant's own timer commands, on any voice assistant
- **Dashboard** – the [Pivot dashboard cards](/pivot/dashboard/), or the `pivot.timer_toggle` and `pivot.timer_cancel` actions on any card

---

## Getting started

### Step 1. Assign a timer bank

1. Go to **Settings → Devices & Services → Pivot → your device → Configure**
2. Step through to the **Bank Entity Assignment** screen
3. Under **Timer bank**, choose the bank you want to use
4. Save

That's it. Turn the knob on that bank to set a duration, then press to start.

> You can also assign the bank directly by writing `timer` (lowercase) to `text.{device_suffix}_bank_N_entity` via Developer Tools – the Configure screen and the entity stay in sync.

### Step 2. Optional: spoken feedback

For Pivot to say the duration and confirm each press, set a **TTS entity** and **Media player** in Pivot's **Configure** screen. **Mute Announcements** turns it off without losing the settings.

### Step 3. Optional: jump to the timer bank

In the same **Configure** screen, **Switch to the timer bank when a timer starts** moves the dial to the timer bank whenever a timer starts – from the dial, by voice or from a dashboard. Off by default: the ring shows a running timer on any bank anyway.

---

## Using the dial

With Control Mode on and the timer bank selected:

| The timer is | Turn the dial | Press | Hold |
| --- | --- | --- | --- |
| **Not running** | Sets the time, 1–60 minutes. The ring fills to show it, and Pivot says it once you stop turning | Starts the timer | – |
| **Running** | Nothing | Pauses it and says how long is left | Cancels it |
| **Paused** | Nothing | Resumes it | Cancels it |
| **Ringing** | – | Stops the alarm | – |

A press stops a ringing alarm on any bank, in either mode, even with the [controls locked](/pivot/firmware/#locking-the-controls). Hold only cancels on the timer bank – on other banks it's left free for your own automations.

There's no need to wait for Pivot to finish speaking. A press during *"Press to start"* or *"Timer paused"* cuts it off and still starts, pauses or resumes the timer.

---

## Voice

Voice uses Home Assistant's own timer commands, so they work on any voice assistant in your home, not just the Pivot. On the Pivot, a timer started by voice is the same timer the dial controls: start it by voice and pause it with the button, or the other way round.

A few examples:

| To | Say |
| --- | --- |
| Start | *"set a timer for 10 minutes"*, *"set a 10 minute timer"*, *"start a 1 hour timer"*, *"set a 45 second timer"* |
| Pause or resume | *"pause the timer"*, *"resume the timer"* |
| Add time | *"add 5 minutes to the timer"* |
| Check | *"how much time is left on the timer"* |
| Cancel | *"cancel the timer"* |
| Stop the alarm | *"stop"* |

Voice timers can be any length, and can have a name (*"set a 10 minute pasta timer"*). The dial only sets whole minutes from 1 to 60.

---

## Dashboard

The easiest way is the [Pivot dashboard cards](/pivot/dashboard/): a bank set to `timer` shows the countdown, play/pause, cancel, the 15/30/45/60-minute presets and the Silent Timer switch, with nothing else to set up.

Home Assistant's own **timer list card** works too. Point it at the Voice PE's **Timers** entity to see every timer on the device, with add-time and cancel buttons.

To build your own controls, call Pivot's timer actions from any card. They press the timer bank the same way the physical button does: **`pivot.timer_toggle`** starts, pauses, resumes or stops the alarm, and **`pivot.timer_cancel`** cancels. Both switch the device to its timer bank first. `device` is your device suffix; `bank` is optional and defaults to the bank set to `timer`.

This example uses the `sensor.pivot_timer_remaining` template sensor to display the current timer state – see [Template sensors](#template-sensors) below for how to create it.

```yaml
type: tile
name: Timer
entity: sensor.pivot_timer_remaining
tap_action:
  action: perform-action
  perform_action: pivot.timer_toggle
  data:
    device: ha_voice_lounge
hold_action:
  action: perform-action
  perform_action: pivot.timer_cancel
  data:
    device: ha_voice_lounge
```

---

## More than one timer

Voice and dashboards can run several timers on the Voice PE at once. The ring shows whichever finishes first, and the button acts on that one: a press pauses it, a hold cancels it. When it finishes, the ring moves on to the next.

---

## Timer entities

| Entity | Purpose |
| --- | --- |
| `number.{device_suffix}_timer_duration` | The duration the dial sets, in minutes (`1–60`, default `25`). A timer started by voice or a dashboard updates it too |
| `select.{device_suffix}_timer_state` | `idle` / `running` / `paused` / `alerting`, for the timer the ring shows. Its `total_seconds` attribute is that timer's length |
| `text.{device_suffix}_timer_end` | When that timer ends (an ISO time) while it runs, `P{seconds}` left while it's paused, empty when idle |

Pivot keeps these up to date from the Voice PE's timers, for the dashboard cards and your own automations. Read them, but don't set the state or end yourself – Pivot writes over them.

## Template sensors

Pivot keeps `select.{device_suffix}_timer_state` and `text.{device_suffix}_timer_end` up to date, so you can turn them into template sensors for dashboards and automations. Add the following to your `configuration.yaml`, replacing `ha_voice_lounge` with your device suffix. Alternatively, create each one individually via **Settings → Helpers → Add Helper → Template**.

{% raw %}
```yaml
template:
  - sensor:

      # Remaining time – MM:SS while running, "Paused – MM:SS" while paused.
      - name: "Pivot Timer Remaining"
        icon: mdi:timer-outline
        state: >
          {% set device_suffix = 'ha_voice_lounge' %}
          {% set state = states('select.' ~ device_suffix ~ '_timer_state') %}
          {% set end_str = states('text.' ~ device_suffix ~ '_timer_end') %}
          {% if state == 'running' and end_str and not end_str.startswith('P') %}
            {% set secs = [(as_datetime(end_str) - now()).total_seconds(), 0] | max | int %}
            {% set h = secs // 3600 %}
            {% set m = (secs % 3600) // 60 %}
            {% set s = secs % 60 %}
            {{ '%d:%02d:%02d' | format(h, m, s) if h > 0 else '%d:%02d' | format(m, s) }}
          {% elif state == 'paused' and end_str and end_str.startswith('P') %}
            {% set secs = end_str | replace('P','') | int(0) %}
            {% set h = secs // 3600 %}
            {% set m = (secs % 3600) // 60 %}
            {% set s = secs % 60 %}
            Paused – {{ '%d:%02d:%02d' | format(h, m, s) if h > 0 else '%d:%02d' | format(m, s) }}
          {% elif state == 'alerting' %}
            Finished
          {% else %}
             – 
          {% endif %}

      # Finish time – wall-clock time the timer will end, e.g. "14:35".
      - name: "Pivot Timer Ends At"
        icon: mdi:clock-end
        state: >
          {% set device_suffix = 'ha_voice_lounge' %}
          {% set state = states('select.' ~ device_suffix ~ '_timer_state') %}
          {% set end_str = states('text.' ~ device_suffix ~ '_timer_end') %}
          {% if state == 'running' and end_str and not end_str.startswith('P') %}
            {{ as_datetime(end_str) | as_local | strftime('%H:%M') }}
          {% else %}
             – 
          {% endif %}

      # Seconds remaining – for automations and progress bars.
      - name: "Pivot Timer Seconds Remaining"
        icon: mdi:timer-sand
        unit_of_measurement: s
        state: >
          {% set device_suffix = 'ha_voice_lounge' %}
          {% set state = states('select.' ~ device_suffix ~ '_timer_state') %}
          {% set end_str = states('text.' ~ device_suffix ~ '_timer_end') %}
          {% if state == 'running' and end_str and not end_str.startswith('P') %}
            {{ [(as_datetime(end_str) - now()).total_seconds(), 0] | max | int }}
          {% elif state == 'paused' and end_str and end_str.startswith('P') %}
            {{ end_str | replace('P','') | int(0) }}
          {% else %}
            0
          {% endif %}
```
{% endraw %}

| Sensor | Running | Paused | Idle |
| --- | --- | --- | --- |
| **Pivot Timer Remaining** | `12:30` | `Paused–12:30` | ` – ` |
| **Pivot Timer Ends At** | `14:35` | ` – ` | ` – ` |
| **Pivot Timer Seconds Remaining** | `750` | `750` | `0` |

**Pivot Timer Seconds Remaining** is the most useful for automations – trigger something when it drops below 60, or feed it into a progress bar card on a dashboard.

---

## Controlling the timer alarm

Two switches on the Voice PE's device page control how timer alarms behave. They apply to every timer on the device, however it was started.

### Trigger the alarm manually

The **Timer Ringing** switch can be turned on to trigger the timer alarm at any time – playing the built-in alarm sound and LED animation, just as if a timer had finished. This is useful for testing the alarm, triggering it from a dashboard, or using it as part of a larger automation. Turning it off stops the alarm.

### Silent timers

The **Timer Silent Mode** switch suppresses the audible alarm while keeping the visual behaviour. When it's on, timers still finish normally – the LED ring pulses – but no sound is played.

This is useful for focus sessions, late-night use, or situations where visual feedback is enough.

---

## Tips

**Setting the duration** – Turn the knob on the timer bank while no timer is running. The gauge fills to show the selected proportion of the hour and Pivot says the time when the knob settles. You can also set `number.{device_suffix}_timer_duration` directly in HA at any time.

**Changing the time while it runs** – The knob does nothing while a timer is running or paused. Add time by voice (*"add 5 minutes to the timer"*) or from Home Assistant's timer list card, or hold to cancel and set a new time.

**Starting again straight away** – A press within 3 seconds of stopping an alarm or cancelling a timer is ignored, so the press that stops an alarm can't start a new timer by mistake.

**Paused auto-cancel** – A timer left paused for 15 minutes is cancelled automatically.

**Home Assistant restarts** – Home Assistant keeps its timers in memory, so a timer that's running when Home Assistant restarts is lost.

**Multiple devices** – Each Voice PE has its own timers and its own timer bank. Nothing needs setting up per device.
