# AVL Network Clients – Main Sanctuary

> **Source:** UniFi Controller MongoDB (direct extraction)  
> **Last Updated:** 2026-05-24

---

## VLAN 130 – Dante Audio Darknet (192.168.10.0/24)

All Dante-networked audio devices. IGMP snooping enabled for multicast management.

| Device | IP | MAC | OUI/Manufacturer | Notes |
|--------|-----|-----|-----------------|-------|
| **Yamaha DM7 Surface** | 192.168.10.138 | ac:44:f2:c9:a9:84 | Yamaha Corporation | Clock master, FOH console |
| **Yamaha Rio3224-D2** | 192.168.10.149 | 00:1d:c1:25:e2:64 | Audinate | Stage box in AVL rack |
| **Yamaha Rio1608-D2** | 192.168.10.238 | 00:1d:c1:28:58:9c | Audinate | Stage box by drums |
| **Allen & Heath ME Option Card** | 192.168.10.22 | 00:1d:c1:21:82:fc | Audinate | ME-1 backup IEM interface |
| **DLive C3500 Dante** | 192.168.10.5 | 00:04:c4:09:0f:68 | Audiotonix | ⚠️ **Relocated to MercyGate League City** — saved fixed address only |
| **Shure ULXD4Q** | 192.168.10.59 | 00:0e:dd:ab:e5:d5 | Shure | Bottom wireless unit |
| **ProPresenter Dante** | 192.168.10.79 | 20:a5:cb:ca:81:6a | Apple | AVLProPrMacMini (Dante NIC) |
| **AVL-Broadcast-Mac** | 192.168.10.10 | 14:98:77:83:07:1d | Apple | LogicPro/Ableton broadcast processing |
| **Resolume Mac Studio** | DHCP | 9c:76:0e:3a:58:5f | Apple | Hostname: ResolumacStudio |
| **Resolume Mac Studio (2nd NIC)** | DHCP | 9c:76:0e:3f:78:db | Apple | Note: "Resolume iMac Studio" |
| **ProPresenter USB-Dante NIC** | DHCP | 0c:37:96:17:bb:08 | Bizlink | USB NIC for Dante audio on ProP |
| **AVIO IEM Adapters (×12+)** | DHCP | 00:1d:c1:54:xx:xx | Audinate | ~14 unnamed Audinate MACs (IEM modules) |
| **KLANG-IEM** | DHCP | 00:04:c4:0f:c6:11 | Audiotonix | Hostname: Klante-0FC611 |

### Audinate (AVIO) MAC Addresses on VLAN 130

These are the unnamed Audinate devices — likely the 12 IEM AVIO-DAO2 adapters plus BCast-Audio:

| MAC | Likely Device |
|-----|--------------|
| 00:1d:c1:55:13:ae | AVIO adapter |
| 00:1d:c1:54:69:92 | BCast-Audio AVIO-DAO2 — DM7 Dante 63/64 → Apollo Twin → HS7 Broadcast Room monitors |
| 00:1d:c1:55:13:be | AVIO adapter |
| 00:1d:c1:55:13:b7 | AVIO adapter |
| 00:1d:c1:54:6f:41 | AVIO adapter |
| 00:1d:c1:55:13:b5 | AVIO adapter |
| 00:1d:c1:54:69:f0 | AVIO adapter |
| 00:1d:c1:54:6f:5d | AVIO adapter |
| 00:1d:c1:54:93:92 | AVIO adapter |
| 00:1d:c1:54:93:1f | AVIO adapter |
| 00:1d:c1:54:d4:12 | AVIO adapter |
| 00:1d:c1:23:cd:94 | AVIO adapter |
| 00:1d:c1:54:93:97 | AVIO adapter |
| 00:1d:c1:54:93:17 | AVIO adapter |

---

## VLAN 250 – AVL Darknet (10.0.250.0/24)

Control and management network for AVL devices (non-audio traffic).

