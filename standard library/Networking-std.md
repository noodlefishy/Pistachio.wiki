[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Network Interface & Sockets (`lib/net.lx`)

The **Net** library is the high-level software abstraction for Pistachio's Hardware Socket Controller (`0xFF70`–
`0xFF78`). It manages state transitions, blocking reads, and payload formatting for both TCP and UDP protocols.

---

## Architecture Modes

The hardware supports two distinct network modes, handled transparently by the subroutines:

* **UDP Word Mode (`net_open_udp_word`)**: Transmits raw 16-bit binary words natively. Perfect for high-speed,
  low-latency inter-Pi clusters, streaming game grids, or P2P synchronization without string encoding overhead.
* **TCP Byte Mode (`net_open_tcp_byte`)**: Automatically truncates and streams the lower 8 bits (ASCII) of your words
  over a reliable, connection-oriented stream. Used for speaking to the outside internet, fetching HTTP web APIs, and
  communicating with non-Pistachio systems.

---

## API Summary

| Subroutine & Signature                              | Description                                            | Clobbers | Blocks |
|-----------------------------------------------------|--------------------------------------------------------|:--------:|:------:|
| `net_open_udp_word(r1: Short) -> Unit`              | Binds a connectionless UDP socket on local port `r1`.  | `r2, r3` |  Yes   |
| `net_open_tcp_byte(r1: Short) -> Unit`              | Initializes a TCP socket on local port `r1`.           | `r2, r3` |  Yes   |
| `net_set_target(r1: String, r2: Short) -> Unit`     | Resolves hostname `r1` (e.g. `"wttr.in"`) & port `r2`. |   None   |   No   |
| `net_tcp_connect() -> Unit`                         | Connects to target IP and completes TCP handshake.     | `r1, r2` |  Yes   |
| `net_rx_len() -> r1: Short`                         | Returns the exact number of words waiting in RX FIFO.  |   `r2`   |   No   |
| `net_read_array(r1: ShortArray, r2: Short) -> Unit` | Reads exactly `r2` words from network into RAM `r1`.   |   `r3`   |  Yes   |
| `net_send_array(r1: ShortArray, r2: Short) -> Unit` | Transmits `r2` binary words from RAM `r1`.             |   `r3`   |   No   |
| `net_send_string(r1: String) -> Unit`               | Transmits a null-terminated string over the wire.      | `r2, r3` |   No   |
| `net_close() -> Unit`                               | Forcibly shuts down the active socket.                 |   `r1`   |   No   |

---

## Examples

### Scenario A: Fetching data from a Web API (TCP)

```assembly
    // 1. Open TCP Socket
    movi r1 #0
    call net_open_tcp_byte

    // 2. Resolve DNS and connect to HTTP server
    movi r1 api_domain
    movi r2 #80
    call net_set_target
    call net_tcp_connect

    // 3. Send HTTP GET Request
    movi r1 http_request
    call net_send_string

    // 4. Await response and read to buffer
    movi r1 buffer
    movi r2 #100
    call net_read_array
```
### Scenario B: Synchronizing Data with another Pi (UDP)
```assembly
// 1. Bind local P2P port 9000
movi r1 #9000
call net_open_udp_word

    // 2. Set target to Pi hostname on your LAN
    movi r1 peer_hostname
    movi r2 #9000
    call net_set_target

    // 3. Blast 4K generation buffer to peer instantly!
    movi r1 grid_a
    movi r2 #4096
    call net_send_array
```