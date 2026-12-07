# BSS London BLU-100 Processing – Main Sanctuary

> **Current source:** `MG-20261206.audioarchitect`
> **Snapshot date:** 2026-12-06
> **SHA-256:** `C3F565E1F929B67205ED69A41A39F2C3FFADD83590135588789A3FBCE2A4EE96`
> **Device:** BSS Soundweb London BLU-100
> **Management address:** 10.0.250.98
> **Detailed extraction:** [BLU-100 2026 Snapshot](blu100-snapshot-20261206.md)

---

## Evidence and Confidence

| Classification | Evidence |
|----------------|----------|
| **Current exported DSP state** | Wiring, cards, block order, filter/PEQ/dynamics/gain/delay settings, bypasses, and labels decoded from the 2026-12-06 Audio Architect export |
| **Current file status** | Header identifies Audio Architect file version 2.55.4.9 and BLU-100 class 301; export was compiled with 0 errors, warning level 0, result 26%, and 250 µs reported latency |
| **Physical path** | User-confirmed: Rio3224 analog XLR outputs 1–4 feed BLU-100; BLU-100 outputs feed JBL VRX932LAP L/C/R, 2× JBL VRX918SP, and 2× Alto TX410 |
| **Limitation** | A compiled offline design export does not by itself prove the project was loaded on the live BLU-100 at capture time |
| **Unknown semantics** | Limiter activity and compressor gain-reduction meter fields remain opaque raw state; they are not described as current audible activity |