| Device | IP | MAC | OUI/Manufacturer | Notes |
|--------|-----|-----|-----------------|-------|
| **Yamaha DM7 Console Net** | 10.0.250.31 | ac:44:f2:c8:59:cc | Yamaha | Console control/management port |
| **Yamaha CS-R10 (CM7) Control Surface** | 10.0.250.30 | ac:44:f2:c8:5a:bf | Yamaha | Add-on control surface to DM7 |
| **NX4 Lighting PC** | 10.0.250.49 | 00:07:32:97:79:7d | AAEON | Hostname: DESKTOP-C1003GU |
| **NovaStar LED Wall Processor** | 10.0.250.26 | 54:b5:6c:0c:1f:b1 | NovaStar | LED wall processing unit |
| **LED WALL ATEM 2M/E** | 10.0.250.87 | 7c:2e:0d:a8:5d:a8 | Blackmagic | Super source to LED wall |
| **MVX LED Wall Controller** | 10.0.250.172 | 18:30:24:00:74:17 | — | LED wall video controller |
| **BSS Soundweb London BLU-100** | 10.0.250.98 | 00:0f:d4:03:7c:28 | BSS/HARMAN | Main Sanctuary PA and choir DSP; current 2026-12-06 snapshot documented |
| **Allen & Heath IP8 Remote** | 10.0.250.9 | 00:04:c4:05:e5:f0 | Audiotonix | At mixing console; PoE+ only |
| **Allen & Heath Mix Rack** | 10.0.250.7 | 00:04:c4:06:34:9d | Audiotonix | DLive mix rack |
| **DLive C3500 Surface** | 10.0.250.8 | 00:04:c4:09:0f:68 | Audiotonix | ⚠️ **Relocated to MercyGate League City** — saved fixed address only |
| **Shure Wireless Microphone** | 10.0.250.174 | 00:0e:dd:a5:1e:3b | Shure | Wireless management/WWB |

---

## VLAN 110 – Video Camera Control (192.168.0.0/24)

PTZ camera control network (VISCA/IP, tally).

| Device | IP | MAC | OUI/Manufacturer | Notes |
|--------|-----|-----|-----------------|-------|
| **Panasonic AW-RP150** | 192.168.0.9 | a8:13:74:c5:33:96 | Panasonic | PTZ remote controller |
| **Remote Stream Camera 1** | 192.168.0.12 | a8:13:74:c5:1d:17 | Panasonic | PTZ camera |
| **Remote Stream Camera 2** | 192.168.0.13 | a8:13:74:c5:1d:69 | Panasonic | PTZ camera |
| **Remote Stream Camera 3** | 192.168.0.14 | a8:13:74:c6:55:bd | Panasonic | PTZ camera |
| **Camera 4** | 192.168.0.15 | a8:13:74:c6:55:bb | Panasonic | Remote Cam 4 in booth |
| **DataVideo SE-3200** | 192.168.0.101 | 00:07:36:0a:85:c8 | DataVideo | HD video switcher |

---

## LAN (Native) – AVL Support Devices (10.10.20.0/23)

| Device | IP | MAC | OUI/Manufacturer | Notes |
|--------|-----|-----|-----------------|-------|
| **MG-Cloud-Store** | 10.10.20.7 | 7c:2e:0d:a8:64:28 | Blackmagic | Media Cloud Store 20TB |
| **KLANG Wireless IEM** | 10.10.20.232 | 00:04:c4:31:17:c0 | Audiotonix | KLANG wireless management |
| **MG_Hyperdeck-A** | 10.10.20.13 | 7c:2e:0d:1c:0e:5e | Blackmagic | Podcast streaming HyperDeck |

---

## AVL Wireless Clients (WiFi – No Fixed IP)

| Hostname | MAC | OUI | Purpose |
|----------|-----|-----|---------|
| AVL-iPad-user-07 | a8:5b:78:be:d3:be | Apple | IEM mixing iPad |
| AVL-iPad-user-09 | 5c:f5:da:0a:e0:1c | Apple | IEM mixing iPad |
| MultiTrbackmini | a8:60:b6:11:f1:58 | Apple | MultiTracks Playback iPad Mini |
| MG-MB-AVL-Workroom | 18:81:0e:e7:41:aa | Apple | AVL workroom Mac |
| MGAVLMa46NKF9FC | 00:c5:85:0d:cc:a6 | Apple | AVL Mac (Mac Studio?) |
| MGC-LC-L-AVL-001 | 9c:3e:53:83:8b:a7 | Apple | AVL laptop |
| Display-Mac-3 | a8:60:b6:12:24:03 | Apple | Display/signage Mac |
| Display-Mac-4 | 24:f0:94:f3:b3:fa | Apple | Display/signage Mac |

