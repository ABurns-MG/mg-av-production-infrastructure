# BSS London BLU-100 Processing – Main Sanctuary

> **Current evidence:** 2026-12-06 Dante/DM7 snapshots + user-confirmed physical routing
> **Detailed DSP provenance:** External historical BSS Audio Architect transcription from `Newburns Mercy Gate Sanctuary 20221030.audioarchitect` (2022 project; not in repo)
> **DSP Address:** 10.0.250.98  
> **Last Updated:** 2026-12-05

---

## Role in the System

The BSS Soundweb London BLU-100 is the analog processing stage between the Yamaha Rio3224-D2 outputs and the Main Sanctuary house arrays, subwoofers, and portable choir monitors. It is not connected to the Dante or AES audio path: the DM7 sends the required buses over Dante to the Rio3224, and the Rio3224 converts those channels to analog XLR outputs for the BLU-100.

Six BLU-100 output zones were described by the external 2022 project transcription:

- Three full-range array zones: Left, Center, and Right
- One subwoofer zone: Subs
- Two independent choir-monitor zones: Monitor A and Monitor B

## Evidence Classification

| Classification | Confirmed evidence |
|----------------|-------------------|
| **External historical transcription** | BLU-100 card layout, six-zone block order, filter frequencies, PEQ values, compressor/limiter values, gain, delay, and L/R combiner topology transcribed from the external 2022 BSS Audio Architect project; this is not independently current repo evidence |
| **Dante export confirmed** | `dante-20261206.xml` confirms DM7 TX 135–136 and 143–144 subscribed to Rio3224 RX 1–4, plus the current Ableton/Dante source and return maps; device name `Y001-Yamaha-Rio3224-D2-25e264` |
| **User confirmed** | Analog XLR route from Rio3224 outputs 1–4 into BLU-100 Card A; JBL VRX932LAP / VRX918SP and Alto TX410 physical destinations; temporary choir use case; `STAGEMON` Matrix 5 → DM7 TX 132 → Rio3224 RX/output 16 → active Meyer speaker |
| **Repository statement superseded** | Prior descriptions of Rio outputs 1–2 feeding the Main PA directly and outputs 3–4 feeding generic wedges |
| **Unresolved** | Exact BSS filter-family/slope names; active Meyer model, cabinet count, and exact connector labeling; not the other BLU-100 chain parameters |

> **Provenance limitation:** The external `.audioarchitect` file was 142,821 bytes at the last metadata read, but its OneDrive cloud placeholder could not be content-hashed in this environment. No copy or sanitized DSP export was added to the repository. Therefore the detailed 2022 DSP values below are an attributed historical transcription, while the current physical/Dante path is separately supported by current evidence. Revalidate in BSS Audio Architect before treating a DSP parameter as live/current.

---

## Historical 2022 Hardware Card Layout

| Slot | Card | Channels | Use |
|------|------|----------|-----|
| 0 | Analog Input Card A | 4 of 4 | Main Left, Main Right, Mon. A, Mon. B |
| 1 | Analog Input Card B | 0 of 4 | Installed; unwired/spare |
| 2 | Analog Input Card C | 0 of 4 | Installed; unwired/spare |
| 3 | Analog Output Card D | 4 of 4 | Left Array, Center Array, Right Array, Subs |
| 4 | Analog Output Card E | 2 of 4 | Mon. A, Mon. B; channels 3–4 spare |

The Rio3224-D2 analog outputs reach the BLU-100 as follows:

| DM7 Bus | Rio3224 Output | BLU-100 Input | BLU-100 Zone |
|---------|----------------|---------------|--------------|
| ST A Left | Analog output 1 | Card A input 1 | Main Left |
| ST A Right | Analog output 2 | Card A input 2 | Main Right |
| Mon A / Choir Monitor A | Analog output 3 | Card A input 3 | Mon. A |
| Mon B / Choir Monitor B | Analog output 4 | Card A input 4 | Mon. B |

---

## Signal Flow

### Main L/R and Summed Center/Subsystem Feeds