The older `Newburns Mercy Gate Sanctuary 20221030.audioarchitect` is no longer the source for current DSP values. Differences are listed under [Changes from the 2022 Transcription](#changes-from-the-2022-transcription).

---

## Hardware and Card Layout

| Slot | Card | Current labels/use |
|------|------|--------------------|
| 0 | Analog Input Card A | 1 Main Left, 2 Main Right, 3 Mon. A, 4 Mon. B |
| 1 | Analog Input Card B | 4 installed channels; all unwired |
| 2 | Analog Input Card C | 4 installed channels; all unwired |
| 3 | Analog Output Card D | 1 Left Array, 2 Center Array, 3 Right Array, 4 Subs |
| 4 | Analog Output Card E | 1 Mon. A, 2 Mon. B; channels 3–4 `No Name`/unwired |

---

## Current Signal Flow

```text
Card A / Main Left
  → P44 Trim (-4 dB)
  → split ──→ Left Array chain
            └→ Combiner P8 “Mains”

Card A / Main Right
  → P45 Trim (-4 dB)
  → split ──→ Right Array chain
            └→ Combiner P8 “Mains”

Combiner P8 (Mains, both inputs On)
  → split ──→ Center Array chain
            └→ Subs chain

Card A / Mon. A → Monitor A chain → Card E / Mon. A
Card A / Mon. B → Monitor B chain → Card E / Mon. B
```

### Current Processing Order

- **Left / Center / Right / Subs:** HPF → LPF → 12-band PEQ → Compressor → Gain → Delay → Limiter → Card D
- **Mon. A / Mon. B:** Compressor → HPF → LPF → 12-band PEQ → Gain → Delay → Limiter → Card E

Meter P47 taps the Left Array after its limiter; meter P25 taps Subs after its limiter.

---

## Current Zone Parameters

Filter values below use the export's decoded frequency scale. Current filter type raw/value strings are preserved where meaningful:

- Type 8 = `24 L-R`
- Type 6 = `24 But`

| Zone | HPF | LPF | PEQ | Compressor | Gain | Delay | Limiter |
|------|-----|-----|-----|------------|------|-------|---------|
| Left Array | 80 Hz, 24 dB/oct L-R, bypass Off | 19,999.954 Hz, 24 dB/oct L-R, bypass Off | +0.72 dB @ 101.517 Hz; -8.40 dB @ 278.674 Hz; +1.20 dB @ 332.176 Hz; 9 remaining gains 0 dB | Bypassed; threshold 0 dB; 3.0099:1; attack 1 ms; release 100 ms; makeup 0 dB | -4 dB, unmuted | 0.255 ms (decoded as ms/1000) | +10 dB; attack 0.5 ms; release 200 ms |
| Center Array | 80 Hz, 24 dB/oct L-R, bypass Off | 19,999.954 Hz, 24 dB/oct L-R, bypass Off | Same as Left | Bypassed; same dynamics settings as Left | -8 dB, unmuted | 0.255 ms (decoded as ms/1000) | +10 dB |
| Right Array | 80 Hz, 24 dB/oct L-R, bypass Off | 19,999.954 Hz, 24 dB/oct L-R, bypass Off | Same as Left | Bypassed; same dynamics settings as Left | -4 dB, unmuted | 0.255 ms (decoded as ms/1000) | +10 dB |
| Subs | 30 Hz, 24 dB/oct L-R, bypass Off | 80 Hz, 24 dB/oct L-R, bypass Off | +4.08 dB @ 67.386 Hz, Q 10; all remaining gains 0 dB | Bypassed; threshold 0 dB; 3.0099:1; attack 1 ms; release 5 ms; makeup 0 dB | 0 dB, unmuted | 0 ms | +10 dB |
| Mon. A | 50 Hz, 24 dB/oct Butterworth, bypass Off | 19,999.954 Hz, 24 dB/oct Butterworth, bypass Off | 12 neutral bands | Active; threshold 0 dB; 3.0099:1; attack 1 ms; release 100 ms; makeup 0 dB | 0 dB, unmuted | 0 ms | +10 dB |
| Mon. B | Same as Mon. A | Same as Mon. A | 12 neutral bands | Active; same settings as Mon. A | 0 dB, unmuted | 0 ms | +10 dB |

Input trims P44/P45 are both -4 dB and normal polarity.

### Array PEQ Detail (Identical L/C/R)

| Band | Decoded state |
|------|---------------|
| 1 | +0.72 dB @ 101.517 Hz, Q 5.000, Bell |
| 2 | -8.40 dB @ 278.674 Hz, Q 2.111, Bell |
| 3 | 0 dB @ 214.137 Hz, Q 24.476, Bell |
| 4 | +1.20 dB @ 332.176 Hz, Q 4.472, Bell |
| 5 | 0 dB @ 1499.999 Hz, High Shelf |
| 6 | 0 dB @ 1071.132 Hz, Q 2.000, Bell |
| 7 | 0 dB @ 1000 Hz, Q 10.000 |
| 8 | 0 dB @ 2693.190 Hz, Q 2.955 |
| 9 | 0 dB @ 7724.920 Hz, Q 2.000 |
| 10–12 | 0 dB @ 1000 Hz, Q 10.000 |

All six PEQ blocks are bypass Off, Bypass All Off, and Flatten Off. No band is marked bypassed.

---

## Physical Destinations

| BLU-100 Output | Destination |
|----------------|-------------|
| Left Array | JBL VRX932LAP, left triple-hung array position |
| Center Array | JBL VRX932LAP, center triple-hung array position |
| Right Array | JBL VRX932LAP, right triple-hung array position |
| Subs | 2× JBL VRX918SP, flown behind center |
| Mon. A | Portable Alto Professional TX410, 350 W, 10-inch powered speaker |
| Mon. B | Portable Alto Professional TX410, 350 W, 10-inch powered speaker |

The Alto TX410 monitors are plugged in only when the choir is singing.

---

## Changes from the 2022 Transcription

| Area | Historical 2022 | Current 2026 export |
|------|-----------------|---------------------|
| Main input trims | -6 dB | -4 dB |
| Array crossover | 90 Hz / 20 kHz | 80 Hz / 19,999.954 Hz; active 24 dB/oct Linkwitz-Riley |
| Array PEQ | Seven non-neutral bands | Twelve-band block with meaningful +0.72 @ 101.517, -8.40 @ 278.674, +1.20 @ 332.176 |
| Array gain | L/R -2 dB, C 0 dB | L/R -4 dB, C -8 dB |
| Array compressor | Active/unspecified bypass in old transcription | Saved bypass On |
| Subs crossover | 40/90 Hz | 30/80 Hz; active 24 dB/oct Linkwitz-Riley |
| Subs PEQ | -4 @ 40, -4 @ 58, +3 @ 75 | +4.08 @ 67.386 Hz, Q 10; remaining bands neutral |
| Subs compressor | Active/unspecified bypass in old transcription | Saved bypass On |
| Monitors | 50/20 kHz, flat; topology unresolved | 50/~20 kHz active 24 dB/oct Butterworth; flat 12-band PEQ |
| Monitor compressor order | Common chain after filters in old transcription | Compressor before HPF/LPF/PEQ; saved active |

Delay and limiter values remain consistent: array delay 0.255 ms, subs/monitors 0 ms, limiter threshold +10 dB.

---

## End-to-End Main Sanctuary Audio Diagram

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
		PROGRAM["DM7 BROADCST Matrix 3/4<br/>Omni 1/2 (MT3/MT4)<br/>Analog XLR → SE-3200"]
		ROOM["Dante TX 63/64 → AVIO-DAO2<br/>00:1D:C1:54:69:92 → Apollo Twin<br/>→ Yamaha HS7 Broadcast Room"]
		FOYER["70V Foyer speakers<br/>Existing documented branch"]
		MEYER["STAGEMON Matrix 5<br/>DM7 TX 132 → Rio RX/output 16<br/>Active Meyer speaker"]
		RIO_OUT["Rio3224-D2 analog outputs"]
	end

	subgraph BLU["BSS London BLU-100 · 2026-12-06 export"]
		CARD_A["Analog Input Card A"]
		TRIM_L["Main Left<br/>-4 dB trim"]
		TRIM_R["Main Right<br/>-4 dB trim"]
		COMBINER["P8 Combiner 'Mains'<br/>L + R, inputs On"]
		LEFT["Left Array<br/>80 Hz/20 kHz L-R<br/>PEQ → Comp bypass → -4 dB<br/>Delay → Limiter"]
		CENTER["Center Array<br/>80 Hz/20 kHz L-R<br/>PEQ → Comp bypass → -8 dB<br/>Delay → Limiter"]
		RIGHT["Right Array<br/>80 Hz/20 kHz L-R<br/>PEQ → Comp bypass → -4 dB<br/>Delay → Limiter"]
		SUBS["Subs<br/>30/80 Hz L-R<br/>PEQ → Comp bypass<br/>Delay 0 → Limiter"]
		MON_A["Mon. A<br/>Comp active → 50/20 kHz But<br/>flat PEQ → Limiter"]
		MON_B["Mon. B<br/>same as Mon. A"]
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

	DM7 --> PROGRAM
	DM7 --> ROOM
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

The BLU-100 receives analog audio only on this path. Its 10.0.250.98 address is management/control, not an audio transport.

---

## Open Items and Raw-State Limits

1. **Live-load status:** the export is compiled with 250 µs reported latency, but the file alone cannot prove that this exact design is loaded/running on the BLU-100.
2. **Limiter/compressor activity meters:** saved activity/state fields remain opaque Base64-style raw values; do not infer current gain reduction from them.
3. **Meyer endpoint details:** model, cabinet count, and exact Rio connector labeling remain onsite.
4. **Stale internal labels:** some internal output signal names still say `Center Mid/High` or `Side Mid/High`; current wire-dock labels and output-card labels are used for routing.
5. **Unresolved internal object:** the class-321 address-255 object is present but not user-routed; purpose is not decoded.

---

## Related Documents

- [BLU-100 2026 Snapshot](blu100-snapshot-20261206.md) — Sanitized extraction/provenance
- [DM7 Processing](dm7-processing.md) — Console-side processing
- [Output Zones](output-zones.md) — Physical output destinations and corrections
- [Dante Routing](dante-routing.md) — DM7-to-Rio network subscriptions
- [Ableton Template Analysis](ableton-template-analysis.md) — Saved outboard processing configuration
- [Broadcast Audio Flow](../../../diagrams/mermaid/broadcast-audio-flow.md) — Detailed broadcast branch
