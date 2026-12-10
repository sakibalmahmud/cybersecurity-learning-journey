# Wireshark – The Basics

**Link:** https://tryhackme.com/room/wiresharkthebasics

**Category:** Network Analysis

## Installation (Kali Linux)

You can install Wireshark on Kali Linux using the following commands:

**Step 1: Update package lists**
```bash
sudo apt update
```

**Step 2: Install Wireshark**
```bash
sudo apt install wireshark -y
```

**Step 3: Open Wireshark**
```bash
wireshark
```

**Alternative:** Search for Wireshark in the Kali Linux application menu.

## Introduction

Wireshark is an open-source, cross-platform network packet analyzer capable of capturing and investigating live network traffic and inspecting packet capture (PCAP) files.

### GUI and Data

Wireshark's GUI opens with a single all-in-one page, which helps users investigate traffic in multiple ways. At first glance, five sections stand out.

| Section | Description |
|---|---|
| **Toolbar** | Contains multiple menus and shortcuts for packet capturing and processing, including filtering, sorting, summarizing, exporting, and merging. |
| **Display Filter Bar** | The main query and filtering section used to filter captured packets. |
| **Recent Files** | Lists recently investigated files. You can reopen a listed file by double-clicking it. |
| **Capture Filter and Interfaces** | Displays available network interfaces and allows users to configure capture filters. A network interface (e.g., `lo`, `eth0`, and `ens33`) connects a computer to a network. |
| **Status Bar** | Displays tool status, the active profile, and packet information. |

**Different internal settings and features:**

- **Colouring Packets:** You can use the right-click menu or **View → Coloring Rules** to manage packet-colouring rules.
- **Traffic Sniffing:** Click the blue shark-fin button to start capturing network traffic. Click the red stop button to stop capturing.
- **View File Details:** You can view capture-file details through **Statistics → Capture File Properties** or the PCAP file properties option.

### Packet Navigation

Wireshark calculates the number of investigated packets and assigns a unique number to each packet. This helps the analysis process for large captures and makes it easier to return to a specific point in an event.

- **Go to Packet:** Use the **Go** menu or toolbar to navigate to a specific packet.
- **Find Packet:** Use **Edit → Find Packet** to search inside packets for a particular event of interest.
- **Mark Packet:** Use the **Edit** menu or right-click menu to mark or unmark packets.
- **Time Display Format:** Use **View → Time Display Format** to change the time display format.
- **Expert Information:** Use the lower-left section of the status bar or **Analyze → Expert Information** to view available information entries in a dialogue box. It shows packet numbers, summaries, protocol groups, and occurrence counts.

### Packet Filtering

While investigating a capture file, you can click the field you want to filter and use the right-click menu or **Analyze → Apply as Filter** to filter a specific value.

- **Conversation Filter:** Use the right-click menu or **Analyze → Conversation Filter** to filter conversations.
- **Colourise Conversation:** Use the right-click menu or **View → Colourise Conversation** to apply colours to conversations.
- **Follow Stream:** Use the right-click menu or **Analyze → Follow → TCP/UDP/HTTP Stream** to follow a traffic stream.
- **Filter By Protocol Name:** To filter by protocol name, type the protocol name into the display filter bar and press Enter.

**Filter by Port Number:**

Use the following structures:

```bash
tcp.port == <port number>
udp.port == <port number>
```

**Filter By IP Address:**

To filter for a specific IP address:

```bash
ip.addr == <IP address>
```

**Some Common Display Filters:**

| Filter | Description |
|---|---|
| `http` | Displays HTTP packets. |
| `dns` | Displays DNS packets. |
| `tcp` | Displays TCP packets. |
| `udp` | Displays UDP packets. |
| `icmp` | Displays ICMP packets. |
| `ip.src == <IP>` | Filters packets by source IP address. |
| `ip.dst == <IP>` | Filters packets by destination IP address. |
| `tcp.port == 80` | Displays TCP packets using port 80. |
| `tcp.flags.syn == 1` | Displays TCP packets with the SYN flag set. |