1. Main Left enters Card A, passes through a **-6 dB trim**, then feeds the Left Array processing chain and a two-input Combiner.
2. Main Right enters Card A, passes through a **-6 dB trim**, then feeds the Right Array processing chain and the same two-input Combiner.
3. The Combiner sums Main Left + Main Right into a signal named **Mains**.
4. The Mains signal splits to the Center Array chain and the Subs chain.

### Choir Monitor Feeds

Mon. A and Mon. B are separate mono sends. Each Card A input feeds its own complete BLU-100 processing chain and a dedicated Card E output; they do not feed the house-array or subwoofer zones.

---

## Common Processing Order

All six zones use the same block order:

```text
Analog input
  → High-pass filter (HPF)
  → Low-pass filter (LPF)
  → Parametric EQ (PEQ)
  → Compressor
  → Gain
  → Delay
  → Limiter
  → Analog output card
```

## Per-Zone Parameters – External Historical 2022 Transcription

| Zone | Input / Source | Output | HPF | LPF | PEQ | Compressor | Gain | Delay | Limiter |
|------|----------------|--------|-----|-----|-----|------------|------|-------|---------|
| Left Array | Main Left, after -6 dB trim | Card D / Left Array | 90 Hz | 20 kHz (configured value; behavior unverified) | 7 bands: +4 dB @ 100 Hz; -7 dB @ 175 Hz; -5 dB @ 340 Hz; -3 dB @ 630 Hz; -3 dB @ 1.5 kHz; -2 dB @ 2.69 kHz; -3 dB @ 13 kHz | 3.01:1 ratio; 0 dB threshold | -2 dB | 0.255 ms | +10 dB threshold |
| Center Array | Mains combiner (L+R) | Card D / Center Array | 90 Hz | 20 kHz (configured value; behavior unverified) | 7 bands: +4 dB @ 100 Hz; -7 dB @ 175 Hz; -5 dB @ 340 Hz; -3 dB @ 630 Hz; -3 dB @ 1.5 kHz; -2 dB @ 2.69 kHz; -3 dB @ 13 kHz | 3.01:1 ratio; 0 dB threshold | 0 dB | 0.255 ms | +10 dB threshold |
| Right Array | Main Right, after -6 dB trim | Card D / Right Array | 90 Hz | 20 kHz (configured value; behavior unverified) | 7 bands: +4 dB @ 100 Hz; -7 dB @ 175 Hz; -5 dB @ 340 Hz; -3 dB @ 630 Hz; -3 dB @ 1.5 kHz; -2 dB @ 2.69 kHz; -3 dB @ 13 kHz | 3.01:1 ratio; 0 dB threshold | -2 dB | 0.255 ms | +10 dB threshold |
| Subs | Mains combiner (L+R) | Card D / Subs | 40 Hz | 90 Hz | 3 bands: -4 dB @ 40 Hz; -4 dB @ 58 Hz; +3 dB @ 75 Hz | 3.01:1 ratio; 0 dB threshold | 0 dB | 0 ms | +10 dB threshold |
| Mon. A | Card A / Mon. A | Card E / Mon. A | 50 Hz | 20 kHz | Flat; no PEQ cuts | 3.01:1 ratio; 0 dB threshold | 0 dB | 0 ms | +10 dB threshold |
| Mon. B | Card A / Mon. B | Card E / Mon. B | 50 Hz | 20 kHz | Flat; no PEQ cuts | 3.01:1 ratio; 0 dB threshold | 0 dB | 0 ms | +10 dB threshold |

### Physical Destinations

| BLU-100 Output | Destination |
|----------------|-------------|
| Left Array | JBL VRX932LAP, left triple-hung array position (one BLU-100 zone) |
| Center Array | JBL VRX932LAP, center triple-hung array position (one BLU-100 zone) |
| Right Array | JBL VRX932LAP, right triple-hung array position (one BLU-100 zone) |
| Subs | 2× JBL VRX918SP, flown directly behind the center array |
| Mon. A | Portable Alto Professional TX410, 350 W, 10-inch powered speaker |
| Mon. B | Portable Alto Professional TX410, 350 W, 10-inch powered speaker |

