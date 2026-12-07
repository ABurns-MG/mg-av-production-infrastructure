# Main Sanctuary – Output Zones & Signal Flow

> **Source:** DM7 Editor AppData + `dante-20261206.xml` + `MG-20261206.audioarchitect` + user clarifications
> **Last Updated:** 2026-12-06

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        YAMAHA DM7 CONSOLE                           │
│                    (Clock Master · FOH · Broadcast)                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  OUTPUTS:                                                           │
│  ├── ST A L/R ─── Rio3224 RX 1-2 ─── BLU-100 ── JBL Arrays/Subs    │
│  ├── Mon A/B ──── Rio3224 RX 3-4 ─── BLU-100 ── Alto TX410 Choir   │
│  ├── BROADCST L/R ─── DM7 Omni 1/2 (MT3/MT4) XLR → SE-3200         │
│  ├── FOYER ─────────── Omni XLR Out ───── Crown CDi 1000 (70V)    │
│  ├── SptfyOnl L/R ──── (patches to Foyer/BCast in preservice)     │
│  ├── STAGEMON Matrix 5 → DM7 TX 132 → Rio RX 16 → active Meyer      │
│  ├── REFMONL/R ─────── (Reference monitors at FOH position)       │
│  ├── ProP SPK ──────── (ProPresenter confidence speaker)           │
│  ├── IEM System ────── KLANG-IEM ──────── 12× AVIO-DAO2 ── IEMs  │
│  ├── Allen & Heath ──── ME-1 Backup IEM system                     │
│  └── Cam10Mic In ────── SE-3200 Audio Out 1 ── Omni In            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Zone 1: FOH (Front of House) Main PA

| Parameter | Value |
|-----------|-------|
| **Console Bus** | ST A (Stereo A Left/Right) |
| **DM7 Channel** | 160–161 (Purple) |
| **Dante TX** | DM7 TX 135 (ST A L), TX 136 (ST A R) |
| **Dante RX** | Rio3224 RX 1, RX 2 |
| **Physical Output** | Rio3224-D2 analog outputs 1–2 → BSS London BLU-100 Analog Input Card A |
| **BLU-100 Processing (2026 export)** | Main L/R → -4 dB trims → Left/Right arrays; summed L+R → Center array and Subs; arrays 80 Hz/~20 kHz 24 dB/oct L-R, subs 30/80 Hz, compressors saved bypassed |
| **Speakers** | JBL VRX932LAP triple-hung L/C/R arrays; 2× JBL VRX918SP flown behind center |
| **Signal** | Full FOH mix — all sources summed via channel faders |

> **Correction:** This supersedes the prior simplified path that showed Rio3224 analog outputs 1–2 going directly to the Main PA amplifiers. The confirmed path includes the BSS London BLU-100 between the Rio3224 and the JBL powered loudspeakers. See [BLU-100 Processing](blu100-processing.md) for the current 2026-12-06 filter, EQ, dynamics, delay, and limiter extraction.

---

## Zone 2: Stage Monitors

### Choir Monitor A & B

| Parameter | Value |
|-----------|-------|
| **Console Bus** | Mon A, Mon B (Matrix buses) |
| **DM7 Channel** | 156 (Mon A), 157 (Mon B) — Orange |
| **Dante TX** | DM7 TX 143 (Mon A Stage), TX 144 (Mon B Stage) |
| **Dante RX** | Rio3224 RX 3, RX 4 |
| **Physical Output** | Rio3224-D2 analog outputs 3–4 → BLU-100 Analog Input Card A, Mon. A / Mon. B |
| **BLU-100 Output** | Analog Output Card E → Alto Professional TX410 powered monitors |
| **Speakers** | 2× Alto TX410 (350 W, 10-inch); portable, identical units |
| **Purpose** | Choir monitoring; speakers are plugged in only when the choir is singing |

> **Correction:** This supersedes the prior description of outputs 3–4 feeding generic stage-monitor wedges. Mon A and Mon B are processed independently by the BLU-100 and drive portable Alto TX410 choir monitors. The complete chains are documented in [BLU-100 Processing](blu100-processing.md).

### STAGEMON Bus

| Parameter | Value |
|-----------|-------|
| **Console Bus** | STAGEMON (Matrix 5) |
| **DM7 Channel** | 152 — Orange (2026-05-24 historical map) |
| **Dante TX/RX** | DM7 TX 132 → Rio3224 RX 16 |
| **Physical Output** | Rio3224 output 16 → active Meyer speaker |
| **Open endpoint details** | Exact Rio/output connector, active speaker model, and cabinet count pending onsite label check |
| **Purpose** | Separate stage monitor mix (potentially drum fill or side fill) |

