# Main Sanctuary – Overview

## Purpose

Primary worship space with live IMAG and broadcast (livestream) feed. This is the mission-critical production environment.

## Priority Outputs

1. **Livestream** – Primary broadcast feed via SE-3200
2. **IMAG** – In-house magnification for congregation
3. **FOH Audio** – Live sound in room
4. **Recording** – Archive capture

## Signal Flow Summary

### Broadcast Audio Path

```
DM7 Broadcast Bus → Dante → Ableton (processing) → Dante → DM7 → SE-3200 → Stream
```

The 2026-12-06 Dante snapshot exposes 5 ms for DM7 receive, while MG-AVL-Ableton has no exported latency field. The user confirms the current SE-3200 path is DM7 Omni 1/2 analog XLR and its user delay control is 0 ms. Retaining the 2025 Ableton readings gives an illustrative ≈197.7 ms subtotal plus unknown DVS receive latency and unknown SE-3200 internal processing; this is not a current baseline or end-to-end result.

### Video Path

```
Cameras → SE-3200 → PGM Output → Encoder → Stream
```

Estimated video latency: ≈150–160 ms

### Sync Compensation

The 2025 test historically established 46 ms, but the current user delay control is 0 ms. Internal SE-3200 delay and control polarity are unknown, so onsite A/V revalidation remains open.

## Key Devices

| Device | Role | IP (Primary) | Notes |
|--------|------|-------------|-------|
| Yamaha DM7 | FOH + Broadcast mixing | 192.168.10.138 | 144 ch, Dante clock master |
| MG-AVL-Ableton (Mac Mini) | Ableton Live / Waves processing | 192.168.10.10 | 32 GB system; 181 ms historical runtime reading |
| Datavideo SE-3200 | Video switcher + stream output | 192.168.0.101 | User audio delay 0 ms; internal delay/polarity unmeasured |
| Panasonic AW-RP150 | PTZ camera controller | 192.168.0.9 | Controls 4 cameras via VISCA/IP |
| Obsidian Onyx NX4 | Lighting console | 10.0.250.49 | DMX-512, 20+ fixture types |
| KLANG-IEM | IEM processor | 10.10.20.232 (mgmt) | 12 musicians, Dante I/O |
| Yamaha Rio3224-D2 | Stage box | 192.168.10.149 | 32 in / 24 out, Dante |
| Yamaha Rio1608-D2 | Stage box | 192.168.10.238 | 16 in / 8 out, Dante |
| NovaStar | LED wall processor | 10.0.250.26 | IMAG display processing |
| ATEM 2M/E | LED wall super source | 10.0.250.87 | Blackmagic compositing |
| BCast-Audio (AVIO) | Broadcast Room monitoring | DHCP | MAC 00:1D:C1:54:69:92 → Apollo Twin → HS7; parallel to Omni/SE-3200 branch |
| BSS Soundweb London BLU-100 | Main PA + choir DSP | 10.0.250.98 | Current 2026 export: 80 Hz/~20 kHz L-R arrays, 30/80 Hz subs, 50 Hz/~20 kHz Butterworth monitors |
| Crown CDi 1000 | Foyer amplifier | — | 70V distributed |
| Biamp Tesira | Hallway DSP | — | Zone routing from SDI de-embed |
| Blackmagic 40×40 | SDI distribution | — | Program to hallways/rooms |

## Latency & Sync Summary

| Path | Latency | Notes |
|------|---------|-------|
| Broadcast audio chain | ≈197.7 ms + unknown (illustrative only) | Historical Ableton readings + configured DM7 receiver + estimated DM7 processing; excludes unknown DVS and SE-3200 internal delays |
| Video pipeline | ≈150–160 ms estimated | Camera → SE-3200 PGM; not a current direct measurement |
| SE-3200 user audio delay | 0 ms current | User-confirmed 2026-12-06; internal processing delay/polarity pending |
| Net sync error | <5 ms historically measured | 2025-01-15 cross-check; not a current remeasurement |

## Known Issues

- **Sync drift when changing plugin chain** – Any Ableton plugin change shifts broadcast audio latency. Must re-measure and update SE-3200 delay. See [Broadcast Sync](broadcast/sync.md).
- Plugin removal makes audio arrive earlier (increase delay)
- Plugin addition makes audio arrive later (decrease delay)

## Detailed Documentation

### Audio
- [Dante Routing](audio/dante-routing.md) — Network subscriptions
- [DM7 Channel Map](audio/dm7-channel-map.md) — Full 144-channel console map
- [DM7 Processing](audio/dm7-processing.md) — Per-channel EQ/dynamics
- [Output Zones](audio/output-zones.md) — Physical signal flow to rooms
- [Audio Routing](audio/routing.md)
- [Audio Latency](audio/latency.md)

### Broadcast
- [Broadcast Audio](broadcast/audio.md)
- [Broadcast Sync](broadcast/sync.md)

### Lighting
- [Console](lighting/console.md) — Onyx NX4 details
- [Patch](lighting/patch.md) — Fixture inventory and DMX
- [Scenes](lighting/scenes.md) — Cuelists and effects
- [Show Summary](lighting/onyx-show-summary.md) — Full show file extraction

### Video
- [Video Routing](video/routing.md) — Cameras to switcher
- [Camera Layout](video/camera-layout.md) — PTZ positions and IPs
- [Switcher Settings](video/switcher-settings.md) — SE-3200 config

### IMAG
- [IMAG Routing](imag/routing.md) — Switcher to LED wall
- [IMAG Delay Alignment](imag/delay-alignment.md) — Sync with live audio

### Diagrams
- [Dante Topology](../../diagrams/mermaid/dante-full-topology.md)
- [Broadcast Audio Flow](../../diagrams/mermaid/broadcast-audio-flow.md)

## Last Updated

2026-05-24