The Alto TX410 speakers are temporary choir monitors. They are plugged in only when the choir is singing.

---

## End-to-End Main Sanctuary Audio Diagram

The physical/Dante paths and destinations in this diagram are supported by 2026-12-06 evidence and user confirmation. The BLU-100 processing-node details are derived from the external 2022 historical transcription described above; they are not independent evidence of the currently loaded DSP configuration.

```mermaid
flowchart TD
	subgraph SOURCES["Sources"]
		WIRELESS["Shure ULXD4Q<br/>Wireless microphones"]
		INSTRUMENTS["Instruments<br/>Physical XLR / 1/4-inch cables"]
		MEDIA["Dante-networked Mac Minis<br/>Spotify + ProPresenter"]
	end

	subgraph INPUTS["Dante Stage Inputs"]
		RIO32["Yamaha Rio3224-D2<br/>32-channel stage box"]
		RIO16["Yamaha Rio1608-D2<br/>16-channel stage box"]
		DANTE["Dante network"]
	end

	DM7["Yamaha DM7<br/>with CS-R10 control surface"]
	ABLETON["Mac Mini, 32 GB<br/>Ableton Live + Waves plugins"]
	KLANG["KLANG :konductor<br/>IEM system"]
	IEM_AVIO["12× Audinate AVIO-DAO2"]
	IEMS["Musicians' IEMs"]

	subgraph DM7_BRANCHES["DM7 Output Branches"]
		BROADCAST["Broadcast Audio chain<br/>See existing broadcast documentation"]
		PROGRAM["DM7 Omni 1/2 (MT3/MT4)<br/>Analog XLR → SE-3200"]
		ROOM["Dante TX 63/64 → AVIO-DAO2<br/>00:1D:C1:54:69:92 → Apollo Twin<br/>→ Yamaha HS7 Broadcast Room"]
		FOYER["70V Foyer speakers<br/>Existing documented branch"]
		MEYER["STAGEMON Matrix 5<br/>DM7 TX 132 → Rio RX/output 16<br/>Active Meyer speaker"]
		RIO_OUT["Rio3224-D2 analog outputs"]
	end

	subgraph BLU["BSS London BLU-100 · 10.0.250.98"]
		CARD_A["Analog Input Card A"]
		TRIM_L["Main Left<br/>-6 dB trim"]
		TRIM_R["Main Right<br/>-6 dB trim"]
		COMBINER["2-input Combiner<br/>Mains = L + R"]
		LEFT["Left Array chain<br/>HPF + LPF + PEQ + Comp<br/>Gain + Delay + Limiter"]
		CENTER["Center Array chain<br/>HPF + LPF + PEQ + Comp<br/>Gain + Delay + Limiter"]
		RIGHT["Right Array chain<br/>HPF + LPF + PEQ + Comp<br/>Gain + Delay + Limiter"]
		SUBS["Subs chain<br/>40 Hz / 90 Hz<br/>PEQ + Comp + Limiter"]
		MON_A["Mon. A chain<br/>HPF + LPF + Comp + Limiter"]
		MON_B["Mon. B chain<br/>HPF + LPF + Comp + Limiter"]
		CARD_D["Analog Output Card D"]
		CARD_E["Analog Output Card E"]
	end

	LEFT_PA["JBL VRX932LAP<br/>Left Array"]
	CENTER_PA["JBL VRX932LAP<br/>Center Array"]
	RIGHT_PA["JBL VRX932LAP<br/>Right Array"]
	SUB_PA["2× JBL VRX918SP<br/>Flown behind center"]
	ALTO_A["Alto TX410 A<br/>Temporary choir monitor"]
	ALTO_B["Alto TX410 B<br/>Temporary choir monitor"]

	WIRELESS --> DANTE
	INSTRUMENTS --> RIO32
	INSTRUMENTS --> RIO16
	MEDIA --> DANTE
	RIO32 -->|"Dante / 32 TX + 24 RX"| DM7
	RIO16 -->|"Dante / 16 TX + 8 RX"| DM7
	DANTE --> DM7

	DM7 -->|"20 DM7-sourced Ableton RX channels"| ABLETON
	RIO32 -->|"7 direct Rio3224 RX subscriptions"| ABLETON
	RIO16 -->|"11 direct Rio1608 RX subscriptions"| ABLETON
	WIRELESS -->|"1 direct HDST-1 subscription"| ABLETON
	ABLETON -->|"27 active TX-to-DM7 subscriptions"| DM7
	DM7 -->|"Dante mixes"| KLANG
	KLANG --> IEM_AVIO
	IEM_AVIO --> IEMS

	DM7 --> BROADCAST
	BROADCAST --> PROGRAM
	BROADCAST --> ROOM
	DM7 --> FOYER
	DM7 -->|"STAGEMON TX 132"| RIO_OUT
	RIO_OUT -->|"RX/output 16"| MEYER

	DM7 -->|"Main L/R + Choir Mon A/B via Dante"| RIO_OUT
	RIO_OUT -->|"Analog XLR 1-2: Main L/R"| CARD_A
	RIO_OUT -->|"Analog XLR 3-4: Mon A/B"| CARD_A

	CARD_A -->|"Main Left"| TRIM_L
	CARD_A -->|"Main Right"| TRIM_R
	TRIM_L --> LEFT
	TRIM_R --> RIGHT
	TRIM_L --> COMBINER
	TRIM_R --> COMBINER
	COMBINER --> CENTER
	COMBINER --> SUBS
	CARD_A -->|"Mon. A"| MON_A
	CARD_A -->|"Mon. B"| MON_B

	LEFT --> CARD_D
	CENTER --> CARD_D
	RIGHT --> CARD_D
	SUBS --> CARD_D
	MON_A --> CARD_E
	MON_B --> CARD_E

	CARD_D --> LEFT_PA
	CARD_D --> CENTER_PA
	CARD_D --> RIGHT_PA
	CARD_D --> SUB_PA
	CARD_E --> ALTO_A
	CARD_E --> ALTO_B
```

