# Main Sanctuary – Broadcast Sync

## Purpose

Document audio/video synchronization for the broadcast (livestream) output from the SE-3200 switcher.

## System Regime

**Audio was slower than video in the last empirical test (2025-01-15).** The historically measured Ableton plugin delay (181 ms) dominated that path. The current 5 ms DM7 Dante configuration is incorporated into a calculation but has not replaced the onsite measurement.

- We cannot "advance" audio — only reduce added video delay
- The SE-3200 audio delay compensates by holding video to let audio catch up
- The delay value must be the **minimum** needed to align, not a zero-latency target

## Latency Provenance Model

| Component | Latency (ms) | Classification | Provenance |
|-----------|-------------|----------------|------------|
| Dante send (DM7 → MG-AVL-Ableton) | 5 | Configured value | `Dante-config-20260524.xml` + user confirmation; not a measured network hop |
| Ableton overall latency (I/O + buffers) | 10.7 | Historical measured runtime reading | Ableton status bar, 2025-01-15 |
| Ableton plugin chain | 181 | Historical measured runtime reading | Ableton track delay display, 2025-01-15 |
| Dante return (MG-AVL-Ableton → DM7) | 5 | Configured value | `Dante-config-20260524.xml` + user confirmation; not a measured network hop |
| DM7 internal processing | ~1 | Specification-derived estimate | Yamaha specification |
| **Total audio pipeline** | **≈203 ms** | Calculated | Sum of mixed-provenance components |
| Video pipeline (Camera → SE-3200 PGM) | 150–160 | Estimated | Repository estimate; not directly measured here |
| **Audio-video difference** | **≈40–50 ms** | Calculated | Audio arrives later |

## Empirical Validation (VLC Method)

| Parameter | Value |
|-----------|-------|
| Test method | VLC sync test file playback through full chain |
| Audio offset observed | +150 ms late (audio behind video) |
| SE-3200 delay at time of test | 196 ms |
| Correct delay calculation | 196 − 150 = **46 ms** |

### Cross-validation

- Current calculated model: audio − video ≈ 203 − 155 = **48 ms**
- Empirical test: **46 ms**
- The historical 2025 empirical result remains useful, but the current 5 ms model is approximately 2 ms higher and requires an onsite recheck.

## Active Compensation Setting

| Device | Parameter | Value | Status |
|--------|-----------|-------|--------|
| Datavideo SE-3200 | Audio Delay | **46 ms** | ✅ Active |

The 42–50 ms range and 46 ms active value are based on the 2025 empirical test and are not a substitute for current end-to-end measurement.

## Sync Method

The SE-3200's built-in audio delay holds the audio output to align with the video processing pipeline. The last onsite test established 46 ms; the current 5 ms Dante model calculates ≈203 ms, so the compensation value should be revalidated rather than changed from documentation alone.

## Fine-Tuning Procedure

1. Feed a sharp transient (hand clap, slate click, or LED flash + tone)
2. Record the SE-3200 PGM output
3. In VLC or a DAW, zoom into waveform + video frame
4. Check alignment: audio spike vs. visual contact
5. Adjust:
   - Audio still slightly late → **decrease** delay
   - Audio slightly early → **increase** delay

### Adjustment Scale

| Adjustment | Effect |
|------------|--------|
| ±5 ms | Sub-frame precision (imperceptible to most) |
| ±10–15 ms | Visible lip-sync change |
| 1 frame (60p) | 16.7 ms |
| 1 frame (30p) | 33 ms |

## Re-measurement Triggers

Any of these changes require re-measuring and potentially adjusting the 46 ms value:

| Change | Expected Effect |
|--------|----------------|
| Remove heavy plugin (e.g., lookahead limiter) | Audio becomes earlier → increase delay |
| Add lookahead plugin | Audio gets later → decrease delay |
| Change Ableton buffer size | Slight shift in either direction |
| Change sample rate | Recalculate all values |
| Swap/update hardware | Full re-measurement required |
| Firmware update on SE-3200 | Re-verify video pipeline latency |

## Signal Path (Broadcast Audio)

```
DM7 Broadcast Bus
    → Dante (5 ms configured DM7 path value)
        → MG-AVL-Ableton (Ableton Live)
            → I/O + Buffers (10.7 ms historical measurement)
            → Plugin Chain (181 ms historical measurement)
        → Dante Return (5 ms configured DM7 path value)
    → DM7 (~1 ms specification-derived estimate)
        → BROADCST matrix → DM7 TX 63-64
        → BCast-Audio AVIO, analog XLR → SE-3200 Audio Input
            → Audio Delay (46 ms last measured 2025-01-15)
            → PGM Output (synced with video)
```

## Last Verified

2025-01-15

## Open Validation Item

The 2026-05-24 Dante export and user confirmation establish 5 ms as the configured value for the represented DM7 path, not as a network-wide measured latency. Re-measure the complete audio/video path onsite before updating the 46 ms compensation baseline.
