# Ableton Template Processing – Main Sanctuary

> **Source:** Read-only gzip/XML inspection of two external `.als` files  
> **Last Inspected:** 2026-12-05  
> **Runtime verification:** Not performed; Ableton, Waves, and Dante endpoints were not open

---

## Evidence and Scope

Both supplied files are gzip-compressed Ableton Live project XML. They contain the same track structure, group assignments, external-port labels, plugin order, saved preset labels, and recoverable on/off states:

| File | Role | Size | Filesystem Modified |
|------|------|------|---------------------|
| `MG 2026 Default Template.als` | Reusable template (user confirmed) | 2,356,796 bytes | 2026-12-05 20:52:43.998 |
| `MG Default 2026.als` | Current/live configuration (user confirmed) | 2,356,798 bytes | 2026-12-05 20:52:44.028 |

Both report the same Live version/revision and the same embedded creation time, 2026-12-06 02:39:00. The projects have 7 GroupTracks, 42 AudioTracks, and 2 ReturnTracks.

XML comparison found only 57 generated `Vst3Preset` ID differences and three relative-path differences:

1. `../../../../../../Reverb Default.adv` versus `../../../../../../../Reverb Default.adv`
2. Two references to the Ableton Live Core Library `Simple Delay/Dotted Eighth Note.adv` path, each differing by one `../` level

The approximately 30 ms filesystem timestamp difference is not a reliable deployment marker. The user confirmed the role of each file, and both are functionally equivalent copies. `MG Default 2026.als` is the live configuration reference for this documentation; `MG 2026 Default Template.als` is the reusable template.

---

## Waves Plugin Chains and Saved Presets

These are exact plugin/device names and preset labels recoverable from the saved XML/plugin-state metadata:

| Track / Group | Ordered plugin chain and saved preset state |
|---------------|--------------------------------------------|
| FL1–FL7, JD Vox | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| VOX Harmonics | Waves Harmony — `Stereo Double Tracking` |
| Broadcast Master | Abbey Road TG Mastering Chain — `MG Abbey Mastering Default` → L4 Ultramaximizer — `Smooth Impact` → WLM — `YouTube` |
| Kick In | StudioVerse Audio Effects — `MercyGate Church Kick Out` → CLA Drums — `MG Kick In` |
| Kick Out | StudioVerse Audio Effects — `MercyGate Church Kick Out` → CLA Drums — `MG Kick Out` |
| Snare Bottom | SSLChannel — `Snare Drum` |
| Tom 8 / Tom 10 / Tom 12 / Tom 16 | StudioVerse Audio Effects — `MercyGate Church Tom 8` |
| HiHat | Primary Source Expander → CLA Drums — `MG OH Stereo Bus` |
| Bass | StudioVerse Audio Effects — `MercyGate Church DI Bass` |
| E Gtr 2 | CLA Guitars |
| Keys | Key Detector → Curves AQ Live → Greg Wells PianoCentric — `GW Clear Piano` |
| Acoustic | Curves AQ Live → CLA Guitars — `Acoustic - Strumbolina` |
| Pastor | Curves AQ Live |
| Stereo A / Stagemon / Monitor A / Foyer | TRACT System Calibration → Feedback Hunter |

### Saved Off/Bypassed States

The saved `.als` state marks these devices off:

- FL1: Waves Tune Real-Time
- Snare Bottom: SSLChannel
- Keys: Curves AQ Live
- Kick Drum group: CLA Drums
- Stereo A, Stagemon, Monitor A, and Foyer: both TRACT System Calibration and Feedback Hunter

Other listed devices with a recoverable on/off state are saved on. A missing preset label means no name was recoverable from the stored state; it does not mean the plugin lacks parameters.

---

## Audio Track Inventory

Port notation reflects saved Ableton display labels: `M…` is `AudioIn/External/M…` or `AudioOut/External/M…`, and `S…` is the equivalent stereo-pair external target. `Group` and `Main` are Ableton internal destinations.

