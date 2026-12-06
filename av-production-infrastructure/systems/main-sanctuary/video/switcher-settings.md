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
| Audio | BCast-Audio (AVIO-DAO2) | Analog | — | DM7 TX 63-64 (Broadcast L/R) |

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
| Audio Delay | **46 ms** | Last measured 2025-01-15 setting; current revalidation pending |
| Historical fine-tuning range | 42–50 ms | Use only as historical test context; verify with a fresh transient test |

The approximately 203 ms audio path is calculated from configured DM7-path Dante values, historical Ableton runtime readings, and an estimated DM7 component. The approximately 150–160 ms video path is estimated. The 46 ms delay is the last empirical setting from 2025-01-15; revalidate onsite before changing it.

**⚠️ If plugin chain changes in Ableton, this value must be re-measured.** See [Broadcast Sync](../broadcast/sync.md).

## Video Processing Latency

| Measurement | Value | Method | Date |
|-------------|-------|--------|------|
| Camera → PGM output | 150–160 ms | Estimated from repository model; not directly remeasured | 2025-01-15 model basis |

## Related Documents

- [Broadcast Sync](../broadcast/sync.md) – Full sync analysis
- [Audio Latency](../audio/latency.md) – Audio chain breakdown