---

## Network Topology (AVL-focused)

```mermaid
flowchart TD
	subgraph VLAN130["VLAN 130 – Dante Audio (192.168.10.0/24)"]
		DM7D["DM7 Dante<br/>.138"]
		RIO32["Rio3224<br/>.149"]
		RIO16["Rio1608<br/>.238"]
		AH_ME["Allen & Heath ME<br/>.22"]
		DLIVE_D["DLive C3500 Dante<br/>.5"]
		ULXD["Shure ULXD4Q<br/>.59"]
		PP_D["ProPresenter Dante<br/>.79"]
		BCAST_MAC["AVL-Broadcast-Mac<br/>.10"]
		KLANG["KLANG-IEM<br/>DHCP"]
		AVIO["12× AVIO Adapters<br/>DHCP"]
		RESOLUME["Resolume Mac Studio<br/>DHCP"]
	end

	subgraph VLAN250["VLAN 250 – AVL Control (10.0.250.0/24)"]
		DM7C["DM7 Console<br/>.31"]
		CM7["CS-R10/CM7<br/>.30"]
		NX4["NX4 Lighting PC<br/>.49"]
		NOVA["NovaStar LED<br/>.26"]
		ATEM["ATEM 2M/E<br/>.87"]
		MVX["MVX LED Ctrl<br/>.172"]
		LONDON["London DSP<br/>.98"]
		IP8["A&H IP8<br/>.9"]
		MIXRK["A&H Mix Rack<br/>.7"]
		DLIVE_S["DLive Surface<br/>.8"]
		SHURE_M["Shure Mgmt<br/>.174"]
	end

	subgraph VLAN110["VLAN 110 – Camera Control (192.168.0.0/24)"]
		RP150["AW-RP150<br/>.9"]
		CAM1["PTZ Cam 1<br/>.12"]
		CAM2["PTZ Cam 2<br/>.13"]
		CAM3["PTZ Cam 3<br/>.14"]
		CAM4["PTZ Cam 4<br/>.15"]
		SE3200["SE-3200<br/>.101"]
	end

	BOOTH1["003 Sanctuary Booth IDF<br/>US-24-Pro-2"] --> VLAN130
	BOOTH1 --> VLAN250
	SANC["002 Sanctuary IDF<br/>US-48-Pro"] --> VLAN130
	SANC --> VLAN110
	BOOTH2["004 Sanctuary Booth<br/>US-24-Pro"] --> VLAN250
```

---

## Key Observations

1. **DM7 has two network connections:**
   - Dante (VLAN 130): 192.168.10.138 — for audio transport
   - Console Net (VLAN 250): 10.0.250.31 — for management/control

2. **DLive C3500 shares one MAC for two IPs:**
   - Dante (VLAN 130): 192.168.10.5
   - Surface (VLAN 250): 10.0.250.8
   - Note states: "No DHCP configured due to conflict"

3. **CM7 (CS-R10) is an add-on control surface** to the DM7 at 10.0.250.30

4. **ProPresenter Mac Mini has multiple NICs:**
   - Built-in Ethernet (VLAN 250/LAN)
   - USB Dante NIC (VLAN 130): 192.168.10.79
   - Note: "ProPresenter USB NIC for Dante Audio"

5. **Resolume Mac Studio has multiple NICs:**
   - Two Apple NICs on VLAN 130 (DHCP)
   - Hostname consistently: "ResolumacStudio"

6. **AVL-Broadcast-Mac** (192.168.10.10):
   - Note says "LogicPro Mac processing broadcast audio"
   - This is the Ableton/broadcast processing machine

7. **LED Wall system has 3 controllers:**
   - NovaStar processor (10.0.250.26)
   - ATEM 2M/E for super source (10.0.250.87)
   - MVX controller (10.0.250.172)

8. **BSS Soundweb London BLU-100 (BSS/HARMAN)** at 10.0.250.98 — confirmed Main Sanctuary PA and choir DSP; any hallway role remains unverified

---

## Related Documents

- [UniFi Network Infrastructure](unifi-network.md) — VLANs, switches, port profiles
- [Dante Routing](../../systems/main-sanctuary/audio/dante-routing.md) — Audio subscriptions on VLAN 130
- [Output Zones](../../systems/main-sanctuary/audio/output-zones.md) — Physical signal destinations
