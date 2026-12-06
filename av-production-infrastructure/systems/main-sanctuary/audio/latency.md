# Main Sanctuary – Audio Latency

## Broadcast Audio Chain (DM7 → Ableton → DM7 → SE-3200)

This document labels each component by provenance. It combines historical runtime measurements, a file/user-confirmed Dante setting, and a specification-derived DM7 value; the total is calculated rather than newly measured end to end.

### Component Breakdown

| Segment | Device/Path | Latency (ms) | Classification and provenance | Date/source |
|---------|-------------|-------------|-------------------------------|-------------|
| 1 | Dante receiver latency on MG-AVL-Ableton | Unknown | No `<unicast_latency>` field is present for MG-AVL-Ableton in the snapshot | `dante-20261206.xml`; absence is not zero |
| 2 | Ableton overall latency (I/O + buffers) | 10.7 | Historical measured runtime reading | Ableton status bar, 2025-01-15 |
| 3 | Ableton plugin chain | 181 | Historical measured runtime reading | Ableton track delay display, 2025-01-15 |
| 4 | Dante return received by DM7 | 5 | Configured DM7 receiver/device value; not a measured end-to-end hop | `dante-20261206.xml` |
| 5 | DM7 internal processing | ~1 | Specification-derived estimate | Yamaha specification, cited 2025-01-15 |
| 6 | SE-3200 internal processing delay | Unknown | User confirms only the user delay control is 0 ms; internal processing amount is not measured | User-confirmed 2026-12-06 |
| **Historical-components subtotal** | **Illustrative path to SE-3200 input using the 2025 Ableton readings** | **≈197.7 ms + unknown** | 10.7 + 181 + 5 + ~1 ms; not a current baseline; excludes unknown DVS receive and SE-3200 internal processing | 2026-12-06 mixed-provenance calculation |

### Important Note on Ableton Latency Reporting

Ableton's "Overall Latency" (10.7 ms) already includes I/O and safety buffers. The plugin delay (181 ms) is **in addition** to this value. Do not double-count I/O latency.

### Latency Diagram

```
DM7 Broadcast Bus → [MG-AVL receive latency unknown] → [10.7 ms] → Ableton I/O
    → [181 ms] → Plugin Chain     → [5 ms configured DM7 receive] → [~1 ms] → DM7
    → Omni 1/2 (MT3/MT4), analog XLR → SE-3200
    ─────────────────────────────────────────────────────────────────────
    Historical-components subtotal: ≈197.7 ms + unknown MG-AVL-Ableton receive latency
    SE-3200 internal processing delay is additional and unknown.
```

## Test Conditions

- Sample Rate: 48 kHz
- Buffer Size: (as reported by Ableton overall latency)
- Plugin Chain: Lookahead limiters, linear-phase EQ (total 181 ms reported delay)
- Dante snapshot: DM7, Rio3224, and Rio1608 expose 5000 µs receiver/device fields. MG-AVL-Ableton has no exported `<unicast_latency>` value. BCast-Audio's 1000 µs snapshot field is retained as inventory evidence only; user-confirmed current SE-3200 audio exits DM7 Omni 1/2 directly.

## FOH Audio Chain

| Device/Path | Latency (ms) | Method | Date |
|-------------|-------------|--------|------|
| (To be measured) | | | |

## Other Paths

(Add additional audio paths as they are measured)

| Path Name | Total Latency (ms) | Method | Date |
|-----------|-------------------|--------|------|
| | | | |

## Key Insight

The historically measured 181 ms plugin delay dominates the illustrative historical-components subtotal. No current end-to-end total can be claimed while the current Ableton delay and MG-AVL-Ableton receiver latency are unknown. The 46 ms SE-3200 delay was empirically established on 2025-01-15 and is not the current user setting.

## Notes

- Any change to the Ableton plugin chain will shift total audio latency
- Removing a heavy plugin makes audio arrive earlier (may require increasing SE-3200 delay)
- Adding lookahead processing makes audio arrive later (may require decreasing SE-3200 delay)
- Always re-measure after plugin changes — see [Broadcast Sync](../broadcast/sync.md)
- Saved plugin inventory and runtime limitations: [Ableton Template Analysis](ableton-template-analysis.md)
- Historical 2025 model: 4 ms per hop and ≈200 ms total. Retain that only as historical measured context; it does not fill the missing 2026 DVS receive-latency field.
- Re-measure the full path onsite before changing the current 0 ms SE-3200 user delay; the 46 ms value is historical.
