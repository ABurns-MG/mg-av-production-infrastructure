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
    ├─ Dante send ──────────────────── [MG-AVL receive latency not exported]
    │       │
    │       ▼
    │   MG-AVL-Ableton (Ableton Live)
    │       │
    │       ├─ I/O + Buffers ────────── [10.7 ms historical measurement]
    │       ├─ Plugin Chain ─────────── [181 ms historical measurement]
    │       │   (Lookahead limiters, linear-phase EQ)
    │       │
    │       ▼
    ├─ Ableton TX 47-48 → DM7 RX 81-82 [5 ms configured DM7 receive value]
    │       │
    │       ▼
    │   DM7 Return Channel ──────────── [~1 ms specification-derived estimate]
    │       │
    │       ▼
    └─ BROADCST matrix
            ├─ Omni 1 (MT3) = Broadcast L
            │  Omni 2 (MT4) = Broadcast R
            │      → Analog XLR → SE-3200 Audio Input
            │
            └─ DM7 Dante TX 63/64
                 → AVIO-DAO2 MAC 00:1D:C1:54:69:92
                 → Universal Audio Apollo Twin
                 → XLR → Yamaha HS7 Broadcast Room monitors
            │
            ├─ User Audio Delay ────── [0 ms current; internal delay unknown]
            │
            ▼
        PGM Output (current sync pending measurement)
```

## Routing Table

| Segment | Source | Destination | Connection | Latency and provenance |
|---------|--------|-------------|------------|------------------------|
| 1 | DM7 pre-broadcast sends TX 61-62 | MG-AVL-Ableton | Dante | MG-AVL receiver latency not exported |
| 2 | Ableton input | Plugin chain | Ableton internal | 10.7 ms historical runtime measurement (2025-01-15) |
| 3 | Plugin chain | Ableton output | Ableton internal | 181 ms historical runtime measurement (2025-01-15) |
| 4 | MG-AVL-Ableton TX 47-48 | DM7 RX 81-82 | Dante | 5 ms configured DM7 receive value |
| 5 | DM7 BROADCST bus → Omni 1/2 (MT3/MT4) | SE-3200 | Direct analog XLR | DM7 ~1 ms specification-derived estimate; analog cable not separately measured |
| 6 | SE-3200 internal processing | SE-3200 PGM | Internal | Unknown; not represented by the user delay setting |
| **Historical-components subtotal** | | | | **≈197.7 ms + unknown MG-AVL receive latency; not a current baseline** |

The BROADCST bus is double-patched. The Omni branch is the SE-3200 program path; the Dante 63/64 AVIO/Apollo/HS7 branch is a parallel Broadcast Room monitoring path and is not part of the livestream transport calculation.

## Processing (Ableton Plugin Chain)

The broadcast audio is processed through Ableton Live with the following chain:

| Plugin | Purpose | Added Latency | Notes |
|--------|---------|---------------|-------|
| Abbey Road TG Mastering Live Stereo | Mastering tone / control | Part of historical 181 ms | Current device; decoded preset `MG Abbey Mastering Default` |
| L4 Ultramaximizer Stereo | Lookahead limiting | Part of historical 181 ms | Current device; decoded preset `Smooth Impact` |
| WLM Plus Stereo | Loudness metering / target monitoring | Part of historical 181 ms | Current device; decoded preset `YouTube` |
| **Total chain** | | **181 ms historical measurement** | 2025-01-15 runtime report; not remeasured in snapshot |

The current `.als` names this track **Broadcast Master**, with saved external input/output labels `47/48 Broadcast Audio` and `47/48 BCast Processed`. `dante-20261206.xml` confirms the DM7 TX 61-62 subscription into Ableton RX 47-48 and the Ableton TX 47-48 → DM7 RX 81-82 return.

> **Provenance:** The 2025 historical model used 4 ms Dante values and a 46 ms SE-3200 user-delay setting. On 2026-12-06 the user confirmed the current physical feed is DM7 Omni 1/2 (MT3/MT4) over analog XLR and the SE-3200 user audio-delay control is 0 ms. The Dante snapshot provides 5 ms for DM7 receive and no MG-AVL-Ableton/DVS latency field. Retaining the old 10.7/181 ms Ableton readings gives an illustrative ≈197.7 ms subtotal plus unknown DVS receive and internal SE-3200 delays; it is not a current baseline.

**⚠️ Critical:** Any change to this plugin chain directly affects broadcast sync. See [Broadcast Sync](sync.md) for re-measurement procedure.

## Levels

- Target output level: (To be documented)
- Limiter threshold: (To be documented)
- Loudness target: (To be documented, e.g., -14 LUFS for YouTube)

## Key Characteristics

- **Historical-components subtotal:** ≈197.7 ms + unknown MG-AVL receive latency; current runtime delay must be measured
- **Historical 2025 model:** ≈200 ms with 4 ms Dante hops
- **Dominant contributor:** Historical 181 ms Ableton plugin reading
- **Sync regime:** Audio was slower than video in the 2025 empirical test
- **Current user delay setting:** 0 ms; internal SE-3200 delay and polarity unmeasured
- **Historical setting:** 46 ms from the 2025-01-15 empirical test

## Related Documents

- [Broadcast Sync](sync.md) – A/V sync analysis and delay compensation
- [Audio Latency](../audio/latency.md) – Full latency breakdown
- [Audio Routing](../audio/routing.md) – All audio signal paths
- [Ableton Template Analysis](../audio/ableton-template-analysis.md) – Saved track, plugin, preset, and port inventory
- [Switcher Settings](../video/switcher-settings.md) – SE-3200 delay configuration
