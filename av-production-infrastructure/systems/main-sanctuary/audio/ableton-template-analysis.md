# Ableton Processing Snapshot – Main Sanctuary

> **Current source:** Read-only gzip/XML inspection of `MG-20261206.als`
> **Snapshot date:** 2026-12-06
> **Runtime verification:** Not performed; Ableton, Waves, and Dante endpoints were not open

---

## Evidence and Scope

`MG-20261206.als` is gzip-compressed Ableton Live project XML. Direct metadata reports Live 12.4.6, serialized revision `0de5c8fa9a692293676cb7700a15afb2046ee1f7`, and a 2026-12-06 filesystem snapshot. It contains 42 AudioTracks, 7 GroupTracks, 2 ReturnTracks, and no MidiTracks.

| File | Evidence role | Size | Filesystem Modified |
|------|---------------|------|---------------------|
| `MG-20261206.als` | Authoritative December 6 project snapshot | 2,390,568 bytes | 2026-12-06 09:14:45 |

The earlier `MG Default 2026.als` / `MG 2026 Default Template.als` pair remains useful comparison evidence from 2026-12-05. Those files were functionally equivalent copies with readable older preset metadata. The new file is the newer authoritative snapshot, so a saved preset-name claim is not carried forward unless it is also readable in the new XML.

The new snapshot preserves 66 PluginDevice records and 133 PresetRef records, but the inspected preset-name fields are empty. Generated VST3 preset IDs and processor-state blobs are not treated as human-readable preset names.

---

## Comparison with the December 5 Files

Compared with the prior `MG Default 2026.als` / `MG 2026 Default Template.als` analysis:

- Track inventory count is unchanged: 42 AudioTracks, 7 GroupTracks, and 2 ReturnTracks.
- `E Gtr 1` routing changed from external input 1/output Main to external input 37/38 and output 33/34.
- `VOX Harmonics`, `Vox Reverb`, `LV`, `Pastor`, and `HDST 2` are serialized in the Vox group in the new file.
- FL1–FL6 now show IDX LIVE Intelligent Dynamics Mono after Tune Real-Time and StudioVerse; FL7 and JD Vox remain the two-plugin chain.
- IDX LIVE Intelligent Dynamics also appears on Kick Drum, Snare Drum, Toms, E Gtr 2, Keys, Acoustic, and FL1–FL6.
- Broadcast Master retains the same three-device order, but current serialized display names are Abbey Road TG Mastering Live Stereo, L4 Ultramaximizer Stereo, and WLM Plus Stereo. Current preset names are unreadable.
- Earlier saved-off observations (FL1 Tune, Snare Bottom SSLChannel, Keys Curves AQ, Kick Drum CLA Drums) are not present in the new file's saved-state report. That does not prove a runtime state change; it proves the current serialized state differs.

---

## Current Plugin Chains

These names and orders are directly recoverable from the new snapshot's PluginDevice metadata. Preset names are not claimed where the new XML does not expose them.

| Track / Group | Ordered serialized plugin chain |
|---------------|----------------------------------|
| Kick Drum | IDX LIVE Intelligent Dynamics Mono |
| Kick In / Kick Out | StudioVerse Audio Effects Mono → CLA Drums Mono/Stereo |
| Snare Drum | StudioVerse Audio Effects Mono → IDX LIVE Intelligent Dynamics Mono → CLA Drums Mono/Stereo |
| Toms | CLA Drums Stereo → IDX LIVE Intelligent Dynamics Stereo |
| Tom 8 / 10 / 12 / 16 | StudioVerse Audio Effects Mono |
| Overheads / HiHat | PSE Stereo → CLA Drums Stereo |
| Bass | StudioVerse Audio Effects Mono/Stereo |
| E Gtr 2 | CLA Guitars Stereo → IDX Intelligent Dynamics Stereo |
| Keys | Key Detector Stereo → IDX LIVE Intelligent Dynamics Stereo → GW PianoCentric Stereo |
| Acoustic | Curves AQ Live Mono → CLA Guitars Mono/Stereo → IDX LIVE Intelligent Dynamics Mono |
| FL1–FL6 | Waves Tune Real-Time Mono → StudioVerse Audio Effects Mono/Stereo → IDX LIVE Intelligent Dynamics Mono |
| FL7 / JD Vox | Waves Tune Real-Time Mono → StudioVerse Audio Effects Mono/Stereo |
| VOX Harmonics | Waves Harmony Mono/Stereo |
| Pastor | Curves AQ Live Mono |
| Choir | Curves AQ Live Stereo → StudioVerse Audio Effects Mono |
| Crowd | Q10 Stereo → StudioVerse Audio Effects Stereo |
| Broadcast Master | Abbey Road TG Mastering Live Stereo → L4 Ultramaximizer Stereo → WLM Plus Stereo |
| Stereo A | TRACT Stereo → Feedback Hunter Stereo |
| Stagemon / Monitor A / Foyer | TRACT Mono → Feedback Hunter Mono |

