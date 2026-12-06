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

	subgraph DANTE_NET["Dante: represented DM7 path"]
		D_SEND["DM7 unicast setting<br/>5 ms — export/user confirmed"]
		D_RETURN["DM7 unicast setting<br/>5 ms — export/user confirmed"]
	end

	subgraph ABLETON["MG-AVL-Ableton<br/>Ableton Live (DVS macOS)"]
		ABL_RX[24 DM7 Outboard plugin sends<br/>Current topology confirmed]
		ABL_PROC["Plugin Processing<br/>181 ms — measured 2025-01-15"]
		ABL_IO["I/O + Buffers<br/>10.7 ms — measured 2025-01-15"]
		ABL_TX[27 active TX returns<br/>Confirmed by Dante export]
	end

	subgraph DM7_IN["DM7 Return Path"]
		DM7_RX[DM7 Dante RX<br/>Processed Returns]
		DM7_BCAST[Broadcast Bus<br/>~1 ms processing]
	end

	subgraph SE3200["Datavideo SE-3200"]
		SE_AUD[Audio Input]
		SE_DELAY["Audio Delay<br/>46 ms — measured/last verified 2025-01-15"]
		SE_PGM[PGM Output<br/>SYNCED]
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
	DM7_BCAST --> SE_AUD
	SE_AUD --> SE_DELAY
	SE_DELAY --> SE_PGM
```

## Latency Breakdown Diagram

```mermaid
flowchart TD
	subgraph AUDIO["Audio Path (≈203 ms calculated)"]
		A1["DM7 path Dante setting<br/>5 ms — file/user confirmed"] --> A2["Ableton I/O + Buffers<br/>10.7 ms — measured 2025-01-15"]
		A2 --> A3["Ableton Plugin Chain<br/>181 ms — measured 2025-01-15"]
		A3 --> A4["DM7 path Dante setting<br/>5 ms — file/user confirmed"]
		A4 --> A5["DM7 Processing<br/>~1 ms — specification-derived"]
	end

	subgraph VIDEO["Video Path (150-160 ms estimated)"]
		V1["Camera Capture<br/>Estimated component"] --> V2["SE-3200 Processing<br/>Total estimate, not remeasured"]
	end

	subgraph SYNC["Sync Compensation"]
		A5 --> COMP["SE-3200 Audio Delay<br/>46 ms — measured/last verified 2025-01-15"]
		V2 --> PGM["PGM Output"]
		COMP --> PGM
	end

	style A3 fill:#ff6b6b,color:#fff
	style COMP fill:#51cf66,color:#fff
```

## Ableton Channel Flow (Detail)

```mermaid
flowchart LR
	subgraph RX["Ableton RX from DM7 Outboard plugin outputs; 24 saved port labels"]
		RX_D[Drums: Kick, Snare,<br/>Rack 1-2, Floor Tom<br/>Ch 1-5]
		RX_K[Keys: Key2 L/R,<br/>Keys L/R<br/>Ch 6-7, 13-14]
		RX_I[Instruments: Bass,<br/>EG1-2, Acoustic<br/>Ch 9, 11-12, 15]
		RX_V[Vocals: FL1-5<br/>Ch 16-20]
		RX_S[Speech: MC1, Pastor<br/>Ch 21-22]
		RX_A[Ambient: Crowd 1-2<br/>Ch 23-24]
		RX_U[Utility: Click<br/>Ch 8]
	end

	subgraph PROC["Processing (181 ms measured 2025-01-15)"]
		P[Lookahead Limiters<br/>Linear-Phase EQ<br/>FX Processing]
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
	RX_K --> P
	RX_I --> P
	RX_V --> P
	RX_S --> P
	RX_A --> P
	RX_U --> P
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
	START["Sync Issue Detected"] --> CHECK1{"Is SE-3200 audio<br/>delay still 46 ms?"}
	CHECK1 -->|No| FIX1["Reset to 46 ms"]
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
- The 5 ms Dante values are the configured DM7 unicast setting confirmed by `Dante-config-20260524.xml` and the user. They are not a network-wide measured default.
- The approximately 203 ms audio total is calculated from 5 + 10.7 + 181 + 5 + ~1 ms; the 46 ms SE-3200 value is the 2025-01-15 empirical result and remains pending onsite revalidation.
- The 150–160 ms video path is estimated, not measured in the available evidence. See [Broadcast Sync](../../systems/main-sanctuary/broadcast/sync.md) for provenance and the remeasurement procedure.
