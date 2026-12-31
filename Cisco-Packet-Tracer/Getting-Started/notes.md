# Cisco Packet Tracer — Getting Started Study Notes

Detailed study notes based on the lab files and screenshots in this folder.

---

## 1. Lab Files Inventory

| File | Size | Format / Contents |
|---|---:|---|
| [Create_a_Simple_Network.htm](./labs/Create_a_Simple_Network.htm) | 25 KB | HTML lab instructions for *Create a Simple Network* (Parts 1 & 2 + Reflection) |
| [Create_a_Simple_Network_pka.pka](./labs/Create_a_Simple_Network_pka.pka) | 227 KB | Binary Packet Tracer Activity file (paired with the HTML guide; opens in Cisco Packet Tracer) |
| [Packet_Tracer_activity.pka](./labs/Packet_Tracer_activity.pka) | 280 KB | Binary Packet Tracer Activity file (opens in Cisco Packet Tracer) |
| [Packet_Tracer_Tutored_Activity_Logical_and_Physical_Mode_Exploration.pksz](./labs/Packet_Tracer_Tutored_Activity_Logical_and_Physical_Mode_Exploration.pksz) | 17 MB | Encrypted ZIP-based Packet Tracer Tutored Activity package containing `noes_1.0.8 Packet Tracer - Logical and Physical Mode Exploration.pka`, `noes_1.0.8.pks`, and `images/connect_cable.webm` |

### Packet Tracer File Types

- **`.pka` (Packet Tracer Activity):** Encoded interactive lab file with built-in instructions, topology, and automated completion checks.
- **`.pksz` (Packet Tracer Tutored Activity / Packaged Activity):** ZIP-compressed (encrypted) bundle combining a `.pka` activity, a `.pks` script/metadata file, and embedded media such as `.webm` tutorial videos.

---

## 2. Lab 1: Create a Simple Network

*Source: `Create_a_Simple_Network.htm`, `Create_a_Simple_Network_pka.pka`, and screenshots (`Building a home network.png`, `Create a Simple Network.png`)*

### Objectives

1. **Part 1:** Build a simple network in the Logical Workspace.
2. **Part 2:** Configure the end devices and verify connectivity to `cisco.srv`.

### Part 1 — Build a Simple Network

#### Step 1: Add Network Devices

| Device | Packet Tracer Category Path | Role |
|---|---|---|
| **PC** | `End Devices > End Devices > PC` | Wired end device |
| **Laptop** | `End Devices > End Devices > Laptop` | Wireless end device |
| **Cable Modem** | `Network Devices > WAN Emulation > Cable Modem` | Connects the local network to the ISP; converts coaxial signal to Ethernet |

*(Pre-placed in the workspace: Wireless Router, Internet cloud, and Server `cisco.srv`.)*

#### Step 2: Rename Display Names

1. Click a device icon in the Logical Workspace.
2. Open the **Config** tab.
3. Update the **Display Name** field (`PC`, `Laptop`, `Cable Modem`).

#### Step 3: Physical Cabling

| Source Device | Source Port | Cable Type | Destination Device | Destination Port |
|---|---|---|---|---|
| PC | `FastEthernet0` | Copper Straight-Through | Wireless Router | `Ethernet 1` |
| Wireless Router | `Internet` | Copper Straight-Through | Cable Modem | `Port 1` |
| Cable Modem | `Port 0` | Coaxial | Internet Cloud | `Coaxial 7` |

*(From `Connections`, the lightning bolt icon in the Device-Type Selection Box.)*

---

### Part 2 — Configure End Devices and Verify Connectivity

#### Step 1: Configure the Wired PC

1. Click **PC** → **Desktop** tab → **IP Configuration**.
2. Verify **DHCP** is selected so the PC automatically receives an IPv4 address from the Wireless Router (in the `192.168.0.x` range).
   - **DHCP (Dynamic Host Configuration Protocol):** Automatically assigns IP addresses to devices that request them. If disabled, addressing must be configured manually.
3. Open **Desktop** → **Command Prompt** and run:
   - `ipconfig /all` — inspect the assigned IPv4 address, subnet mask, and default gateway.
   - `ping cisco.srv` — verify end-to-end connectivity (expect 4 replies; may take a few seconds).

#### Step 2: Configure the Wireless Laptop

1. Click **Laptop** → **Physical** tab.
2. Power **off** the laptop using the power button on the side.
3. Drag the installed wired Ethernet copper module into the **MODULES** pane on the left.
4. Drag the **`WPC300N`** wireless module from the **MODULES** pane into the empty slot.
5. Power **on** the laptop.
6. Open **Desktop** → **PC Wireless** → **Connect** tab.
7. Click **Refresh** if needed, select **`HomeNetwork`**, and click **Connect**.
8. Close PC Wireless, open **Desktop** → **Web Browser**, and navigate to `cisco.srv`.

---

### IP Addressing Table & Key Concepts

From the lab's Reflection table (verified via `ipconfig`):

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| **PC** | `192.168.0.2` | `255.255.255.0` | `192.168.0.1` |
| **Laptop** | `192.168.0.3` | `255.255.255.0` | `192.168.0.1` |

- **IPv4 vs IPv6:** IPv4 addresses use dotted-decimal format (`x.x.x.x`). IPv6 was introduced in the late 1990s to solve IPv4 address exhaustion.
- **Usable Host Range:** End devices on this network can use `192.168.0.2` – `192.168.0.254` (253 addresses after reserving `.1` for the router). Each NIC receives a unique address.
- **Subnet Mask Analogy:** Like a street address — `192.168.0` is the **street** (network ID), and the final number (`.2`, `.3`) is the **house number** (host ID). The subnet mask defines where the street name ends and the house number begins.
- **Default Gateway Analogy:** Like the **street intersection** — traffic leaving the `192.168.0` local network exits through the wireless router (`192.168.0.1`) toward the cable modem and ISP.

---

## 3. Lab 2: Logical and Physical Mode Exploration

*Source: `Packet_Tracer_Tutored_Activity_Logical_and_Physical_Mode_Exploration.pksz` and screenshot (`Logical and Physical modes.png`)*

### Activity Summary

Completed at **100%** (Time Elapsed: `01:07:17`). Learning objectives accomplished:

- [x] Investigate Devices in a Wiring Closet
- [x] Connect End Devices to Networking Devices
- [x] Install a Backup Router
- [x] Configure a Hostname

### Topology Context

In **Physical Mode** (`Intercity` view), the lab models a WAN connection between **Seward** and **Warrenton** via an **ISP** and the **Alaska United West (AU-West) Submarine Cable**.

### Reflection Notes

| Question | Answer |
|---|---|
| Besides Ethernet and console cables, what are other ways to connect devices? | **USB console cable.** |
| What is the difference between the wiring closet Rack, Table, and Shelf? | Heavy devices (servers and network devices) are mounted on the **rack**. PCs, laptops, and other personal devices are placed on the **table**. The **shelf** holds unused devices. |
| How does Logical Mode differ from Physical Mode? | **Logical Mode** provides a high-level view of the network topology and ignores physical aspects. **Physical Mode** accounts for the physical scale and placement of devices in the network. |

---

## 4. Quick CLI Reference

| Command | Purpose |
|---|---|
| `ipconfig` | Display IPv4 address, subnet mask, and default gateway |
| `ipconfig /all` | Display full IPv4 addressing and DHCP details |
| `ping cisco.srv` | Test reachability to a host or server using ICMP replies |
