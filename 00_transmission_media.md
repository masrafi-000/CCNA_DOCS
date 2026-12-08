# Transmission Media in Computer Networks

## 1. Definition

**Transmission Media:** Transmission media is the physical or wireless communication pathway through which data signals travel from one network device to another.

Transmission media determines how data travels between devices in a network.

### Classification of Transmission Media

Transmission media is divided into two main categories:

1. Guided Media (Wired)
2. Unguided Media (Wireless)

### 1.1 Guided Media

Guided media uses a physical pathway to transmit signals.

Types:
- Twisted Pair Cable
- Coaxial Cable
- Fiber Optic Cable
- Direct Attach Copper (DAC)

### 1.2 Unguided Media

Unguided media transmits electromagnetic signals through air, vacuum, or other wireless propagation environments.

Types:
- Radio Waves
- Microwaves
- Infrared
- Satellite Communication

---

## 2. Why Do We Need It?

Transmission media provides a communication pathway between network devices.

### Problems It Solves

1. Enables communication between network devices.
2. Provides a medium for transmitting data.
3. Supports different communication distances.
4. Supports different bandwidth requirements.
5. Provides wired and wireless connectivity.
6. Helps reduce signal interference.
7. Supports reliable enterprise network communication.

### Why Do We Need Different Types of Cables?

Different networking environments have different requirements.

| Requirement | Suitable Medium |
|---|---|
| Low-cost LAN connectivity | UTP |
| High EMI environment | STP / Fiber |
| High-speed LAN | Cat6 / Cat6A |
| Long-distance connectivity | Single Mode Fiber |
| Data Center short-distance connection | DAC |
| Cable Internet | Coaxial |
| Wireless connectivity | Radio Waves |
| Remote building connectivity | Microwave / Fiber |

---

## 3. How Does It Work?

Different transmission media use different types of signals.

| Medium | Signal Type |
|---|---|
| Twisted Pair | Electrical Signal |
| Coaxial | Electrical / RF Signal |
| Fiber Optic | Light Signal |
| Wireless | Electromagnetic Waves |
| DAC | Electrical Signal |

### 3.1 Twisted Pair Cable

**Definition:**

Twisted Pair Cable is a copper-based transmission medium consisting of pairs of insulated copper wires twisted together to reduce electromagnetic interference and crosstalk.

#### How It Works

1. Network devices generate electrical signals.
2. Signals travel through copper conductors.
3. Twisted wire pairs help reduce electromagnetic interference.
4. The receiving device interprets the electrical signals.
5. Data is delivered to the destination device.

#### Why Are Wires Twisted?

Twisting reduces:
- Electromagnetic Interference (EMI)
- Crosstalk
- External noise effects

#### Types of Twisted Pair Cable

**UTP (Unshielded Twisted Pair)**

- Does not have additional metallic shielding.
- Low cost.
- Easy to install.
- Commonly used in office LANs.

**STP (Shielded Twisted Pair)**

- Contains metallic shielding.
- Provides additional EMI protection.
- Used in industrial environments.
- Requires proper grounding and bonding.

#### Ethernet Cable Categories

| Category | Bandwidth | Maximum Channel Speed | Maximum Channel Distance |
|---|---:|---:|---:|
| Cat5e | 100 MHz | 1 Gbps | 100m |
| Cat6 | 250 MHz | 10 Gbps | 55m at specified conditions |
| Cat6A | 500 MHz | 10 Gbps | 100m |
| Cat8 | 2000 MHz | 25/40 Gbps | 30m |

#### Wire Colors

A standard Ethernet cable contains:
- 4 twisted pairs.
- 8 copper conductors.

| Pair | Wire Colors |
|---|---|
| Pair 1 | Blue / White-Blue |
| Pair 2 | Orange / White-Orange |
| Pair 3 | Green / White-Green |
| Pair 4 | Brown / White-Brown |

#### RJ45 Wiring Standards

Two common wiring standards:

- T568A
- T568B

**T568A Pinout**

| Pin | Wire Color |
|---|---|
| 1 | White-Green |
| 2 | Green |
| 3 | White-Orange |
| 4 | Blue |
| 5 | White-Blue |
| 6 | Orange |
| 7 | White-Brown |
| 8 | Brown |

**T568B Pinout**

| Pin | Wire Color |
|---|---|
| 1 | White-Orange |
| 2 | Orange |
| 3 | White-Green |
| 4 | Blue |
| 5 | White-Blue |
| 6 | Green |
| 7 | White-Brown |
| 8 | Brown |

#### Cable Types Based on Termination

**Straight-Through Cable:**
- Both ends use T568A.
- Or both ends use T568B.
- Traditionally used between different device types.
- Example: PC to Switch.

**Crossover Cable:**
- One end uses T568A.
- Another end uses T568B.
- Traditionally used between similar device types.
- Example: Switch to Switch.

