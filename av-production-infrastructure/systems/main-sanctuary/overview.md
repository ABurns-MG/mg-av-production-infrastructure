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

Current calculated audio latency: ≈203 ms using the DM7 path's configured 5 ms Dante values, historical 10.7 ms/181 ms Ableton runtime readings, and an estimated ~1 ms DM7 component. This is not a newly measured end-to-end result.

### Video Path

```
Cameras → SE-3200 → PGM Output → Encoder → Stream
```

Estimated video latency: ≈150–160 ms

### Sync Compensation

The 2025 empirical test established a 46 ms SE-3200 audio delay. A current mixed-provenance calculation yields approximately 43–53 ms audio-later, depending on the 150–160 ms video estimate, so onsite A/V revalidation remains open.

## Key Devices

| Device | Role | IP (Primary) | Notes |
|--------|------|-------------|-------|
| Yamaha DM7 | FOH + Broadcast mixing | 192.168.10.138 | 144 ch, Dante clock master |
| MG-AVL-Ableton (Mac Mini) | Ableton Live / Waves processing | 192.168.10.10 | 32 GB system; 181 ms historical runtime reading |
| Datavideo SE-3200 | Video switcher + stream output | 192.168.0.101 | 46 ms audio delay applied |
| Panasonic AW-RP150 | PTZ camera controller | 192.168.0.9 | Controls 4 cameras via VISCA/IP |
| Obsidian Onyx NX4 | Lighting console | 10.0.250.49 | DMX-512, 20+ fixture types |
| KLANG-IEM | IEM processor | 10.10.20.232 (mgmt) | 12 musicians, Dante I/O |
| Yamaha Rio3224-D2 | Stage box | 192.168.10.149 | 32 in / 24 out, Dante |
| Yamaha Rio1608-D2 | Stage box | 192.168.10.238 | 16 in / 8 out, Dante |
| NovaStar | LED wall processor | 10.0.250.26 | IMAG display processing |
| ATEM 2M/E | LED wall super source | 10.0.250.87 | Blackmagic compositing |
| BCast-Audio (AVIO) | Broadcast DA converter | DHCP | Dante → analog → SE-3200 |
| BSS Soundweb London BLU-100 | Main PA + choir DSP | 10.0.250.98 | Analog crossover, EQ, dynamics, delay, and limiting |
| Crown CDi 1000 | Foyer amplifier | — | 70V distributed |
| Biamp Tesira | Hallway DSP | — | Zone routing from SDI de-embed |
| Blackmagic 40×40 | SDI distribution | — | Program to hallways/rooms |

## Latency & Sync Summary

| Path | Latency | Notes |
|------|---------|-------|
| Broadcast audio chain | ≈203 ms calculated | 5 ms configured DM7 Dante path values + historical Ableton readings + estimated DM7 value |
| Video pipeline | ≈150–160 ms estimated | Camera → SE-3200 PGM; not a current direct measurement |
| SE-3200 audio delay | 46 ms last measured | 2025-01-15 empirical setting; onsite revalidation pending |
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
