# Dante Network Topology – Main Sanctuary

> **Current source:** `Dante-config-20260524.xml` + user-confirmed Outboard insert topology
> **Represented DM7 path unicast setting:** 5 ms, from `Dante-config-20260524.xml` and user confirmation; not a network-wide measured default

## Device Topology

```mermaid
flowchart TD
	subgraph CLOCK["Clock Domain"]
		DM7["Y001-Yamaha-DM7-c9a984<br/>Yamaha DM7<br/>★ Clock master"]
	end

	subgraph STAGE["Stage Inputs and Outputs"]
		RIO32["Rio3224-D2<br/>32 TX / 24 RX"]
		RIO16["Rio1608-D2<br/>16 TX / 8 RX"]
		ULXD["2× Shure ULXD4Q"]
	end

	subgraph WORKSTATIONS["Dante Workstations"]
		ABL["MG-AVL-Ableton<br/>Dante Virtual Soundcard<br/>Ableton Live"]
		PLAY["Playback + Presentation Macs"]
	end

	subgraph MONITOR["Monitoring"]
		KLANG["KLANG-IEM<br/>Personal mix engine"]
		AVIO["12× AVIO-DAO2"]
	end

	subgraph OUTPUT["Physical Audio Destinations"]
		BCAST["BCast-Audio AVIO"]
		BLU["BLU-100 analog DSP"]
		JBL["JBL VRX932LAP / VRX918SP"]
		ALTO["2× Alto TX410"]
		MEYER["Meyer Sound Stage Speakers<br/>STAGEMON Matrix source"]
	end

	RIO32 -->|"Dante inputs"| DM7
	RIO16 -->|"Dante inputs"| DM7
	ULXD -->|"Dante inputs"| DM7
	PLAY -->|"Dante playback"| DM7
	DM7 -->|"24 Outboard plugin sends"| ABL
	ABL -->|"Monitoring returns; 27 active subscriptions"| DM7

	DM7 -->|"TX 135-136 / 143-144"| RIO32
	RIO32 -->|"Analog XLR 1-4"| BLU
	BLU --> JBL
	BLU --> ALTO
	DM7 -->|"TX 63-64"| BCAST
	DM7 -->|"STAGEMON; physical path pending"| MEYER

	RIO32 --> KLANG
	RIO16 --> KLANG
	ULXD --> KLANG
	DM7 --> KLANG
	KLANG --> AVIO
```

## Ableton Outboard Loop

```mermaid
flowchart LR
	subgraph DM7["DM7"]
		DM7_TX["Outboard plugin outputs<br/>24 current channels"]
		DM7_RX["Outboard plugin inputs / returns<br/>27 active subscriptions in export"]
	end

	subgraph ABL["MG-AVL-Ableton"]
		ABL_RX["DVS RX<br/>24 saved external-port labels"]
		ABL_PLUGIN["Ableton + Waves processing"]
		ABL_TX["DVS TX<br/>Monitoring returns"]
	end

	DM7_TX -->|"Dante; configured DM7 path value 5 ms"| ABL_RX
	ABL_RX --> ABL_PLUGIN
	ABL_PLUGIN --> ABL_TX
	ABL_TX -->|"Dante; configured DM7 path value 5 ms"| DM7_RX
```

## Notes

- The DM7 is the preferred Dante clock master at 48 kHz.
- The BLU-100 is shown as an analog continuation, not a Dante endpoint.
- Ableton receives the current 24-channel feed from DM7 Outboard plugin outputs, not directly from the Rio stage boxes.
- The 27 MG-AVL-Ableton→DM7 return routes are confirmed by the 2026-05-24 Dante export.
- The exact per-channel DM7 Outboard source/destination mapping is pending a current console/Dante export.
- The 5 ms labels describe the DM7 unicast setting in the export; they are not per-hop measurements.