Note: Modern devices commonly support Auto-MDI/MDIX, so crossover cables are usually unnecessary.

#### Common Interfaces

| Interface | Cable |
|---|---|
| FastEthernet | Cat5e |
| GigabitEthernet | Cat5e / Cat6 |
| 2.5GBASE-T | Cat5e / Cat6 |
| 5GBASE-T | Cat6 |
| 10GBASE-T | Cat6 / Cat6A |
| RJ45 Ethernet Port | Twisted Pair |

---

### 3.2 Coaxial Cable

**Definition:**

Coaxial Cable is a guided transmission medium consisting of a central conductor, dielectric insulation, metallic shielding, and an outer protective jacket.

#### Structure

1. Inner Conductor
2. Dielectric Insulator
3. Metallic Shield
4. Outer Jacket

#### How It Works

1. Electrical signals enter the central conductor.
2. Signals travel through the conductor.
3. Metallic shielding reduces external interference and signal leakage.
4. The receiving device receives the electrical signal.

#### Why Do We Need It?

Coaxial cable provides:
- Better shielding against EMI.
- RF signal transmission.
- Broadband communication.
- Cable television connectivity.

#### Types of Coaxial Cable

| Cable Type | Common Usage |
|---|---|
| RG-6 | Cable TV and Cable Internet |
| RG-59 | Analog CCTV |
| RG-11 | Long-distance coaxial distribution |
| RG-58 | Legacy Ethernet and RF applications |

#### Common Connectors

| Connector | Usage |
|---|---|
| F-Type | Cable Internet and CATV |
| BNC | CCTV and test equipment |
| N-Type | RF and antenna systems |
| SMA | Wireless RF equipment |

#### Real-World Connection

ISP
  |
  | RG-6 Coaxial Cable
  |
Cable Modem
  |
  | RJ45 Ethernet
  |
Router
  |
Switch
  |
Clients

Note: DOCSIS is the technology used for cable broadband communication.

---

### 3.3 Fiber Optic Cable

**Definition:**

Fiber Optic Cable is a transmission medium that uses light pulses to transmit data through thin strands of glass or plastic.

#### Why Do We Need Fiber?

Fiber solves several limitations of copper cabling:

1. Long-distance signal transmission.
2. High bandwidth requirements.
3. Electromagnetic interference.
4. Electrical isolation.
5. High-speed backbone connectivity.

#### Structure of Fiber Optic Cable

1. Core
2. Cladding
3. Coating
4. Strength Member
5. Outer Jacket

#### How Fiber Works

1. Transmitter converts electrical data into optical signals.
2. Laser or LED generates light.
3. Light travels through the fiber core.
4. Cladding helps maintain light propagation through total internal reflection.
5. Receiver detects the optical signal.
6. Receiver converts optical signals into electrical data.

#### Types of Fiber Optic Cable

**Single Mode Fiber (SMF)**

- Small core, typically 9 micrometers.
- Commonly uses laser-based transmission.
- Supports long-distance communication.
- Used in ISP backbones and campus networks.

**Multimode Fiber (MMF)**

- Common core sizes: 50 or 62.5 micrometers.
- Supports multiple propagation modes.
- Used in data centers and shorter-distance links.

#### SMF vs MMF

| Feature | SMF | MMF |
|---|---|---|
| Full Form | Single Mode Fiber | Multimode Fiber |
| Core | Approximately 9 µm | 50 / 62.5 µm |
| Distance | Long | Shorter |
| Light Source | Laser | Laser / VCSEL |
| Typical Wavelength | 1310 / 1550 nm | 850 nm |
| Usage | ISP / WAN / Backbone | Data Center / LAN |

#### Fiber Categories

| Category | Type | Usage |
|---|---|---|
| OS1 | Single Mode | Indoor |
| OS2 | Single Mode | Outdoor / Long Distance |
| OM1 | Multimode | Legacy Networks |
| OM2 | Multimode | Legacy Networks |
| OM3 | Multimode | Data Center |
| OM4 | Multimode | High-performance Data Center |
| OM5 | Multimode | Wideband Multimode Applications |

#### Fiber Ethernet Standards

| Ethernet Standard | Fiber Type | Speed | Typical Reach |
|---|---|---:|---:|
| 100BASE-FX | MMF | 100 Mbps | Up to 2 km |
| 1000BASE-SX | MMF | 1 Gbps | 220–550m |
| 1000BASE-LX | SMF / MMF | 1 Gbps | 5 km on SMF |
| 10GBASE-SR | MMF | 10 Gbps | 300m on OM3 |
| 10GBASE-LR | SMF | 10 Gbps | 10 km |
| 10GBASE-ER | SMF | 10 Gbps | 40 km |

Actual reach depends on the specified fiber grade and optical transceiver.

#### Fiber Connectors

