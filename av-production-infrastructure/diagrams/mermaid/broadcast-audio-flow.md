# Broadcast Audio Signal Flow – Main Sanctuary

## Full Broadcast Audio Path (DM7 → Ableton → DM7 → SE-3200)

```mermaid
flowchart LR
	subgraph STAGE["Stage Inputs"]
		MIC[Microphones<br/>FL1-5, Pastor, MC1]
		INST[Instruments<br/>Bass, EG1-2, Acoustic]
		DRUMS[Drums<br/>Kick, Snare, Rack 1-2, Floor Tom]
		KEYS[Keys<br/>Keys L/R, Keys 2 L/R]
		CROWD[Crowd Mics<br/>Crowd 1-2]
	end

	subgraph DM7_OUT["Y001-Yamaha-DM7-c9a984<br/>(Clock Master)"]
		DM7_MIX[DM7 Mixing Engine]
		DM7_DOUT[Dante TX<br/>Direct Outs]
	end

	subgraph DANTE_NET["Dante snapshot 2026-12-06"]
		D_SEND["MG-AVL receive latency<br/>not exported"]
		D_RETURN["DM7 receive setting<br/>5 ms — configured"]
	end

	subgraph ABLETON["MG-AVL-Ableton<br/>Ableton Live (DVS macOS)"]
		ABL_RX["39 subscribed RX<br/>20 DM7 + 18 Rio + 1 ULXD"]
		ABL_PROC["Plugin Processing<br/>181 ms — measured 2025-01-15"]
		ABL_IO["I/O + Buffers<br/>10.7 ms — measured 2025-01-15"]
		ABL_TX[27 active TX-to-DM7 returns<br/>Confirmed by current export]
	end

	subgraph DM7_IN["DM7 Return Path"]
		DM7_RX[DM7 Dante RX<br/>Processed Returns]
		DM7_BCAST["Broadcast Bus<br/>~1 ms specification-derived"]
	end

	subgraph SE3200["Datavideo SE-3200"]
		SE_AUD["DM7 Omni 1/2<br/>MT3/MT4 analog XLR"] --> SE_INPUT[SE-3200 Analog Input]
		SE_DELAY["User Audio Delay control<br/>0 ms — user confirmed 2026-12-06<br/>Internal processing delay unknown"]
		SE_PGM[PGM Output<br/>Sync pending current measurement]
	end

	subgraph BROADCAST_ROOM["Broadcast Room Monitor Path"]
		BR_AVIO["AVIO-DAO2<br/>00:1D:C1:54:69:92"]
		BR_APOLLO["Universal Audio<br/>Apollo Twin"]
		BR_HS7["Yamaha HS7<br/>Monitors"]
	end

	subgraph VIDEO_PATH["Video Pipeline (estimated 150-160 ms)"]
		CAM[Cameras] --> SE_VID["SE-3200 Video Processing<br/>Estimated, not directly remeasured"]
		SE_VID --> SE_PGM
	end

	MIC --> DM7_MIX
	INST --> DM7_MIX
	DRUMS --> DM7_MIX
	KEYS --> DM7_MIX
	CROWD --> DM7_MIX
	DM7_MIX --> DM7_DOUT
	DM7_DOUT --> D_SEND
	D_SEND --> ABL_RX
	ABL_RX --> ABL_IO
	ABL_IO --> ABL_PROC
	ABL_PROC --> ABL_TX
	ABL_TX --> D_RETURN
	D_RETURN --> DM7_RX
	DM7_RX --> DM7_BCAST
	DM7_BCAST -->|"Broadcast L/R"| SE_AUD
	DM7_BCAST -->|"Dante TX 63/64"| BR_AVIO
	BR_AVIO --> BR_APOLLO --> BR_HS7
	SE_INPUT --> SE_DELAY
	SE_DELAY --> SE_PGM
```

## Latency Breakdown Diagram

```mermaid
flowchart TD
	subgraph AUDIO["Known subtotal ≈197.7 ms + unknown MG-AVL receive"]
		A1["MG-AVL receive latency<br/>not exported"] --> A2["Ableton I/O + Buffers<br/>10.7 ms — measured 2025-01-15"]
		A2 --> A3["Ableton Plugin Chain<br/>181 ms — measured 2025-01-15"]
		A3 --> A4["DM7 receive setting<br/>5 ms — configured"]
		A4 --> A5["DM7 Processing<br/>~1 ms — specification-derived"]
	end

	subgraph VIDEO["Video Path (150-160 ms estimated)"]
		V1["Camera Capture<br/>Estimated component"] --> V2["SE-3200 Processing<br/>Total estimate, not remeasured"]
	end

	subgraph SYNC["Sync Compensation"]
		A5 --> COMP["DM7 Omni 1/2 XLR<br/>SE-3200 delay control 0 ms<br/>Internal delay unknown"]
		V2 --> PGM["PGM Output"]
		COMP --> PGM
	end

	style A3 fill:#ff6b6b,color:#fff
	style COMP fill:#51cf66,color:#fff
```

