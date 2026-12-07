# Dante Network Topology – Main Sanctuary

> **Current source:** `dante-20261206.xml` + `MG-20261206.als` + `MG-20261206.audioarchitect`
> **Latency scope:** DM7/Rio receiver field 5 ms; BCast-Audio 1 ms as inventory-only snapshot data; MG-AVL-Ableton has no exported latency field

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
		BCAST["BCast-Audio AVIO<br/>MAC 00:1D:C1:54:69:92"]
		APOLLO["Universal Audio<br/>Apollo Twin"]
		HS7["Yamaha HS7<br/>Broadcast Room"]
		SE["SE-3200<br/>User delay 0 ms"]
		BLU["BLU-100 analog DSP<br/>2026 export"]
		JBL["JBL VRX932LAP / VRX918SP"]
		ALTO["2× Alto TX410"]
		MEYER["Active Meyer Speaker<br/>Model/connector pending"]
		RIO_MEYER["Rio3224 RX/output 16"]
	end

	RIO32 -->|"Dante inputs"| DM7
	RIO16 -->|"Dante inputs"| DM7
	ULXD -->|"Dante inputs"| DM7
	PLAY -->|"Dante playback"| DM7
	DM7 -->|"20 subscribed Dante TX channels"| ABL
	RIO32 -->|"Dante TX: 7 subscribed channels"| ABL
	RIO16 -->|"Dante TX: 11 subscribed channels"| ABL
	ULXD -->|"Dante TX: 1 subscribed channel"| ABL
	ABL -->|"27 active TX-to-DM7 subscriptions"| DM7

	DM7 -->|"TX 135-136 / 143-144"| RIO32
	RIO32 -->|"Analog XLR 1-4"| BLU
	BLU --> JBL
	BLU --> ALTO
	DM7 -->|"TX 63-64<br/>Broadcast Room monitor"| BCAST
	BCAST --> APOLLO
	APOLLO -->|"XLR"| HS7
	DM7 -->|"Omni 1/2 MT3/MT4<br/>Broadcast L/R analog XLR"| SE
	DM7 -->|"STAGEMON TX 132"| RIO_MEYER
	RIO_MEYER --> MEYER

	RIO32 --> KLANG
	RIO16 --> KLANG
	ULXD --> KLANG
	DM7 --> KLANG
	KLANG --> AVIO
```

## Ableton Dante Ingress and Returns

```mermaid
flowchart LR
	subgraph DM7["DM7"]
		DM7_TX["20 subscriptions where DM7 is<br/>the Dante transmitter"]
		DM7_RX["27 active Ableton TX→DM7 subscriptions"]
	end

	subgraph DIRECT["Direct Stage/Wireless Dante Transmitters"]
		DIRECT_RIO16["Rio1608 TX<br/>11 subscriptions"]
		DIRECT_RIO32["Rio3224 TX<br/>7 subscriptions"]
		DIRECT_ULXD["ULXD4Q TX<br/>1 subscription"]
	end

	subgraph ABL["MG-AVL-Ableton"]
		ABL_RX["DVS RX 1-48<br/>39 subscribed; 9 unassigned"]
		ABL_PLUGIN["Ableton + Waves processing"]
		ABL_TX["DVS TX<br/>Monitoring returns"]
	end

	DM7_TX -->|"Dante; MG-AVL receiver latency not exported"| ABL_RX
	DIRECT_RIO16 --> ABL_RX
	DIRECT_RIO32 --> ABL_RX
	DIRECT_ULXD --> ABL_RX
	ABL_RX --> ABL_PLUGIN
	ABL_PLUGIN --> ABL_TX
	ABL_TX -->|"Dante; DM7 receiver setting 5 ms"| DM7_RX
```

## Notes

- The DM7 is the preferred Dante clock master at 48 kHz.
- The BLU-100 is shown as an analog continuation, not a Dante endpoint.
- The diagram arrows above use **Dante transmitter** semantics: Ableton is subscribed directly to Rio1608 TX for 11 channels, Rio3224 TX for 7, ULXD4Q TX for 1, and DM7 TX for 20.
- “Signal origin” is separate. A signal may originally be created or patched at a Rio/ULXD stage device, but the subscription record names the transmitting device that actually supplies the Ableton RX channel.
- RX 10 is subscribed to Rio1608 OH L. RX 20 is the unassigned slot in the 1–24 range.
- The 27 MG-AVL-Ableton→DM7 return routes are confirmed by the 2026-12-06 Dante export.
- The 5 ms value is a DM7 receiver/device field; MG-AVL-Ableton has no `<unicast_latency>` field in the export.