| Connector | Usage |
|---|---|
| LC | SFP / SFP+ Fiber Links |
| SC | FTTH / Optical Distribution |
| ST | Legacy Fiber Networks |
| FC | Optical Instrumentation |
| MPO/MTP | High-Density Fiber Connections |

#### Optical Transceiver Form Factors

| Transceiver | Common Speed |
|---|---:|
| SFP | 1 Gbps |
| SFP+ | 10 Gbps |
| SFP28 | 25 Gbps |
| QSFP+ | 40 Gbps |
| QSFP28 | 100 Gbps |
| QSFP-DD | 400G / 800G Ecosystem |

Important:
- LC is a connector.
- SFP is a transceiver form factor.
- Fiber is a transmission medium.
- 10GBASE-LR is an Ethernet PHY standard.

#### Example: Fiber Switch-to-Switch Connection

Switch A
  |
SFP+ Port
  |
10GBASE-LR Transceiver
  |
LC Connector
  |
OS2 Single Mode Fiber
  |
LC Connector
  |
10GBASE-LR Transceiver
  |
SFP+ Port
  |
Switch B

---

### 3.4 Direct Attach Copper (DAC)

**Definition:**

Direct Attach Copper is a high-speed copper interconnect cable with integrated transceiver-style connectors at both ends.

#### Why Do We Need DAC?

DAC provides high-speed connectivity over short distances without requiring separate optical transceivers and fiber patch cables.

#### Types of DAC

1. Passive DAC
2. Active DAC

**Passive DAC:**
- No active signal conditioning electronics.
- Low power consumption.
- Suitable for short-distance connections.

**Active DAC:**
- Contains signal-conditioning electronics.
- Supports longer distances than comparable passive DAC solutions.

#### Common Interfaces

- SFP+
- SFP28
- QSFP+
- QSFP28

#### Usage

- Switch-to-Switch.
- Server-to-Switch.
- Rack-to-Rack.
- Data Center connectivity.

Example:

Switch A
  |
SFP+ Port
  |
10G DAC Cable
  |
SFP+ Port
  |
Switch B

---

### 3.5 Radio Waves

**Definition:**

Radio waves are electromagnetic waves used for wireless communication without physical transmission cables.

#### Why Do We Need Radio Waves?

- Wireless communication.
- Device mobility.
- Wide-area coverage.
- Cable-free connectivity.

#### Usage

- Wi-Fi
- Bluetooth
- Mobile Networks
- Radio Broadcasting

#### IEEE Wi-Fi Standards

| IEEE Standard | Wi-Fi Generation | Frequency |
|---|---|---|
| 802.11n | Wi-Fi 4 | 2.4 / 5 GHz |
| 802.11ac | Wi-Fi 5 | 5 GHz |
| 802.11ax | Wi-Fi 6 / 6E | 2.4 / 5 / 6 GHz |
| 802.11be | Wi-Fi 7 | 2.4 / 5 / 6 GHz |

#### Enterprise Wireless Architecture

Internet
  |
Firewall
  |
Core Switch
  |
Access Switch
  |
Wireless Access Point
  |
  | Radio Waves
  |
Laptop / Mobile / Tablet

The AP-to-Switch connection generally uses Ethernet cable, while the AP-to-client connection uses wireless radio signals.

---

### 3.6 Microwave Communication

**Definition:**

Microwave communication is a wireless transmission method that uses high-frequency electromagnetic waves for point-to-point communication.

#### Why Do We Need It?

- Building-to-building connectivity.
- Remote network connectivity.
- ISP backhaul.
- Mobile tower connectivity.

#### Requirements

1. Microwave Antennas.
2. Clear Line of Sight (LOS).
3. Proper Antenna Alignment.
4. Compatible Radio Equipment.
5. Frequency Planning.

#### Example

Building A
  |
Microwave Antenna
  |
  | Wireless Microwave Link
  |
Microwave Antenna
  |
Building B

---

### 3.7 Infrared Communication

**Definition:**

Infrared communication is a short-range wireless transmission technology that uses infrared light signals.

#### Characteristics

- Short communication range.
- Usually requires Line of Sight.
- Cannot normally pass through walls.
- Not affected by ordinary RF interference.

#### Usage

- TV Remote Controls.
- Infrared Sensors.
- Short-range Device Communication.

---

### 3.8 Satellite Communication

**Definition:**

Satellite communication is a wireless communication technology that uses satellites to relay electromagnetic signals between distant ground stations.

#### Why Do We Need It?

- Remote Internet connectivity.
- Maritime communication.
- Aviation communication.
- Disaster recovery.
- Rural connectivity.

#### Limitations

- High deployment cost.
- Signal latency.
- Weather-related signal degradation.
- Antenna alignment requirements.

GEO satellites generally introduce higher latency than LEO satellites.

---

## 4. Network Diagram