## Ableton Channel Flow (Detail)

```mermaid
flowchart LR
	subgraph RX["Ableton RX 1-48 from dante-20261206.xml"]
	RX_D["Rio1608 direct<br/>RX 1-10, 42 = 11"]
	RX_R["Rio3224 direct<br/>RX 11-12, 31-33, 45-46 = 7"]
	RX_U["ULXD direct<br/>RX 26 = 1"]
	RX_DM7["DM7-sourced<br/>20 subscriptions<br/>RX 13-19, 21-24, 29-30,<br/>35-36, 40, 43-44, 47-48"]
	RX_EMPTY["Unassigned<br/>9 slots; RX 20 is gap in 1-24"]
	end

	subgraph PROC["Processing (181 ms measured 2025-01-15)"]
		P["Current saved device chains<br/>See MG-20261206.als"]
	end

	subgraph TX["Ableton TX (TO DM7)"]
		TX_D[Drums: Kick, Snare,<br/>Toms, Overheads, HiHat<br/>TX 1-6, 42]
		TX_K[Keys L/R<br/>TX 21-22]
		TX_I[Bass, Acoustic<br/>TX 7-8]
		TX_V[Vocals: FL1-7<br/>TX 9-15]
		TX_S[Pastor<br/>TX 23]
		TX_A[Choir + Crowd L/R<br/>TX 29-32]
		TX_F[Harmonics + Reverb<br/>TX 19-20]
		TX_B[Broadcast L/R<br/>TX 47-48]
	end

	RX_D --> P
	RX_R --> P
	RX_U --> P
	RX_DM7 --> P
	P --> TX_D
	P --> TX_K
	P --> TX_I
	P --> TX_V
	P --> TX_S
	P --> TX_A
	P --> TX_F
	P --> TX_B
```

## Sync Decision Diagram

```mermaid
flowchart TD
	START["Sync Issue Detected"] --> CHECK1{"Is SE-3200 user<br/>audio delay at 0 ms?"}
	CHECK1 -->|No| FIX1["Restore or record observed setting;<br/>do not assume historical 46 ms"]
	CHECK1 -->|Yes| CHECK2{"Has Ableton plugin<br/>chain changed?"}
	CHECK2 -->|Yes| MEASURE["Re-measure:<br/>Run VLC sync test"]
	CHECK2 -->|No| CHECK3{"Clock drift?<br/>Check Dante Controller"}
	CHECK3 -->|Yes| FIX3["Verify DM7 is<br/>clock master"]
	CHECK3 -->|No| CHECK4{"New device in chain?"}
	CHECK4 -->|Yes| MEASURE
	CHECK4 -->|No| DEEP["Deep investigation<br/>needed"]
	MEASURE --> CALC["New delay =<br/>Current delay − Audio offset"]
	CALC --> APPLY["Apply new value<br/>to SE-3200"]
	APPLY --> VERIFY["Verify with<br/>transient test"]
	VERIFY --> DOC["Update sync.md<br/>+ changelog.md"]
```

## Notes

- Render these diagrams on GitHub (native Mermaid support) or with any Mermaid-compatible viewer
- The historical 2025 Ableton readings are 10.7 ms I/O/buffer latency and 181 ms plugin delay; these are runtime measurements, not current revalidation.
- `dante-20261206.xml` supplies 5 ms for DM7/Rios, while MG-AVL-Ableton has no exported `<unicast_latency>` field. A BCast-Audio 1 ms field is inventory evidence only because the current SE-3200 path is direct DM7 Omni XLR.
- The known subtotal is 10.7 + 181 + 5 + ~1 ≈197.7 ms plus unknown MG-AVL receive latency. The current SE-3200 user delay control is 0 ms; 46 ms is only the historical 2025 empirical result. Internal SE-3200 processing delay and polarity remain unmeasured.
- The 150–160 ms video path is estimated, not measured in the available evidence. See [Broadcast Sync](../../systems/main-sanctuary/broadcast/sync.md) for provenance and the remeasurement procedure.
