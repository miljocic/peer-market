# PeerMarket

A decentralized peer-to-peer marketplace with no central server — every node stores and maintains part of the shared listings database. Built in Java on top of a **Chord DHT ring** as a distributed systems project.

## What it does

| Command | Description |
|---|---|
| `list_item <id> <name> <qty>` | Lists a new item. The node becomes its owner; the listing is stored in the DHT and replicated to a backup. |
| `search <name>` | Searches the whole ring and reports who's selling the item and how much they have. |
| `subscribe <ip:port>` | Subscribes to a node — get notified whenever that node lists something new. |
| `buy <id> <qty>` | Buys an item inside a critical section, protected by a distributed fair mutex. |
| `stop` | Gracefully shuts a node down (its listings hand off to its backup). |
| `info`, `successor_info`, `pause <ms>` | Debug/utility commands. |

## How it works

- **Topology — Chord ring.** Each node's finger table has `log2(ring size)` entries, so both hop count and neighbor count scale logarithmically with the number of nodes. There's no single point of failure or bottleneck; nodes joining or leaving trigger a live restructuring (`NEW_NODE` / `WELCOME` / `UPDATE` / `NODE_DOWN`).
- **Bootstrap server** is only used for the very first handshake — it hands a new node the address of one random active peer (or -1 if it's the first node) and then steps out of the picture entirely. It has no knowledge of the ring's structure; the system is fully self-organizing after that.
- **Distributed fair mutex — Suzuki-Kasami.** A single token circulates the ring; its FIFO queue guarantees fair access and prevents double-spending, since a listing's quantity only ever changes while a node is holding the token.
- **Two-phase failure detection.** A weak timeout raises a suspicion and asks a third node to confirm it; a confirmed suspicion plus an expired strong timeout triggers a takeover — the backup becomes the new owner of the failed node's listings.
- **Replication.** Every listing is also stored on its successor node, so listings survive a node failure without loss.
- **Realistic network simulation.** Messages are sent asynchronously with randomized delay, so channels aren't FIFO even on a single machine — closer to how an actual distributed network behaves.

## Project structure

```
PeerMarket/
├── src/
│   ├── app/          # Core node logic: ChordState, SuzukiKasami, FailureDetector,
│   │                 # BootstrapServer, ServentMain, AppConfig
│   ├── cli/          # Command-line parser and per-command classes
│   │   └── command/
│   └── servent/      # Message handling
│       ├── handler/  # One handler per message type
│       └── message/  # One class per message type
└── test/
    ├── servent_list.properties   # Node/ring configuration
    ├── input/                    # Per-node command scripts
    └── output/, error/           # Captured stdout/stderr per node
```

## Running it

**IntelliJ (recommended):**
1. Open the project — `src` is already set as the source root.
2. Run `app.MultipleServentStarter` (a run configuration for it is already included).

This compiles the project, starts the bootstrap server, then spins up each node as its own process, piping `test/input/serventN_in.txt` → `test/output/serventN_out.txt`.

**Command line:**
```powershell
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp out app.MultipleServentStarter test
```

Or run each node manually, in its own terminal:
```powershell
java -cp out app.BootstrapServer 2000
java -cp out app.ServentMain test/servent_list.properties 0
```

## Configuration

Set in `test/servent_list.properties`:
- `servent_count` — number of nodes
- `chord_size` — max Chord key space (power of 2)
- `failure.weak.limit` / `failure.strong.limit` — failure-detection timeouts (ms)
- `serventN.port` — listening port per node

## Tech stack

Java, plain sockets and threads — no external frameworks or libraries.