### Saved Off/Bypassed States

In `MG-20261206.als`, the serialized plugin `On/Manual` state is false only for:

- Stereo A, Stagemon, Monitor A, and Foyer: both TRACT System Calibration and Feedback Hunter
- The serialized display names in the new snapshot are `TRACT` and `Feedback Hunter`

All other listed plugins with recoverable saved state are true. This is project metadata, not proof that plugins load or remain unbypassed in a running Ableton process.

---

## Audio Track Inventory

Port notation reflects saved Ableton display labels: `M…` is `AudioIn/External/M…` or `AudioOut/External/M…`, and `S…` is the equivalent stereo-pair external target. `Group` and `Main` are Ableton internal destinations.

| Track | Group | Input | Output | Ordered device chain |
|-------|-------|-------|--------|----------------------|
| Kick In | Kick Drum | 1 [M0] | Group | StudioVerse Audio Effects Mono → CLA Drums Mono/Stereo |
| Kick Out | Kick Drum | 2 Kick Out [M1] | Group | StudioVerse Audio Effects Mono → CLA Drums Mono/Stereo |
| Snare Top | Snare Drum | 3 Snare Top [M2] | Group | — |
| Snare Bottom | Snare Drum | 4 Snare Bottom [M3] | Group | — |
| Tom 8 | Toms | 5 Tom 8 [M4] | Group | StudioVerse Audio Effects Mono |
| Tom 10 | Toms | 6 Tom 10 [M5] | Group | StudioVerse Audio Effects Mono |
| Tom 12 | Toms | 7 Tom 12 [M6] | Group | StudioVerse Audio Effects Mono |
| Tom 16 | Toms | 8 Tom 16 [M7] | Group | StudioVerse Audio Effects Mono |
| Overhead R | Overheads | 9 Overhead R [M8] | Group | — |
| Overhead L | Overheads | 10 Overhead L [M9] | Group | — |
| HiHat | — | 42 HiHat [M41] | 42 HiHat Processed [M41] | PSE Stereo → CLA Drums Stereo |
| Bass | — | 11 Bass [M10] | 7 Bass [M6] | StudioVerse Audio Effects Mono/Stereo |
| E Gtr 1 | — | 37/38 EG1 [S18] | 33/34 EG1 [S16] | — |
| E Gtr 2 | — | 21/22 EG2 [S10] | 17/18 EG2 [S8] | CLA Guitars Stereo → IDX Intelligent Dynamics Stereo |
| Keys | — | 45/46 Keys [S22] | 21/22 Keys [S10] | Key Detector Stereo → IDX LIVE Intelligent Dynamics Stereo → GW PianoCentric Stereo |
| Acoustic | — | 12 Acoustic [M11] | 8 Acoustic [M7] | Curves AQ Live Mono → CLA Guitars Mono/Stereo → IDX LIVE Intelligent Dynamics Mono |
| FL1–FL6 | Vox | 13–18 [M12–M17] | 9–14 [M8–M13] | Waves Tune Real-Time Mono → StudioVerse Audio Effects Mono/Stereo → IDX LIVE Intelligent Dynamics Mono |
| FL7 | Vox | 19 FL7 [M18] | 15 FL7 [M14] | Waves Tune Real-Time Mono → StudioVerse Audio Effects Mono/Stereo |
| JD Vox | Vox | 23 JD Vox [M22] | 23 PD Vox [M22] | Waves Tune Real-Time Mono → StudioVerse Audio Effects Mono/Stereo |
| VOX Harmonics | Vox | 29 Vox Harmonics [M28] | 19 Vox Harmonics [M18] | Waves Harmony Mono/Stereo |
| Vox Reverb | Vox | Post FX | Main | — |
| LV | Vox | 24 LV [M23] | Main | — |
| Pastor | Vox | 26 Pastor [M25] | Main | Curves AQ Live Mono |
| HDST 2 | Vox | 25 HDST 2 [M24] | Main | — |
| Choir L | Choir | 31 Choir L [M30] | Group | — |
| Choir C | Choir | 32 Choir C [M31] | Group | — |
| Choir R | Choir | 33 Choir R [M32] | Group | — |
| Click | — | 43 Click [M42] | Main | — |
| Guide | — | 44 Guide [M43] | Main | — |
| Crowd L | Crowd | 35 Crowd L [M34] | Group | — |
| Room M | Crowd | 40 Room Measure [M39] | Group | — |
| Crowd R | Crowd | 36 Crowd R [M35] | Group | — |
| Broadcast Master | — | 47/48 Broadcast Audio [S23] | 47/48 BCast Processed [S23] | Abbey Road TG Mastering Live Stereo → L4 Ultramaximizer Stereo → WLM Plus Stereo |
| Stereo A | — | 1 [M0] | Main | TRACT Stereo → Feedback Hunter Stereo |
| Stagemon | — | 1 [M0] | Main | TRACT Mono → Feedback Hunter Mono |
| Monitor A | — | 1 [M0] | Main | TRACT Mono → Feedback Hunter Mono |
| Foyer | — | 1 [M0] | Main | TRACT Mono → Feedback Hunter Mono |
| A-Reverb (Return) | — | 1/2 [S0] | Main | No PluginDevice reported |
| B-Delay (Return) | — | 1/2 [S0] | Main | No PluginDevice reported |