User-confirmed and December 6-correlated path: Matrix 5 `STAGEMON` → DM7 Dante TX 132 → Rio3224 RX/output 16 → an active Meyer speaker. No separate amplifier is inferred. Saved Matrix 5 contributions are documented in [DM7 Channel Map](dm7-channel-map.md). The active speaker model, cabinet count, and exact Rio/output connector labeling remain onsite checks.

---

## Zone 3: In-Ear Monitors (IEM System)

### Primary: KLANG over Dante

| Parameter | Value |
|-----------|-------|
| **Processor** | KLANG-IEM (DiGiCo DMI DANTE 64@96z) |
| **Input Sources** | 56 channels from DM7, Rio3224, Rio1608, ULXD4Q wireless |
| **Output** | 32 TX channels → 12 AVIO-DAO2 adapters (stereo pairs) |
| **Latency** | 1 ms per AVIO adapter |
| **Capacity** | 16 personal mixes (12 active musicians) |

| IEM Adapter | Musician | KLANG TX |
|-------------|----------|----------|
| IEM1-FL5 | Front Line 5 | 9–10 |
| IEM2-BASS | Bass | 3–4 |
| IEM3-EG1 | Electric Guitar 1 | 5–6 |
| IEM4-EG2 | Electric Guitar 2 | 7–8 |
| IEM5-FL7 | Front Line 7 | 19–20 |
| IEM6-FL2 | Front Line 2 | 11–12 |
| IEM7-KEYS | Keys | 13–14 |
| IEM8-ACOUS | Acoustic | 15–16 |
| IEM11-FL1 | Front Line 1 | 21–22 |
| IEM13-FL6 | Front Line 6 | 17–18 |
| IEM14-FL3 | Front Line 3 | 27–28 |
| IEM16-FL4 | Front Line 4 | 31–32 |

### Backup: Allen & Heath ME-1 System

| Parameter | Value |
|-----------|-------|
| **Interface** | AllenHth-2182fc (Brooklyn II Dante card, 64 RX) |
| **Receives** | 40 channels from DM7 direct outs |
| **Purpose** | Backup IEM system if KLANG fails; overflow for >16 musicians |
| **Personal Mixers** | Allen & Heath ME-1 units (distributed via Cat5) |
| **IP** | 192.168.10.22 (static), VLAN 2 |

### DM7 IEM Support Buses

| DM7 Ch | Name | Purpose |
|--------|------|---------|
| 129–130 | Track IE L/R | Tracks IEM feed |
| 131–132 | IEM 4 L/R | Spare IEM mix 4 |
| 133 | CHOIRMON | Choir monitor mix |
| 135–136 | Inst Bus L/R | Instrument bus (to KLANG RX 55-56) |

---

## Zone 4: Broadcast (Livestream)

### Signal Path

```
DM7 BROADCST Bus (Ch 150-151)
	│
	├── DM7 Omni 1 / MT3 = Broadcast Left
	│   DM7 Omni 2 / MT4 = Broadcast Right
	│   │ Analog XLR
	│   ▼
	│   Datavideo SE-3200 Video Switcher
	│
	└── DM7 Dante TX 63/64
	    ▼
	    AVIO-DAO2 MAC 00:1D:C1:54:69:92
	    ▼
	    Universal Audio Apollo Twin
	    │ XLR
	    ▼
	    Yamaha HS7 Broadcast Room monitors
	│ User audio-delay control: 0 ms; internal processing delay unknown
	│ Audio embedded into program output
	▼
SDI Program Output → Livestream Encoder
	│
	├── Also: SDI → Blackmagic 40×40 (Input 13)
	│         → Teranex Minis (SDI→XLR de-embed)
	│         → Tesira Biamp → Hallway Zones
	│
	└── Livestream (YouTube/Facebook/etc.)
```

| Parameter | Value |
|-----------|-------|
| **Console Bus** | BROADCST (Matrix bus, stereo) |
| **Saved Matrix slots** | Matrix 3 = BROADCST; Matrix 4 = BROADCST; Matrix 5 = STAGEMON |
| **DM7 Channel** | 150–151 (Orange) |
| **Current Physical Output** | DM7 Omni 1 (MT3) = Broadcast Left; Omni 2 (MT4) = Broadcast Right |
| **Connection** | Analog XLR → SE-3200 audio input |
| **SE-3200 user delay** | 0 ms user-confirmed 2026-12-06; internal processing delay/polarity unknown |
| **Remote Mix** | Available via iPad in AVL Workroom (broadcast room) |

### Parallel Broadcast Room Monitor Feed

| Parameter | Value |
|-----------|-------|
| **Dante TX** | DM7 TX 63/64, Broadcast L/R |
| **Receiver** | BCast-Audio AVIO-DAO2, MAC `00:1D:C1:54:69:92`, RX 1/2 |
| **Analog path** | AVIO-DAO2 → Universal Audio Apollo Twin → XLR → Yamaha HS7 monitors |
| **Purpose** | Broadcast Room monitoring; separate from the SE-3200 program feed |

