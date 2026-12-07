# Main Sanctuary – Switcher Settings

> **Model:** Datavideo SE-3200  
> **IP:** 192.168.0.101 (VLAN 110) | **MAC:** 00:07:36:0a:85:c8  
> **Last Updated:** 2026-05-24

## Input Configuration

| Input # | Source | Format | IP | Notes |
|---------|--------|--------|-----|-------|
| 1 | Remote Stream Camera 1 | SDI | 192.168.0.12 | PTZ via AW-RP150 |
| 2 | Remote Stream Camera 2 | SDI | 192.168.0.13 | PTZ via AW-RP150 |
| 3 | Remote Stream Camera 3 | SDI | 192.168.0.14 | PTZ via AW-RP150 |
| 4 | Camera 4 (Booth) | SDI | 192.168.0.15 | PTZ via AW-RP150 |
| Audio | DM7 Omni 1/2 (MT3/MT4) | Analog XLR | — | Broadcast L/R directly to SE-3200 |

## Output Configuration

| Output # | Destination | Format | Notes |
|----------|-------------|--------|-------|
| PGM | Livestream encoder | SDI | Primary program output |
| PGM | NovaStar LED Wall | SDI/HDMI | IMAG feed (10.0.250.26) |
| AUX | Confidence monitors | SDI | Stage / green room |

## Key Settings

- Resolution: 1080p
- Frame Rate: 60p
- Genlock Source: (To be documented)

## Audio Delay Setting

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| User Audio Delay | **0 ms** | User-confirmed 2026-12-06 |
| Historical Audio Delay | 46 ms | Last measured 2025-01-15; not the current control setting |

The active feed is DM7 Omni 1/2 over analog XLR. The current Dante snapshot exposes 5 ms for DM7 receive but no MG-AVL-Ableton/DVS latency field. Retaining the historical 2025 Ableton readings produces an illustrative approximately 197.7 ms subtotal, not a current baseline; the 150–160 ms video path is also estimated. The user delay is 0 ms; measure current runtime delay, SE-3200 internal delay, and control polarity onsite.

**⚠️ If the plugin chain or switcher setting changes, remeasure the full path and delay polarity.** See [Broadcast Sync](../broadcast/sync.md).

## Video Processing Latency

| Measurement | Value | Method | Date |
|-------------|-------|--------|------|
| Camera → PGM output | 150–160 ms | Estimated from repository model; not directly remeasured | 2025-01-15 model basis |

## Related Documents

- [Broadcast Sync](../broadcast/sync.md) – Full sync analysis
- [Audio Latency](../audio/latency.md) – Audio chain breakdown
