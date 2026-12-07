# Main Sanctuary – Audio Routing

## Overview

All audio signal paths for the Main Sanctuary including Dante network audio, analog connections, and processing inserts.

## Dante Routing

### Summary

The authoritative `dante-20261206.xml` snapshot resolves the Ableton mapping. MG-AVL-Ableton has 48 RX entries: 39 subscribed and 9 unassigned. The **Dante transmitter** is Rio1608 for 11 subscriptions, Rio3224 for 7, ULXD4Q for 1, and DM7 for 20. Ableton therefore receives 19 channels directly from Rio/ULXD Dante transmitters; “source origin” and “Dante transmitter” must not be conflated. Ableton TX returns 27 active channels to the DM7. The exact current subscriptions are in [Dante Routing](dante-routing.md).

### Current Sources → Ableton

| Source group | Ableton RX | Count | Notes |
|--------------|-------------|-------|-------|
| Rio1608 Dante TX | 1–10, 42 | 11 | XML subscription device is Rio1608 |
| Rio3224 Dante TX | 11–12, 31–33, 45–46 | 7 | XML subscription device is Rio3224 |
| DM7 Dante TX | 13–19, 21–24, 29–30, 35–36, 40, 43–44, 47–48 | 20 | XML subscription device is DM7 |
| ULXD4Q Dante TX | 26 | 1 | XML subscription device is ULXD4Q-eacb78 |
| Unassigned | 20, 25, 27–28, 34, 37–39, 41 | 9 | RX 20 is the gap in the 1–24 range; RX 10 is active OH L, not spare |

### Ableton → DM7 (27 active channels in the 2026-12-06 Dante snapshot)

| Category | Channels | Signals |
|----------|----------|---------|
| Drums | TX 1-6, 42 | Kick, snare, toms L/R, overheads L/R, hi-hat |
| Instruments | TX 7-8 | Bass and acoustic |
| Vocals | TX 9-15, 23 | FL1-7 and processed pastor vocal |
| FX | TX 19-20 | Vocal harmonics and reverb |
| Ambient/Choir | TX 29-32 | Choir L/R and crowd L/R |
| EG2 | TX 17-18 | Processed Electric Guitar 2 L/R |
| Broadcast | TX 47-48 | Broad L/R processed |

### Broadcast Audio Path

| Channel | Source | Destination | Notes |
|---------|--------|-------------|-------|
| DM7 Dante TX channels (20 subscriptions) | DM7 Outboard/group/direct TX | MG-AVL-Ableton | Dante transmitter is DM7; physical origin may precede that TX |
| Rio/ULXD Dante TX channels (19 subscriptions) | Rio1608, Rio3224, ULXD4Q TX | MG-AVL-Ableton | Direct Dante transmitters; not DM7 TX or DM7 Outboard sends |
| Active processed/monitoring returns (27 subscriptions) | MG-AVL-Ableton | DM7 RX channels | Exact return mappings in `dante-20261206.xml` |
| Broadcast program | DM7 BROADCST | Omni 1/2 (MT3/MT4) → SE-3200 | Direct analog XLR; current user delay 0 ms |
| Broadcast Room monitor | DM7 BROADCST | Dante TX 63/64 → AVIO MAC 00:1D:C1:54:69:92 → Apollo Twin → HS7 | Parallel monitoring branch |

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
        → Plugin processing (181 ms historical 2025 chain reading; current latency unmeasured)
    → Dante In → DM7 processed return channels
        → BROADCST matrix bus
        → DM7 Omni 1 / MT3 (Broadcast L)
        → DM7 Omni 2 / MT4 (Broadcast R)
        → analog XLR → SE-3200 Audio Input
```

**Current end-to-end latency:** not fully calculable. DM7 has a 5 ms receiver field, but MG-AVL-Ableton has no exported latency value and SE-3200 internal delay is unknown. The active physical feed is DM7 Omni 1/2 analog XLR. See [Audio Latency](latency.md).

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
- [BLU-100 2026 Snapshot](blu100-snapshot-20261206.md) – Source identity, wiring, current parameters, and raw-state limits
- [Ableton Template Analysis](ableton-template-analysis.md) – Saved Waves chains and external-port labels
- [Broadcast Audio Flow Diagram](../../../diagrams/mermaid/broadcast-audio-flow.md) – Mermaid diagrams
- [Console Settings](console-settings.md) – DM7 configuration
