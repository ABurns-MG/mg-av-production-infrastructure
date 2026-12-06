# Main Sanctuary – Broadcast Audio

## Purpose

Document the audio feed path from the DM7 console through Ableton processing to the SE-3200 switcher for livestream output.

## Broadcast Mix Source

- **Console:** Yamaha DM7
- **Output Bus:** Broadcast Bus (dedicated mix for stream/recording)
- **Feed Type:** Post-fader stereo mix

## Signal Path

```
DM7 pre-broadcast sends (TX 61-62, repo-documented)
    │
    ├─ Dante send ──────────────────── [5 ms configured DM7 path value]
    │       │
    │       ▼
    │   MG-AVL-Ableton (Ableton Live)
    │       │
    │       ├─ I/O + Buffers ────────── [10.7 ms historical measurement]
    │       ├─ Plugin Chain ─────────── [181 ms historical measurement]
    │       │   (Lookahead limiters, linear-phase EQ)
    │       │
    │       ▼
    ├─ Ableton TX 47-48 → DM7 RX 81-82 [5 ms configured DM7 path value]
    │       │
    │       ▼
    │   DM7 Return Channel ──────────── [~1 ms specification-derived estimate]
    │       │
    │       ▼
    └─ BROADCST matrix → DM7 TX 63-64
            │ BCast-Audio AVIO, analog XLR
            ▼
        SE-3200 Audio Input
            │
            ├─ Audio Delay ──────────── [46 ms last measured 2025-01-15]
            │
            ▼
        PGM Output (synced with video)
```

## Routing Table

| Segment | Source | Destination | Connection | Latency and provenance |
|---------|--------|-------------|------------|------------------------|
| 1 | DM7 pre-broadcast sends TX 61-62 | MG-AVL-Ableton | Dante | 5 ms configured DM7 path value, export/user confirmed |
| 2 | Ableton input | Plugin chain | Ableton internal | 10.7 ms historical runtime measurement (2025-01-15) |
| 3 | Plugin chain | Ableton output | Ableton internal | 181 ms historical runtime measurement (2025-01-15) |
| 4 | MG-AVL-Ableton TX 47-48 | DM7 RX 81-82 | Dante | 5 ms configured DM7 path value, export/user confirmed |
| 5 | DM7 BROADCST bus TX 63-64 | SE-3200 | BCast-Audio AVIO, analog XLR | ~1 ms specification-derived estimate |
| **Total** | | | | **≈203 ms calculated** |

## Processing (Ableton Plugin Chain)

The broadcast audio is processed through Ableton Live with the following chain:

| Plugin | Purpose | Added Latency | Notes |
|--------|---------|---------------|-------|
| Abbey Road TG Mastering Chain (`MG Abbey Mastering Default`) | Mastering tone / control | Part of 181 ms | Saved `.als` preset label |
| L4 Ultramaximizer (`Smooth Impact`) | Lookahead limiting | Part of 181 ms | Saved `.als` preset label |
| WLM (`YouTube`) | Loudness metering / target monitoring | Part of 181 ms | Saved `.als` preset label |
| **Total chain** | | **181 ms** | Reported by Ableton |

The `.als` files name this track **Broadcast Master**, with saved external input/output labels `47/48 Broadcast Audio` and `47/48 BCast Processed`. The static files do not prove the live Dante subscription from DM7 TX 61-62, so that receive-side mapping remains pending a live DVS/Dante check. The Ableton TX 47-48 → DM7 RX 81-82 return subscription is confirmed by the 2026-05-24 Dante export.

> **Provenance:** The 2025 historical model used 4 ms Dante values and calculated ≈200 ms. The represented DM7 path is now configured at 5 ms in `Dante-config-20260524.xml` and confirmed by the user, producing a ≈203 ms calculation when the historical 10.7 ms/181 ms readings and estimated ~1 ms DM7 component are retained. The 46 ms SE-3200 delay remains the last empirical setting and requires onsite revalidation.

**⚠️ Critical:** Any change to this plugin chain directly affects broadcast sync. See [Broadcast Sync](sync.md) for re-measurement procedure.

## Levels

- Target output level: (To be documented)
- Limiter threshold: (To be documented)
- Loudness target: (To be documented, e.g., -14 LUFS for YouTube)

## Key Characteristics

- **Current calculated path latency:** ≈203 ms
- **Historical 2025 model:** ≈200 ms with 4 ms Dante hops
- **Dominant contributor:** Historical 181 ms Ableton plugin reading
- **Sync regime:** Audio was slower than video in the 2025 empirical test
- **Last measured compensation:** SE-3200 audio delay at 46 ms

## Related Documents

- [Broadcast Sync](sync.md) – A/V sync analysis and delay compensation
- [Audio Latency](../audio/latency.md) – Full latency breakdown
- [Audio Routing](../audio/routing.md) – All audio signal paths
- [Ableton Template Analysis](../audio/ableton-template-analysis.md) – Saved track, plugin, preset, and port inventory
- [Switcher Settings](../video/switcher-settings.md) – SE-3200 delay configuration
