# TCPDump

### Introduction

TCPDump is a command-line packet analyzer tool. It captures network packets and displays information about the traffic traveling through a network interface.

**Note:**
- To capture packets, you generally need root (`sudo`) privileges.
- You need to specify the network interface you want to monitor. Use `ip a s` to identify available interfaces.

**Example:**

```bash
sudo tcpdump -i eth0 -c 5 -n
```

This command captures 5 packets from the `eth0` interface without resolving IP addresses and port numbers into names.

**Here are some specific commands with flags for capturing data:**

| Command | Explanation |
|---|---|
| `tcpdump -i INTERFACE` | Captures packets on a specific network interface. Example: `sudo tcpdump -i eth0` |
| `tcpdump -w FILE` | Writes captured packets to a file. Example: `sudo tcpdump -i eth0 -w capture.pcap` |
| `tcpdump -r FILE` | Reads captured packets from a file. Example: `tcpdump -r test.pcap` |
| `tcpdump -c COUNT` | Captures a specific number of packets. Example: `sudo tcpdump -i eth0 -c 5` |
| `tcpdump -n` | Prevents resolving IP addresses and port numbers into names. |
| `tcpdump -nn` | Disables name resolution for addresses and ports, displaying them numerically. |
| `tcpdump -v` | Displays more detailed packet information. Verbosity can be increased using `-vv` and `-vvv`. |

### Filtering Expressions

We don't always need every piece of network information. We can use different filtering expressions to capture only the packets we are interested in.

| Command | Explanation |
|---|---|
| `tcpdump host IP` or `tcpdump host HOSTNAME` | Filters packets by IP address or hostname. Example: `sudo tcpdump -i eth0 host 192.168.0.1 -w file.pcap` |
| `tcpdump src host IP` | Filters packets from a specific source host. |
| `tcpdump dst host IP` | Filters packets going to a specific destination host. |
| `tcpdump port PORT_NUMBER` | Filters packets by port number. Example: `sudo tcpdump -i eth0 port 80` |
| `tcpdump src port PORT_NUMBER` | Filters packets by the specified source port number. |
| `tcpdump dst port PORT_NUMBER` | Filters packets by the specified destination port number. |
| `tcpdump PROTOCOL` | Filters packets by protocol. Examples: `ip`, `ip6`, `icmp`, and `tcp`. Example: `sudo tcpdump -i eth0 tcp` |

### Logical Operators

We can execute more than one filtering condition using logical operators.

**Three main filtering operators:**

| Operator | Explanation | Example |
|---|---|---|
| `and` | Both conditions must be true. | `sudo tcpdump -i eth0 tcp and port 80` |
| `or` | Either condition can be true. | `sudo tcpdump -i eth0 port 80 or port 443` |
| `not` | Excludes packets matching a condition. | `sudo tcpdump -i eth0 not port 22` |

**Piping (`|`):**

Piping is a Linux shell operator, not a TCPDump filtering operator. It sends the output of one command to another command.

Example:

```bash
sudo tcpdump -i eth0 -n | grep "192.168.0.1"
```

This sends TCPDump's output to `grep`, which displays matching lines.

### Display Packet

| Command | Explanation |
|---|---|
| `tcpdump -q` | Quick and quiet: displays brief packet information. |
| `tcpdump -e` | Includes link-layer header information, such as MAC addresses. |
| `tcpdump -A` | Displays packet contents in ASCII format. |
| `tcpdump -xx` | Displays packet contents in hexadecimal format, including the link-layer header. |
| `tcpdump -X` | Displays packet contents in both hexadecimal and ASCII formats. |