| Track | Group | Input | Output | Ordered device chain |
|-------|-------|-------|--------|----------------------|
| Kick In | Kick Drum | 1 [M0] | Group | StudioVerse Audio Effects — `MercyGate Church Kick Out` → CLA Drums — `MG Kick In` |
| Kick Out | Kick Drum | 2 Kick Out [M1] | Group | StudioVerse Audio Effects — `MercyGate Church Kick Out` → CLA Drums — `MG Kick Out` |
| Snare Top | Snare Drum | 3 Snare Top [M2] | Group | — |
| Snare Bottom | Snare Drum | 4 Snare Bottom [M3] | Group | SSLChannel — `Snare Drum` |
| Tom 8 | Toms | 5 Tom 8 [M4] | Group | StudioVerse Audio Effects — `MercyGate Church Tom 8` |
| Tom 10 | Toms | 6 Tom 10 [M5] | Group | StudioVerse Audio Effects — `MercyGate Church Tom 8` |
| Tom 12 | Toms | 7 Tom 12 [M6] | Group | StudioVerse Audio Effects — `MercyGate Church Tom 8` |
| Tom 16 | Toms | 8 Tom 16 [M7] | Group | StudioVerse Audio Effects — `MercyGate Church Tom 8` |
| Overhead R | Overheads | 9 Overhead R [M8] | Group | — |
| Overhead L | Overheads | 10 Overhead L [M9] | Group | — |
| HiHat | — | 42 HiHat [M41] | 42 HiHat Processed [M41] | Primary Source Expander → CLA Drums — `MG OH Stereo Bus` |
| Bass | — | 11 Bass [M10] | 7 Bass [M6] | StudioVerse Audio Effects — `MercyGate Church DI Bass` |
| E Gtr 1 | — | 1 [M0] | Main | — |
| E Gtr 2 | — | 21/22 EG2 [S10] | 17/18 EG2 [S8] | CLA Guitars |
| Keys | — | 45/46 Keys [S22] | 21/22 Keys [S10] | Key Detector → Curves AQ Live → Greg Wells PianoCentric — `GW Clear Piano` |
| Acoustic | — | 12 Acoustic [M11] | 8 Acoustic [M7] | Curves AQ Live → CLA Guitars — `Acoustic - Strumbolina` |
| FL1 | Vox | 13 FL1 [M12] | 9 FL1 [M8] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL2 | Vox | 14 FL2 [M13] | 10 FL2 [M9] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL3 | Vox | 15 FL3 [M14] | 11 FL3 [M10] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL4 | Vox | 16 FL4 [M15] | 12 FL4 [M11] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL5 | Vox | 17 FL5 [M16] | 13 FL5 [M12] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL6 | Vox | 18 FL6 [M17] | 14 FL6 [M13] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| FL7 | Vox | 19 FL7 [M18] | 15 FL7 [M14] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| JD Vox | Vox | 23 JD Vox [M22] | 23 PD Vox [M22] | Waves Tune Real-Time — `Tight Correction C Major` → StudioVerse Audio Effects — `MercyGate Church Female Vox` |
| VOX Harmonics | — | 29 Vox Harmonics [M28] | 19 Vox Harmonics [M18] | Waves Harmony — `Stereo Double Tracking` |
| Vox Reverb | — | Post FX | Main | — |
| LV | — | 24 LV [M23] | Main | — |
| Pastor | — | 26 Pastor [M25] | Main | Curves AQ Live |
| HDST 2 | — | 25 HDST 2 [M24] | Main | — |
| Choir L | Choir | 31 Choir L [M30] | Group | — |
| Choir C | Choir | 32 Choir C [M31] | Group | — |
| Choir R | Choir | 33 Choir R [M32] | Group | — |
| Click | — | 43 Click [M42] | Main | — |
| Guide | — | 44 Guide [M43] | Main | — |
| Crowd L | Crowd | 35 Crowd L [M34] | Group | — |
| Room M | Crowd | 40 Room Measure [M39] | Group | — |
| Crowd R | Crowd | 36 Crowd R [M35] | Group | — |
| Broadcast Master | — | 47/48 Broadcast Audio [S23] | 47/48 BCast Processed [S23] | Abbey Road TG Mastering Chain — `MG Abbey Mastering Default` → L4 Ultramaximizer — `Smooth Impact` → WLM — `YouTube` |
| Stereo A | — | 1 [M0] | Main | TRACT System Calibration → Feedback Hunter |
| Stagemon | — | 1 [M0] | Main | TRACT System Calibration → Feedback Hunter |
| Monitor A | — | 1 [M0] | Main | TRACT System Calibration → Feedback Hunter |
| Foyer | — | 1 [M0] | Main | TRACT System Calibration → Feedback Hunter |
| A-Reverb (Return) | — | 1/2 [S0] | Main | Reverb — `Reverb Default.adv` |
| B-Delay (Return) | — | 1/2 [S0] | Main | Delay — `Dotted Eighth Note.adv` |

## Group-Track Inventory

| Group | Ordered device chain |
|-------|----------------------|
| Kick Drum | CLA Drums — `Kick - Rock 2` |
| Snare Drum | StudioVerse Audio Effects — `Full Reset` → CLA Drums — `Snare - Pop 2` |
| Toms | CLA Drums — `MG Toms Stereo Bus` |
| Overheads | Primary Source Expander → CLA Drums — `MG OH Stereo Bus` |
| Vox | — |
| Choir | Curves AQ Live → StudioVerse Audio Effects — `Angelic Choir` |
| Crowd | Q10 → StudioVerse Audio Effects — `Male Choir` |

The Main track has no devices reported.

---

## Routing and Verification Limits

The saved external-port numbers are evidence of Ableton's configured I/O targets, but the `.als` XML does not prove that:

- Those targets are mapped to Dante Virtual Soundcard channels
- They correspond one-for-one to the intended DM7 Outboard plugin outputs and inputs
- Audio is currently passing
- Plugin binaries, licenses, or all Waves preset assets are available on the processing Mac

Saved preset labels and opaque processor-state blobs are recoverable. Full plugin-specific numeric parameters, current rendered state, and actual parameter behavior require opening the set on the matching Ableton/Waves system.

User confirmation establishes the current topology: 24 channels leave the DM7 through Outboard plugin outputs, enter MG-AVL-Ableton over Dante, and return from Ableton monitoring outputs into DM7 Outboard plugin inputs over those Dante ports. The older interpretation that Ableton received stage-box inputs directly is obsolete. The Dante XML confirms 27 active MG-AVL-Ableton→DM7 return subscriptions, but it does not contain the exact per-channel DM7 Outboard route map.

---

## Outstanding Questions

| Classification | Question |
|----------------|----------|
| **Technical precision, non-blocking** | What is the exact DM7 Outboard plugin source/destination mapping for the 24 Dante channels? |
| **Outside static exports; live/onsite confirmation required** | Do the Waves plugin binaries/presets load identically at runtime, and what exact numeric values are active inside each opaque processor-state blob? |

There are **no questions blocking the BLU-100 line diagram**. The BLU-100 DSP chain and analog Rio-to-BLU-to-speaker path are confirmed independently of the Ableton files.

---

## Related Documents

- [DM7 Processing](dm7-processing.md) — Console-side processing and cross-reference
- [Audio Routing](routing.md) — Dante, analog, and insert routing
- [Dante Routing](dante-routing.md) — Current return subscriptions
- [BLU-100 Processing](blu100-processing.md) — Complete Main PA and choir path