## Group-Track Inventory

| Group | Serialized External I/O | Ordered device chain |
|-------|-------------------------|----------------------|
| Kick Drum | Ext. In 1 → Ext. Out 1 Kick Drum | IDX LIVE Intelligent Dynamics Mono |
| Snare Drum | Ext. In 1 Kick In → Ext. Out 2 Snare Drum | StudioVerse Audio Effects Mono → IDX LIVE Intelligent Dynamics Mono → CLA Drums Mono/Stereo |
| Toms | Ext. In 1 Kick In → Ext. Out 3/4 Toms | CLA Drums Stereo → IDX LIVE Intelligent Dynamics Stereo |
| Overheads | Ext. In 1 Kick In → Ext. Out 5/6 Overhead | PSE Stereo → CLA Drums Stereo |
| Vox | Ext. In 1 Kick In → Main | — |
| Choir | Ext. In 1 Kick In → Ext. Out 29/30 Choir | Curves AQ Live Stereo → StudioVerse Audio Effects Mono |
| Crowd | Ext. In 1 Kick In → Ext. Out 31/32 Crowd | Q10 Stereo → StudioVerse Audio Effects Stereo |

The Main track has no devices reported.

---

## Routing and Verification Limits

The saved external-port numbers are evidence of Ableton's configured I/O targets, but the `.als` XML does not prove that:

- Those targets are mapped to Dante Virtual Soundcard channels
- They correspond one-for-one to the intended DM7 Outboard plugin outputs and inputs
- Audio is currently passing
- Plugin binaries, licenses, or all Waves preset assets are available on the processing Mac

Saved preset-name fields are empty in `MG-20261206.als`; opaque processor-state blobs remain recoverable but are not decoded as authoritative parameter values here. Full plugin-specific numeric parameters, runtime loading, and actual audible/bypass behavior require opening the set on the matching Ableton/Waves system.

The current `dante-20261206.xml` establishes the current 48-slot Ableton RX map and 27 Ableton TX→DM7 subscriptions. It includes 20 DM7-sourced channels, 18 direct Rio channels, 1 ULXD channel, and 9 unassigned RX entries. See [Dante Routing](dante-routing.md) for the exact mappings.

---

## Outstanding Questions

| Classification | Question |
|----------------|----------|
| **Outside static exports; live/onsite confirmation required** | Do the Waves plugin binaries/presets load identically at runtime, and what exact numeric values are active inside each opaque processor-state blob? |
| **Outside static exports; live/onsite confirmation required** | Do serialized true/false plugin states match the currently running audible/bypass state? |

There are **no questions blocking the BLU-100 line diagram**. The BLU-100 DSP chain and analog Rio-to-BLU-to-speaker path are confirmed independently of the Ableton files.

---

## Related Documents

- [DM7 Processing](dm7-processing.md) — Console-side processing and cross-reference
- [Audio Routing](routing.md) — Dante, analog, and insert routing
- [Dante Routing](dante-routing.md) — Current return subscriptions
- [BLU-100 Processing](blu100-processing.md) — Complete Main PA and choir path
