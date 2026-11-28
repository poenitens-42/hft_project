# HFT_Experimental

A learning project for low-latency market-data ingest on Linux: an XDP/eBPF feed handler
that hands messages to userspace through a BPF ring buffer, a second receiver built on
AF_XDP sockets, a UDP exchange simulator, a veth test bed, and latency measurement for both
paths.

Everything here runs on a laptop whose NICs have no native XDP support, so all results are
in **generic (SKB) mode** and **copy mode**. The project demonstrates the mechanisms and
measures them honestly. It does **not** demonstrate production kernel-bypass latency
(see [Limitations](#limitations)).

The limit order book is a separate project and is not part of this repo. This repo covers
the path from the wire to parsed messages in userspace.

## Architecture

```
[feed_sim]  UDP to port 9000, 14-byte message (+ optional 8-byte sender timestamp)
     |
     |   loopback, or a veth pair into a separate network namespace
     v
  XDP hook (generic/SKB mode: runs after the kernel has already allocated an skb)
     |
     +--> Path 1: xdp_feed_handler.c ---- BPF ring buffer ----> feed_loader (C++)
     |      parses and validates in the kernel, stamps bpf_ktime_get_ns(),
     |      COPIES each message into the ring buffer, then returns XDP_PASS,
     |      so the packet ALSO continues up the normal kernel network stack
     |
     +--> Path 2: xsk_redirect.c ---- AF_XDP socket (UMEM) ----> feed_xsk (C++)
            redirects port-9000 UDP to the AF_XDP socket on that RX queue;
            in copy mode the kernel COPIES each packet into UMEM, and the
            packet does not go up the IP/UDP stack; feed_xsk parses it in place.
            Everything else (ARP, other ports) is passed to the kernel as usual.
```

Neither path is zero-copy on this hardware. Path 1 never bypasses the kernel stack (it
returns `XDP_PASS`). Path 2 skips the IP/UDP layers for feed packets, but in generic mode the
driver and skb allocation costs are already paid before XDP runs.

## Components

| File | What it does |
|---|---|
| `xdp/feed_proto.h` | Shared wire format (`wire_msg`, `wire_trailer`), ring-buffer event (`feed_event`) and counters (`feed_stats`); used by both C and C++ |
| `xdp/xdp_feed_handler.c` | Path 1 kernel program. Ethernet, IPv4 (real header length from `ihl`), UDP port 9000; rejects fragments and short datagrams (uses the UDP length, not the frame length); reads the optional sender timestamp; per-CPU counters for UDP packets, feed packets, bytes, malformed packets and ring-buffer-full losses; 1 MiB ring buffer; returns `XDP_PASS` |
| `xdp/feed_loader.cpp` | Path 1 receiver. Loads and attaches the program itself (by name, no hardcoded map ids), busy-polls the ring buffer, prints p50/p90/p99/p99.9/max latency and the XDP counters on exit |
| `xdp/xsk_redirect.c` | Path 2 kernel program. Redirects IPv4 UDP port 9000 into the `XSKMAP` entry for the RX queue; passes everything else, and passes the feed packet too if no socket is bound |
| `xdp/feed_xsk.cpp` | Path 2 receiver. 16 MiB UMEM (4096 frames of 4096 bytes), fill and RX rings, single RX queue, busy-poll with need-wakeup; parses Ethernet/IPv4/UDP by hand with bounds checks; reports receive rate, sender-to-userspace latency percentiles and the kernel's `XDP_STATISTICS` drop counters |
| `tools/feed_sim.cpp` | Exchange simulator. Batched `sendmmsg`, paced or max rate, reports the rate it actually achieved, optional sender timestamp |
| `tools/veth_setup.sh` | Creates/removes a virtual cable: `vtx` 10.99.0.1 (root namespace) <-> `vrx` 10.99.0.2 (namespace `xdprx`) |
| `xdp/xdp_counter.c` | Early packet/byte counter experiment. Not built and not part of the pipeline |

### Wire format

One message per UDP datagram, big-endian, packed:
type (1: `A` add, `C` cancel, `T` trade), order id (4), side (1: `B`/`S`),
price x 10000 (4), quantity (4) = **14 bytes**.

With `ts=1` the simulator appends the sender's `CLOCK_MONOTONIC` time (8 bytes, host byte
order), making 22 bytes. Both receivers use it to report sender-to-userspace latency. That
clock is shared by all processes and namespaces on one machine, so it is only meaningful
when sender and receiver run on the same host.

### What each latency number means

| Receiver | Metric | From | To |
|---|---|---|---|
| `feed_loader` | XDP stamp -> userspace (always) | `bpf_ktime_get_ns()` inside the XDP program | `clock_gettime(CLOCK_MONOTONIC)` when the event is read |
| `feed_loader` | sender stamp -> userspace (with `ts=1`) | sender's stamp in `feed_sim` | same as above |
| `feed_xsk` | sender stamp -> userspace (with `ts=1`) | sender's stamp in `feed_sim` | `CLOCK_MONOTONIC` when the descriptor is read from the RX ring |

The XDP stamp is taken after the driver and, in generic mode, after skb allocation, so it
excludes everything before the XDP hook. None of these are NIC hardware timestamps.

## Build

Dependencies: `clang` (BPF target), `g++` (C++17), `libbpf-dev`, plus `libxdp-dev` for the
AF_XDP receiver and `iproute2` for the veth script.

```bash
make          # xdp/xdp_feed_handler.o, xdp/feed_loader, tools/feed_sim
make xsk      # xdp/xsk_redirect.o, xdp/feed_xsk  (needs libxdp-dev; not part of `make`)
make clean
```

## Run

Run from the repo root: both receivers load their BPF object from a relative path
(`xdp/xdp_feed_handler.o`, `xdp/xsk_redirect.o`; override with `-o`). Receivers need root.

### Command-line reference

```
feed_loader <iface> [-o obj] [-n] [-v] [-e]
  -n  native (driver) XDP instead of generic/SKB   -v  print every message (slow)
  -e  epoll-wait instead of busy-polling

feed_xsk <iface> [-o obj] [-q queue] [-n] [-z] [-v]
  -q  RX queue id (default 0)                      -n  native (driver) XDP
  -z  REQUEST zero-copy (default is copy mode)     -v  print every message (slow)

feed_sim [dest_ip=127.0.0.1] [count=100000] [pps=10000, 0=max] [batch=32, 1..1024] [ts=0|1]
```

`feed_xsk` uses copy mode unless you pass `-z`. `-z` only asks for zero-copy: socket
creation fails unless the driver supports AF_XDP zero-copy, which needs native mode (`-n`) on
a supported NIC. Neither works on this laptop's NICs.

`feed_sim` takes its sender timestamp when it builds a batch, so use `batch=1` for latency
runs. Larger batches are for throughput runs.

### Loopback (ring-buffer path only)

```bash
sudo ./xdp/feed_loader lo                      # terminal 1
./tools/feed_sim 127.0.0.1 100000 10000        # terminal 2
# Ctrl-C terminal 1 for percentiles and counters
```

### Veth test bed (both paths)

Loopback is a shortcut inside one stack; the veth pair makes packets cross an interface into
a separate network namespace. Run one receiver at a time: each attaches with
"only if nothing is attached" and detaches on a clean exit (Ctrl-C).

```bash
sudo tools/veth_setup.sh up

# receiver, pick one:
sudo ip netns exec xdprx ./xdp/feed_xsk vrx
sudo ip netns exec xdprx ./xdp/feed_loader vrx

# sender, in the root namespace:
./tools/feed_sim 10.99.0.2 50000 10000 1 1      # latency: paced 10k msg/s, batch 1, timestamps
./tools/feed_sim 10.99.0.2 1000000 0 32 0       # throughput: max rate, batch 32, no timestamps

sudo tools/veth_setup.sh down
```

## Results so far

Development laptop (AMD Ryzen 7 7730U), generic XDP mode, copy mode for AF_XDP. These are
single or few runs, not a controlled benchmark; treat differences under about 20% as noise.

| Test | Result |
|---|---|
| Loopback, ring-buffer path, 1M messages, loader pinned to its own core | 0 lost; XDP stamp -> userspace p50 80 ns, p99 130 ns, p99.9 651 ns |
| Veth, 50k messages paced at 10k msg/s, sender stamp -> userspace | AF_XDP p50 2.3-2.7 us, p99 3.5-4.6 us (across runs); ring buffer p50 2.6 us, p99 4.5 us |
| Veth, ring-buffer path, 1M messages at max rate | 0 lost; sender achieved about 174k msg/s |
| Veth, AF_XDP at max rate | not measured yet |

Interpretation: about 80 ns passes between the XDP program and userspace, while
sender-to-userspace is about 2.5 us, so almost all of the latency happens before XDP runs
(the sender's system call, the veth hop, the kernel receive path up to the generic XDP hook).
In generic mode neither receive path can remove that part, which is why the two paths are
indistinguishable here. The 174k msg/s figure is the sender's rate, not a receiver ceiling.

## Limitations

- **Not kernel bypass in the performance sense.** Generic (SKB) mode runs XDP after the
  kernel has allocated the packet. Path 1 also returns `XDP_PASS`, so the full stack still
  processes every feed packet, and each message is copied into the ring buffer.
- **No zero-copy.** Path 1 always copies. Path 2 runs in copy mode; AF_XDP zero-copy needs
  native XDP plus driver zero-copy support, which neither of this laptop's NICs (wired or
  WiFi) has: as far as checked in the kernel source (master, not this exact kernel), neither
  `r8169` nor `mt7921e` implements native XDP. Real numbers need a supported NIC (for
  example Intel or Mellanox) or a suitable cloud instance.
- **Unequal comparison.** Path 1 sends every feed packet up the kernel stack as well, Path 2
  does not, so the two are not yet compared at equal load. An `XDP_DROP` option for Path 1 is
  planned.
- One message per UDP datagram; no MoldUDP64/ITCH framing, sequence numbers or gap detection.
- Single RX queue, single receive thread.
- IP-options and fragment handling are implemented but not exercised by tests. There is no
  automated test suite yet.

## Stack and hardware

- Development machine: Lenovo ThinkBook 15 G5 ABP, AMD Ryzen 7 7730U, 16 GiB, Ubuntu 24.04, Linux 7.0.0-31
- Wired NIC: Realtek RTL8111 (`r8169`); WiFi: MediaTek MT7921 (`mt7921e`)
- Userspace: C++17, libbpf, libxdp. Compilers: Clang 18 (BPF target), GCC 13

## Roadmap

1. Fair comparison: `XDP_DROP` option for Path 1, AF_XDP max-rate run
2. Try native mode (`-n`) on the veth pair, which has native XDP in its driver; still no zero-copy
3. MoldUDP64 / ITCH 5.0 framing, several messages per packet, sequence-gap detection
4. Hand-off to the order book project: fixed message struct and a single-producer single-consumer ring
5. Multi-queue AF_XDP and zero-copy on a NIC with native support; DPDK receiver for comparison
6. Automated tests (malformed, fragmented and IP-options packets)