### Broadcast Processing Chain (via Ableton)

```
DM7 TX 61-62 "Pre BCast Audio L/R"
	→ MG-AVL-Ableton (processing: limiting, EQ, loudness)
	→ Ableton TX 47-48 "Broad L/R Processed"
	→ DM7 RX 81-82 "BCastRet" (DMXF snapshot channels 57-58)
	→ Mixed into BROADCST matrix bus
	→ BROADCST matrix → DM7 Omni 1/2 (MT3/MT4)
	→ Analog XLR → SE-3200

Parallel:
BROADCST matrix → DM7 Dante TX 63/64
	→ AVIO-DAO2 MAC 00:1D:C1:54:69:92
	→ Universal Audio Apollo Twin
	→ XLR → Yamaha HS7 Broadcast Room monitors
```

---

## Zone 5: Foyer

| Parameter | Value |
|-----------|-------|
| **Console Bus** | FOYER (Matrix bus) |
| **DM7 Channel** | 149 (Orange) |
| **Physical Output** | DM7 Omni Port (XLR out) |
| **Amplifier** | Crown CDi 1000, Channel A |
| **Speaker Type** | 70V distributed system |
| **Coverage** | Main Sanctuary foyer/lobby |

### Preservice Mode (Spotify Only)

During rehearsal, the Foyer zone switches to **SptfyOnl** (Ch 154-155) which feeds only Spotify music — no live audio from the sanctuary bleeds into public areas.

| Parameter | Value |
|-----------|-------|
| **Console Bus** | SptfyOnl (Matrix bus, stereo) |
| **DM7 Channel** | 154–155 (Orange) |
| **Source** | Spotify only (from Resolume-Mac-Studio TX 1-2) |
| **Switching** | Currently manual patch change on DM7 output port |
| **Future** | Planned: User Defined Key or scene recall for one-button switching |

---

## Zone 6: Hallways (via Tesira Biamp)

### Signal Path

```
SE-3200 SDI Program Output
	▼
Blackmagic Design 40×40 Distributor (Input 13)
	▼
Teranex Mini (SDI → 2ch XLR de-embed)
	▼
Tesira Biamp DSP
	▼
Multiple Hallway Zones (amplified speakers)
```

| Parameter | Value |
|-----------|-------|
| **Source** | SE-3200 program SDI output (includes broadcast audio + video) |
| **Distribution** | Blackmagic 40×40 SDI matrix, Input 13 |
| **De-embedding** | Teranex Mini converters (SDI → analog XLR) |
| **DSP** | Biamp Tesira (zone routing, EQ, level control) |
| **Zones** | Multiple hallway areas (details pending Tesira export) |
| **Content** | Same as broadcast — during preservice, receives SptfyOnl via output patch swap |

> **Pending:** Tesira Biamp `.tsc` export will provide full zone routing, DSP block layout, and Dante subscription details.

---

## Zone 7: Event Center (via Tesira Biamp)

| Parameter | Value |
|-----------|-------|
| **DSP** | Biamp Tesira (shared system with hallways) |
| **Details** | Pending Tesira export |

---

## Zone 8: Reference Monitors (FOH Position)

| Parameter | Value |
|-----------|-------|
| **Console Bus** | REFMONL, REFMONR (Matrix buses) |
| **DM7 Channel** | 158–159 (Orange) |
| **Purpose** | Near-field reference monitors at FOH mix position |
| **Output** | (TBD — likely direct analog out or Dante to powered monitors) |

---

## Zone 9: ProPresenter Speaker

| Parameter | Value |
|-----------|-------|
| **Console Bus** | ProP SPK (Matrix bus) |
| **DM7 Channel** | 153 (Orange) |
| **Purpose** | Confidence/announcement speaker in ProPresenter operator area |

---

## Camera Audio Input (Cam10Mic)

This is an **input** path, not an output zone, but documents how camera audio enters the system:

```
Canon R6 Mark II (handheld camera)
	│ HDMI out
	▼
Teradek Wireless Transmitter
	│ HDMI
	▼
Datavideo SE-3200 (Camera Input 10, HDMI)
	│ Audio Out Channel 1 (analog)
	▼
DM7 Omni Port Input → Ch 28 "Cam10Mic"
```

---

## Physical Media Input (FA AUX)

```
iPod / Phone / Portable Player
	│ 3.5mm headphone out
	▼
XLR-to-1/8" Adapter Cable
	▼
DM7 Omni Port Input → Ch 12 "FA AUX" / Ch 55-56 "FA L/R Aux"
```

---

## DM7 Omni Port Assignments Summary

The DM7 Omni port handles both input and output:

