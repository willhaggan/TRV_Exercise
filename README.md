# TRV Exercise

Exercises TRVs (Thermostatic Radiator Valves) by opening and closing them to
prevent the valve mechanism from seizing. Dynamically reads the min/max
temperature limits from each climate entity, targets all or specific TRV
entities, and safely disables multiple heating sources during the sequence.

---

## Why

TRV valves that sit unmoved at the same position for months — typically over
summer — frequently seize. Running this script a few times a year drives each
valve fully open and then fully closed, keeping the mechanism free.

---

## Requirements

- Home Assistant 2022.9 or later (script `if/then` action support)
- TRVs exposed as `climate` entities

---

## Installation

### Option A — Import via the UI (recommended)

1. In Home Assistant go to **Settings → Automations & Scenes → Blueprints**.
2. Click **Import Blueprint**.
3. Paste the URL below and click **Preview**:
   ```
   https://github.com/willhaggan/TRV_Exercise/blob/main/blueprints/script/trv_exercise.yaml
   ```
4. Click **Import Blueprint**.

### Option B — Manual

1. Copy `blueprints/script/trv_exercise.yaml` into your Home Assistant
   `config/blueprints/script/trv_exercise/` directory.
2. Reload blueprints: **Developer Tools → YAML → Reload Scripts**.

---

## Configuration

Navigate to **Settings → Automations & Scenes → Scripts**, click
**Create Script**, and choose **Use Blueprint → TRV Exercise**.

| Input | Required | Default | Description |
|---|---|---|---|
| **TRV Entities** | No | *(all climate entities)* | Climate entities to exercise. Leave empty to target every climate entity. |
| **Heating Sources** | No | *(none)* | Switches / input\_booleans / climate entities representing boilers, heat pumps, etc. Their states are saved before the sequence and restored afterwards. |
| **Open Duration** | No | 30 s | Seconds to hold TRVs at their maximum temperature (fully open). |
| **Close Duration** | No | 30 s | Seconds to hold TRVs at their minimum temperature (fully closed). |
| **Restore Wait** | No | 10 s | Seconds to wait after restoring TRV setpoints before re-enabling heating, giving actuators time to physically move. |

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. Snapshot current TRV states (temperature + HVAC mode)        │
│ 2. Snapshot and turn OFF all configured heating sources         │
│ 3. Set every TRV → max_temp  (reads attribute dynamically)      │
│ 4. Wait <Open Duration>                                         │
│ 5. Set every TRV → min_temp  (reads attribute dynamically)      │
│ 6. Wait <Close Duration>                                        │
│ 7. Restore TRVs to their original states (via scene replay)     │
│ 8. Wait <Restore Wait>                                          │
│ 9. Restore heating sources to their original states             │
└─────────────────────────────────────────────────────────────────┘
```

Temperature limits (`min_temp` / `max_temp`) are read from each entity's
attributes at runtime, so the script works correctly even when different TRV
models have different ranges.

---

## Running the Script

**Manually:** Go to **Developer Tools → Services**, search for your script name
and click **Call Service**.

**On a schedule:** Create an automation that calls the script on a cron
trigger, for example once a month in spring and autumn:

```yaml
trigger:
  - platform: time
    at: "02:00:00"
condition:
  - condition: template
    # Run on the 1st of April and 1st of October
    value_template: >
      {{ now().day == 1 and now().month in [4, 10] }}
action:
  - service: script.<your_script_alias>
```

---

## Notes

- The script runs in `mode: single` — if triggered while already running, the
  second invocation is silently discarded.
- If a TRV entity does not expose `min_temp` / `max_temp` attributes the
  script falls back to **5 °C** and **30 °C** respectively.
- Scene snapshots are stored as `scene.trv_exercise_snapshot` and
  `scene.trv_exercise_heating_snapshot` and are overwritten on each run.
