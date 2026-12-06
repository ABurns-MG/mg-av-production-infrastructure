# Main Sanctuary – Audio Routing

## Overview

All audio signal paths for the Main Sanctuary including Dante network audio, analog connections, and processing inserts.

## Dante Routing

### Summary

User confirmation establishes the current 24-channel insert topology: Yamaha DM7 Outboard plugin outputs go over Dante into MG-AVL-Ableton, and Ableton monitoring outputs return over those Dante ports into Yamaha DM7 Outboard plugin inputs. The DM7 controls the Rio head amps and routes the same source channels through this loop; Ableton does not receive the stage boxes directly. The saved Ableton files expose its external-port assignments, while the 2026-05-24 Dante export confirms 27 active Ableton return channels. Exact per-channel DM7 Outboard routing is not recoverable from the export. Full current return mappings are in [Dante Routing](dante-routing.md).

### DM7 → Ableton (Current 24-channel Outboard plugin path)

| Category | Channels | Signals |
|----------|----------|---------|
| Drums | RX 1-5 | Kick, Snare, Rack 1, Rack 2, Floor Tom |
| Keys | RX 6-7, 13-14 | Keys 2 L/R, Keys L/R |
| Instruments | RX 9, 11-12, 15 | Bass, EG 1, EG 2, Acoustic |
| Vocals | RX 16-20 | FL1, FL2, FL3, FL4, FL5 |
| Speech | RX 21-22 | MC1, Pastor |
| Ambient | RX 23-24 | Crowd 1, Crowd 2 |
| Utility | RX 8 | Click |

### Ableton → DM7 (27 active channels in the 2026-05-24 Dante export)

| Category | Channels | Signals |
|----------|----------|---------|
| Drums | TX 1-6, 42 | Kick, snare, toms L/R, overheads L/R, hi-hat |
| Instruments | TX 7-8, 21-22 | Bass, acoustic, keys L/R |
| Vocals | TX 9-15, 23 | FL1-7 and processed pastor vocal |
| FX | TX 19-20 | Vocal harmonics and reverb |
| Ambient/Choir | TX 29-32 | Choir L/R and crowd L/R |
| Broadcast | TX 47-48 | Broad L/R processed |

### Broadcast Audio Path

| Channel | Source | Destination | Notes |
|---------|--------|-------------|-------|
| 24 Outboard plugin sends | DM7 Outboard plugin outputs | MG-AVL-Ableton | Current topology confirmed by user; saved Ableton port labels below |
| Active processed/monitoring returns (27 subscriptions) | MG-AVL-Ableton | DM7 Outboard plugin inputs / return inputs | Dante return mappings confirmed by 2026-05-24 export |
| Broadcast Bus | DM7 | SE-3200 Audio Input | Final broadcast feed |

### FOH Audio Path

| Channel | Source | Destination | Notes |
|---------|--------|-------------|-------|
| ST A L/R | DM7 TX 135-136 → Rio3224 RX 1-2 | Rio3224 analog outputs 1-2 → BLU-100 Card A | Main L/R, combiner, L/C/R arrays, and subs |

### Monitor Audio Path

| Channel | Source | Destination | Notes |
|---------|--------|-------------|-------|
| Mon A / Mon B | DM7 TX 143-144 → Rio3224 RX 3-4 | Rio3224 analog outputs 3-4 → BLU-100 Card A → Card E | Independent Alto TX410 choir monitors |

## Analog Routing

| Channel | Source | Destination | Notes |
|---------|--------|-------------|-------|
| Main L/R | Rio3224 analog XLR outputs 1-2 | BLU-100 Card A inputs 1-2 | BLU-100 Main Left / Main Right |
| Choir Mon A/B | Rio3224 analog XLR outputs 3-4 | BLU-100 Card A inputs 3-4 | Independent Mon. A / Mon. B chains |

## Insert Points

### Broadcast Insert Chain

Selected vocals/instruments are sent to Ableton Live for plugin processing and return to the DM7. The broadcast path separately uses pre-broadcast L/R sends, mixes Ableton's processed broadcast L/R returns into the DM7, and sends the post-broadcast bus to the SE-3200:

```
DM7 selected channels / pre-broadcast L-R
    → Dante Out → MG-AVL-Ableton (Ableton Live)
        → Plugin processing (181 ms chain)
    → Dante In → DM7 processed return channels
        → BROADCST matrix bus
        → DM7 TX 63-64 → BCast-Audio AVIO
        → analog XLR → SE-3200 Audio Input
```

**Current calculated insert latency:** ≈203 ms using the represented DM7 path's export/user-confirmed 5 ms Dante setting, historical Ableton runtime readings, and an estimated DM7 component; see [Audio Latency](latency.md)

## Clock Source

| Role | Device | Notes |
|------|--------|-------|
| Dante Clock Master | Y001-Yamaha-DM7-c9a984 (DM7) | Preferred master, PTPv1 |
| Sample Rate | 48 kHz | All devices synced |

## Related Documents

- [Dante Routing (Channel Detail)](dante-routing.md) – Full channel maps per device
- [Dante Network Overview](../../../configs/dante/README.md) – All devices and clock config
- [Audio Latency](latency.md) – Measured latency per segment
- [Broadcast Sync](../broadcast/sync.md) – A/V sync compensation
- [BLU-100 Processing](blu100-processing.md) – Six-zone DSP and complete line diagram
- [Ableton Template Analysis](ableton-template-analysis.md) – Saved Waves chains and external-port labels
- [Broadcast Audio Flow Diagram](../../../diagrams/mermaid/broadcast-audio-flow.md) – Mermaid diagrams
- [Console Settings](console-settings.md) – DM7 configuration