| Direction | Assignment | Signal |
|-----------|-----------|--------|
| **Input** | Ch 12 (FA AUX), Ch 55-56 (FA L/R Aux) | Physical media (iPod via XLR→1/8") |
| **Input** | Ch 28 (Cam10Mic) | SE-3200 Audio Out 1 (camera mic) |
| **Output** | Ch 149 (FOYER) | Foyer zone → Crown CDi 1000 Ch A |

---

## Output Port Summary

| Dante TX | DM7 Bus | Physical Destination | Zone |
|----------|---------|---------------------|------|
| 135–136 | ST A L/R | Rio3224 analog 1–2 → BLU-100 → JBL VRX932LAP / VRX918SP | House |
| 143–144 | Mon A/B | Rio3224 analog 3–4 → BLU-100 → 2× Alto TX410 | Stage / Choir |
| 132 | STAGEMON | Rio3224 RX/output 16 → active Meyer speaker | Stage / Meyer |
| — (Omni 1/2 MT3/MT4) | BROADCST L/R | DM7 analog XLR → SE-3200 | Broadcast |
| 1–30+ | Direct outs | AllenHth → ME-1 IEM | Backup IEM |
| Various | Mix sends | KLANG-IEM → 12× AVIO | Primary IEM |
| 65–66 | Inst Bus L/R | KLANG RX 55-56 | IEM (instrument bus) |
| — (Omni) | FOYER | Crown CDi 1000 Ch A | Foyer |

---

## Mermaid Diagram

```mermaid
flowchart TD
	DM7["DM7 Console"]

	subgraph House["FOH House PA"]
		STA["ST A L/R"] --> RIO_OUT["Rio3224 Analog Out 1-2"] --> BLU_MAIN["BLU-100<br/>L/C/R 80 Hz L-R<br/>Subs 30/80 Hz"]
		BLU_MAIN --> JBL["JBL VRX932LAP Arrays<br/>2× JBL VRX918SP"]
	end

	subgraph Stage["Choir Monitors"]
		MONA["Mon A/B"] --> RIO_MON["Rio3224 Analog Out 3-4"] --> BLU_MON["BLU-100<br/>Mon A/B Chains"]
		BLU_MON --> ALTO["2× Alto TX410<br/>Portable Choir Monitors"]
		STAGEMON["STAGEMON Matrix 5"] --> RIO_MEYER["DM7 TX 132 → Rio3224 RX 16"] --> MEYER["Active Meyer Speaker<br/>Model/connector pending"]
	end

	subgraph IEM["In-Ear Monitors"]
		KLANG["KLANG-IEM"] --> AVIO_IEM["12× AVIO-DAO2"] --> EARS["Musicians' IEMs"]
		AH["Allen & Heath"] --> ME1["ME-1 Units (Backup)"]
	end

	subgraph Broadcast["Broadcast + Hallways"]
		BCAST["BROADCST Bus"] --> OMNI_BC["DM7 Omni 1/2<br/>MT3/MT4"]
		OMNI_BC -->|"Analog XLR"| SE3200["SE-3200<br/>User delay 0 ms; internal unknown"]
		BCAST -->|"Dante TX 63/64"| AVIO_BC["AVIO-DAO2<br/>00:1D:C1:54:69:92"]
		AVIO_BC --> APOLLO["Apollo Twin"] --> HS7["Yamaha HS7<br/>Broadcast Room"]
		SE3200 --> STREAM["Livestream"]
		SE3200 --> BM["Blackmagic 40×40"]
		BM --> TERANEX["Teranex Mini"]
		TERANEX --> BIAMP["Tesira Biamp"]
		BIAMP --> HALLS["Hallway Zones"]
	end

	subgraph Foyer["Foyer Zone"]
		FOYER_BUS["FOYER Bus"] --> OMNI["DM7 Omni XLR"] --> CROWN["Crown CDi 1000 (70V)"]
	end

	DM7 --> STA
	DM7 --> MONA
	DM7 --> STAGEMON
	DM7 --> KLANG
	DM7 --> AH
	DM7 --> BCAST
	DM7 --> FOYER_BUS
```

---

## Related Documents

- [DM7 Channel Map](dm7-channel-map.md) — Full 144-channel list with sources
- [BLU-100 Processing](blu100-processing.md) — Current 2026-12-06 six-zone DSP extraction and end-to-end diagram
- [BLU-100 2026 Snapshot](blu100-snapshot-20261206.md) — Sanitized provenance, wiring, raw fields, and decode summary
- [Dante Routing](dante-routing.md) — Network-level subscriptions
- [Broadcast Sync](../broadcast/sync.md) — Current 0 ms user setting, historical 46 ms test, and open polarity/internal-delay validation
- [Dante Full Topology](../../../diagrams/mermaid/dante-full-topology.md) — Network diagram