The BLU-100 receives analog audio only on this path. Its 10.0.250.98 address is for management/control, not for carrying the Main Sanctuary audio shown in the diagram.

---

## Open Items

1. **Filter topology and state:** The BLU-100 project file was not available in the December 2026 snapshot environment. Earlier external-file analysis of the 2022 project found numeric Filter Type and Slope Type codes without a confirmed filter-family mapping. Exact HPF/LPF topology (Bessel, Butterworth, Linkwitz-Riley, or other), slope/order, and active/bypass behavior must be verified in BSS Audio Architect. The configured 20 kHz LPF values are retained only as historical transcription; no bypass or attenuation conclusion is documented.
2. **Meyer Sound stage-speaker route:** The user-confirmed 2026-12-06 path is DM7 Matrix 5 `STAGEMON` → DM7 Dante TX 132 → Rio3224 RX/output 16 → an active Meyer speaker. Do not infer a separate amplifier. The saved offline Matrix 5 contributions are documented in [DM7 Channel Map](dm7-channel-map.md); active-speaker model, cabinet count, and exact connector labeling remain onsite items. This branch is separate from the BLU-100 Main PA and choir-monitor paths.

The physical Rio3224→BLU-100→JBL/Alto path is current/user-supported. The detailed card layout and six-zone DSP settings above remain historical 2022 transcription pending an independent current Audio Architect check; filter-family/slope/state are additionally unresolved.

---

## Related Documents

- [DM7 Processing](dm7-processing.md) — Console-side processing
- [Output Zones](output-zones.md) — Physical output destinations and corrections
- [Dante Routing](dante-routing.md) — DM7-to-Rio network subscriptions
- [Ableton Template Analysis](ableton-template-analysis.md) — Saved outboard processing configuration
- [Broadcast Audio Flow](../../../diagrams/mermaid/broadcast-audio-flow.md) — Detailed broadcast branch