### 4.1 Enterprise Network Topology

Internet
   |
ISP Router
   |
Firewall
   |
Core Switch
   |
   | Fiber Optic Backbone
   |
   +-------------------+
   |                   |
Access Switch 1    Access Switch 2
   |                   |
   | Cat6 UTP          | Cat6 UTP
   |                   |
  PCs                 PCs
  IP Phones           IP Phones
  Printers             Wireless APs

### 4.2 Data Center Connectivity

             Core Switch
                  |
          Fiber / DAC Uplink
                  |
             Access Switch
                  |
         +--------+--------+
         |                 |
      Server 1          Server 2
         |                 |
       Ethernet          Ethernet

### 4.3 Fiber Communication Flow

Sender
  |
Electrical Data
  |
Optical Transmitter
  |
Light Signal
  |
Fiber Optic Cable
  |
Optical Receiver
  |
Electrical Data
  |
Receiver

### 4.4 Wireless Communication Flow

Wireless Client
      |
      | Radio Signal
      |
Wireless Access Point
      |
      | Ethernet Cable
      |
Access Switch
      |
Core Network

---

## 5. Important Terms

| Term | Definition |
|---|---|
| Bandwidth | Maximum capacity of a communication channel |
| Throughput | Actual successful data transfer rate |
| Latency | Time required for data to travel |
| Attenuation | Reduction in signal strength |
| EMI | Electromagnetic Interference |
| Crosstalk | Unwanted signal coupling between adjacent channels |
| Noise | Unwanted signal that affects communication |
| Distortion | Change in the original signal shape |
| UTP | Unshielded Twisted Pair |
| STP | Shielded Twisted Pair |
| SMF | Single Mode Fiber |
| MMF | Multimode Fiber |
| OS1 / OS2 | Single Mode Fiber categories |
| OM1–OM5 | Multimode Fiber categories |
| RJ45 | Common name for an 8P8C Ethernet modular connector |
| LC | Lucent Connector |
| SC | Subscriber Connector |
| SFP | Small Form-factor Pluggable |
| SFP+ | Enhanced SFP form factor |
| DAC | Direct Attach Copper |
| PHY | Physical Layer transceiver technology |
| LOS | Line of Sight |
| RF | Radio Frequency |
| PoE | Power over Ethernet |
| ODF | Optical Distribution Frame |
| MDF | Main Distribution Frame |
| IDF | Intermediate Distribution Frame |
| OTDR | Optical Time Domain Reflectometer |
| DOM | Digital Optical Monitoring |
| T568A | Ethernet cable termination scheme |
| T568B | Ethernet cable termination scheme |

### 5.1 Transmission Impairments

**Attenuation:**

Gradual reduction in signal strength as it travels through a medium.

Mitigation:
- Use appropriate cable.
- Follow maximum distance limits.
- Use repeaters or optical amplifiers when required.

**Distortion:**

Changes in the original signal shape during transmission.

Mitigation:
- Proper transmission medium.
- Signal conditioning.
- Equalization.

**Noise:**

Unwanted signals that interfere with data transmission.

Mitigation:
- Shielding.
- Filtering.
- Proper grounding.
- Fiber Optic Cable.

**Crosstalk:**

Unwanted signal coupling between adjacent communication channels.

Mitigation:
- Twisted pairs.
- Proper cable termination.
- Better cable categories.

### 5.2 Important IEEE Standards

| Standard | Description |
|---|---|
| IEEE 802.3 | Ethernet |
| IEEE 802.3u | Fast Ethernet |
| IEEE 802.3ab | 1000BASE-T |
| IEEE 802.3z | Gigabit Ethernet over Fiber |
| IEEE 802.3ae | 10 Gigabit Ethernet |
| IEEE 802.3an | 10GBASE-T |
| IEEE 802.3bz | 2.5GBASE-T / 5GBASE-T |
| IEEE 802.3af | PoE |
| IEEE 802.3at | PoE+ |
| IEEE 802.3bt | Higher-power PoE |
| IEEE 802.11 | Wireless LAN |

### 5.3 Other Cabling Standards

| Standard | Organization | Purpose |
|---|---|---|
| ANSI/TIA-568 | TIA | Structured Cabling |
| ANSI/TIA-569 | TIA | Pathways and Spaces |
| ANSI/TIA-606 | TIA | Cabling Administration |
| ANSI/TIA-607 | TIA | Grounding and Bonding |
| ISO/IEC 11801 | ISO/IEC | Generic Cabling |
git
---

## 6. Configuration

Transmission media is a physical-layer concept. It does not have a single Cisco IOS configuration.

However, network interfaces must be configured and tested according to the connected medium and equipment.

### 6.1 Basic Ethernet Interface Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/1
 description PC-TO-SWITCH
 switchport mode access
 speed auto
 duplex auto
 no shutdown

end
write memory