# Troubleshooting – Sync Issues

## Symptoms

- Audio and video out of sync on stream
- IMAG appears delayed compared to live sound
- Lip-sync issues on broadcast output

## Historical Reference and Current Unknowns

| Parameter | Value |
|-----------|-------|
| Historical-components subtotal | ≈197.7 ms illustration using 2025 Ableton readings + configured DM7 value; not a current baseline |
| Video pipeline latency | ≈150–160 ms estimated |
| SE-3200 user audio delay | 0 ms current (2026-12-06); internal delay/polarity unknown |
| Dominant latency source | Ableton plugin chain, 181 ms historical runtime reading |

Current Ableton/DVS and complete SE-3200 delay are unmeasured. If sync is off, first establish the current values; do not assume a deviation from the historical illustration proves what changed.

## Common Causes

1. **Plugin chain latency changed** – Adding/removing plugins on the broadcast bus changes total audio delay. This is the #1 cause.
2. **SE-3200 delay changed** – Verify the user delay remains 0 ms, then determine internal delay/polarity by transient test
3. **Encoder buffering** – Streaming encoder adds variable delay
4. **Clock drift** – Mismatched Dante clock sources cause gradual drift
5. **Buffer size changed** – Ableton buffer change shifts overall latency

## Quick Diagnosis

| Observation | Likely Cause | Fix |
|-------------|-------------|-----|
| Audio late on stream | Plugin/path change or offset | First establish SE-3200 control polarity by a known +5 ms test |
| Audio early on stream | Plugin/path change or offset | First establish SE-3200 control polarity by a known +5 ms test |
| Gradual drift over time | Clock sync issue | Check Dante clock master |
| Sync was fine, now broken | Something changed | Check changelog, verify plugin chain |

## Diagnostic Steps

1. Verify the SE-3200 user delay control is 0 ms; this is not zero internal switcher delay
2. Measure the current Ableton plugin-chain delay; 181 ms is a historical 2025 reading, not an expected current value
3. Run VLC sync test: play test file, measure audio offset
4. Test a +5 ms user-delay change and record whether audio moves earlier or later
5. Apply the polarity-correct value and re-verify

## Fine-Tuning Reference

| Adjustment | Effect |
|------------|--------|
| ±5 ms | Sub-frame, likely imperceptible |
| ±10–15 ms | Noticeable lip-sync change |
| 1 frame (60p) | 16.7 ms |
| 1 frame (30p) | 33 ms |

## Solutions

- Re-measure and update offset values
- Check Dante clock source alignment
- Re-measure the Ableton plugin chain; compare with the historical 181 ms reference rather than assuming it is unchanged
- Apply corrective delay: if audio late → decrease delay; if audio early → increase delay
- Document new values in [Broadcast Sync](../systems/main-sanctuary/broadcast/sync.md)
- Log the change in [Changelog](../systems/main-sanctuary/changelog.md)

## Related Documents

- [Broadcast Sync](../systems/main-sanctuary/broadcast/sync.md) – Full sync analysis
- [Audio Latency](../systems/main-sanctuary/audio/latency.md) – Component breakdown
- [Switcher Settings](../systems/main-sanctuary/video/switcher-settings.md) – SE-3200 delay config
- [Latency Measurement Standards](../standards/latency-measurement.md) – How to measure
