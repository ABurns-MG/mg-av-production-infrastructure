# Main Sanctuary – Broadcast Sync

## Purpose

Document audio/video synchronization for the broadcast (livestream) output from the SE-3200 switcher.

## System Regime

**Audio was slower than video in the last empirical test (2025-01-15).** The historically measured Ableton plugin delay (181 ms) dominated that path. The 2026-12-06 export proves a 5 ms DM7 receiver value, but MG-AVL-Ableton's receive latency is absent. The current SE-3200 feed is direct analog from DM7 Omni 1/2, so BCast-Audio latency is not in the active path.

- The SE-3200 user delay control is currently 0 ms; the 2025 setting was 46 ms.
- Zero user delay does not identify the switcher's internal processing delay.
- Delay-control direction/polarity and the current A/V offset remain onsite measurements.

## Latency Provenance Model

| Component | Latency (ms) | Classification | Provenance |
|-----------|-------------|----------------|------------|
| Dante receive at MG-AVL-Ableton | Unknown | Unavailable in export | `dante-20261206.xml` has no MG-AVL-Ableton `<unicast_latency>` field; not zero |
| Ableton overall latency (I/O + buffers) | 10.7 | Historical measured runtime reading | Ableton status bar, 2025-01-15 |
| Ableton plugin chain | 181 | Historical measured runtime reading | Ableton track delay display, 2025-01-15 |
| Dante return received by DM7 | 5 | Configured value | `dante-20261206.xml`; DM7 receiver/device field, not an end-to-end measurement |
| DM7 internal processing | ~1 | Specification-derived estimate | Yamaha specification |
| SE-3200 internal processing | Unknown | Onsite measurement required | User delay control at 0 ms is not the internal latency |
| **Historical-components subtotal** | **≈197.7 ms + unknown** | Calculated partial model | Uses 2025 Ableton readings; excludes unknown MG-AVL-Ableton receive and SE-3200 internal delay |
| Video pipeline (Camera → SE-3200 PGM) | 150–160 | Estimated | Repository estimate; not directly measured here |
| **Current A/V difference** | Unknown | Onsite measurement required | 2025 historical result was audio late |

## Empirical Validation (VLC Method)

| Parameter | Value |
|-----------|-------|
| Test method | VLC sync test file playback through full chain |
| Audio offset observed | +150 ms late (audio behind video) |
| SE-3200 delay at time of test | 196 ms |
| Correct delay calculation | 196 − 150 = **46 ms** |

### Cross-validation

- Illustrative partial model: 2025 Ableton readings plus current DM7 fields yield ≈197.7 ms + unknown MG-AVL-Ableton receive latency; SE-3200 internal delay is additional and video remains a 150–160 ms estimate. Current runtime delay is unmeasured.
- Empirical test: **46 ms**
- The historical 2025 empirical result remains useful, but the current audio total cannot be completed from the snapshot and requires an onsite recheck.

## Active Compensation Setting

| Device | Parameter | Value | Status |
|--------|-----------|-------|--------|
| Datavideo SE-3200 | User Audio Delay control | **0 ms** | User confirmed 2026-12-06 |

The 42–50 ms range and 46 ms value are historical from the 2025 empirical test. The current user delay control is 0 ms, and 0 ms does not imply zero internal switcher processing delay.

## Sync Method

The last onsite test established 46 ms, but the current user-confirmed setting is 0 ms. Because MG-AVL-Ableton receive latency and internal SE-3200 delay/polarity remain unknown, the complete system must be revalidated rather than inferred from a partial calculation.

## Fine-Tuning Procedure

1. Feed a sharp transient (hand clap, slate click, or LED flash + tone)
2. Record the SE-3200 PGM output
3. In VLC or a DAW, zoom into waveform + video frame
4. Check alignment: audio spike vs. visual contact
5. Change the user delay by +5 ms and record whether audio moves earlier or later. This determines control polarity before making a final correction.
6. Apply the measured correction and repeat the transient test.

### Adjustment Scale

| Adjustment | Effect |
|------------|--------|
| ±5 ms | Sub-frame precision (imperceptible to most) |
| ±10–15 ms | Visible lip-sync change |
| 1 frame (60p) | 16.7 ms |
| 1 frame (30p) | 33 ms |

## Re-measurement Triggers

Any of these changes require re-measuring the system and documenting the resulting 0-or-other SE-3200 user delay:

| Change | Expected Effect |
|--------|----------------|
| Remove heavy plugin (e.g., lookahead limiter) | Audio-path change expected; remeasure polarity and value |
| Add lookahead plugin | Audio-path change expected; remeasure polarity and value |
| Change Ableton buffer size | Slight shift in either direction |
| Change sample rate | Recalculate all values |
| Swap/update hardware | Full re-measurement required |
| Firmware update on SE-3200 | Re-verify video pipeline latency |

## Signal Path (Broadcast Audio)

```
DM7 Broadcast Bus
    → Dante (MG-AVL-Ableton receive latency not exported)
        → MG-AVL-Ableton (Ableton Live)
            → I/O + Buffers (10.7 ms historical measurement)
            → Plugin Chain (181 ms historical measurement)
        → Dante Return received by DM7 (5 ms configured)
    → DM7 (~1 ms specification-derived estimate)
        → BROADCST matrix → Omni 1 (MT3) / Omni 2 (MT4)
        → Analog XLR → SE-3200 Audio Input
            → User Audio Delay control (0 ms current)
                [internal processing delay/polarity unknown]
            → PGM Output (sync not currently remeasured)

Parallel Broadcast Room monitoring path:
BROADCST matrix → DM7 Dante TX 63/64
    → AVIO-DAO2 MAC 00:1D:C1:54:69:92
    → Universal Audio Apollo Twin
    → XLR → Yamaha HS7 monitors
```

## Last Verified

2025-01-15

## Open Validation Item

The 2026-12-06 snapshot establishes 5 ms for DM7 but no MG-AVL-Ableton/DVS latency field. User confirmation establishes direct analog Omni 1/2 (MT3/MT4) routing and the SE-3200 user delay control at 0 ms. Re-measure the complete path onsite, determine internal switcher delay and control polarity, and then document the result.
