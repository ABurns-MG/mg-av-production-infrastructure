# Main Sanctuary – Audio Latency

## Broadcast Audio Chain (DM7 → Ableton → DM7 → SE-3200)

This document labels each component by provenance. It combines historical runtime measurements, a file/user-confirmed Dante setting, and a specification-derived DM7 value; the total is calculated rather than newly measured end to end.

### Component Breakdown

| Segment | Device/Path | Latency (ms) | Classification and provenance | Date/source |
|---------|-------------|-------------|-------------------------------|-------------|
| 1 | Dante send (DM7 → MG-AVL-Ableton) | 5 | Configured value from DM7 export + user confirmation; not a measured network hop | `Dante-config-20260524.xml`, confirmed 2026-12-05 |
| 2 | Ableton overall latency (I/O + buffers) | 10.7 | Historical measured runtime reading | Ableton status bar, 2025-01-15 |
| 3 | Ableton plugin chain | 181 | Historical measured runtime reading | Ableton track delay display, 2025-01-15 |
| 4 | Dante return (MG-AVL-Ableton → DM7) | 5 | Configured value from DM7 export + user confirmation; not a measured network hop | `Dante-config-20260524.xml`, confirmed 2026-12-05 |
| 5 | DM7 internal processing | ~1 | Specification-derived estimate | Yamaha specification, cited 2025-01-15 |
| **Total** | **Full broadcast audio chain** | **≈203 ms** | **Calculated from configured DM7-path Dante values, historical Ableton readings, and estimated DM7 value** | **2026-12-05 model** |

### Important Note on Ableton Latency Reporting

Ableton's "Overall Latency" (10.7 ms) already includes I/O and safety buffers. The plugin delay (181 ms) is **in addition** to this value. Do not double-count I/O latency.

### Latency Diagram

```
DM7 Broadcast Bus → [5 ms] → Dante Network → [10.7 ms] → Ableton I/O
    → [181 ms] → Plugin Chain → [5 ms] → Dante Return → [~1 ms] → DM7
    ─────────────────────────────────────────────────────────────────────
    Total: ≈203 ms calculated
```

## Test Conditions

- Sample Rate: 48 kHz
- Buffer Size: (as reported by Ableton overall latency)
- Plugin Chain: Lookahead limiters, linear-phase EQ (total 181 ms reported delay)
- Dante unicast latency: 5 ms (5000 µs) for the represented DM7 path, confirmed by export and user. This is a configured value, not a network-wide measured default.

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

The historically measured 181 ms plugin delay is the dominant component in the current calculation. The 46 ms SE-3200 delay was empirically established on 2025-01-15 and requires onsite revalidation under the currently configured 5 ms DM7 Dante path.

## Notes

- Any change to the Ableton plugin chain will shift total audio latency
- Removing a heavy plugin makes audio arrive earlier (may require increasing SE-3200 delay)
- Adding lookahead processing makes audio arrive later (may require decreasing SE-3200 delay)
- Always re-measure after plugin changes — see [Broadcast Sync](../broadcast/sync.md)
- Saved plugin inventory and runtime limitations: [Ableton Template Analysis](ableton-template-analysis.md)
- Historical 2025 model: 4 ms per hop and ≈200 ms total. Retain that only as historical context; it is not the current Dante setting.
- Re-measure the full path onsite before changing the SE-3200 delay from its 46 ms last-verified setting.
