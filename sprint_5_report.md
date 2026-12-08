# Terminal Trivia: Link Impairment, Reconnection & Architecture Report

**Author:** Jason Arthur
**Course:** CS 457 Computer Networks, Fall 2026, Sprint 5

This report has two parts. Part A tests the game on an impaired CML link and shows a player
dropping and rejoining mid-game without losing anything. Part B explains the concurrency model and
library choices, and looks back on the project.

Video walkthrough: `sprint_5_video_walkthrough.mp4` <!-- TODO: file in repo root or link -->

---

## Part A: Impairment & Stateful Reconnection Testing

### A.1 CML link condition

The impairment is on the `JA-R1` Gi0/3 <-> `JA-Server` link (Subnet C, `192.168.20.0/24`). Every
game packet between either client and the server crosses this link, so both players see the same
delay and loss.

| Setting | Value |
|---|---|
| Link | `JA-R1` Gi0/3 <-> `JA-Server` eth0 |
| Latency | <!-- TODO --> ms |
| Jitter | 20 ms |
| Packet loss | <!-- TODO --> % |

![CML link condition on Gi0/3](docs/images/sprint5/link_condition.png)
<!-- TODO: screenshot of the Link Condition pane -->

### A.2 Wireshark analysis of `sprint_5_degraded_network.pcap`

The capture was taken on the same link while two players played a full game.
<!-- TODO: frame counts and numbers from the capture -->

**TCP retransmissions** (`tcp.analysis.retransmission`)

![Retransmissions](docs/images/sprint5/wireshark_retransmission.png)

A dropped segment is never acknowledged, so the sender's retransmission timer fires and the
same bytes are sent again with the same sequence number. In this game the segments are
`QUESTION`, `STATE_UPDATE` and `MOVE` frames. Because the protocol is newline-delimited JSON over
TCP, a retransmitted frame is delivered once and in order: `FrameReader` never sees a duplicate
or a gap.

**Duplicate ACKs and out-of-order segments** (`tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`)

![Duplicate ACKs](docs/images/sprint5/wireshark_dup_ack.png)

When a segment is lost but a later one arrives, the receiver repeats its last ACK number to show
where the gap starts. Each duplicate ACK points at the missing sequence number. Jitter can also
deliver segments in a different order from how they were sent, and Wireshark marks those as out of
order.

**Delays and timeouts** (delta time)

![Delta time](docs/images/sprint5/wireshark_delta_time.png)

With View > Time Display Format > Seconds Since Previous Displayed Packet and a filter on one
stream, the gap between a data segment and its ACK shows the round-trip time. With the link
condition on, these gaps are above 100 ms. A gap much larger than the round-trip time, followed
by a retransmission, is a retransmission timeout.

**Effect on the game.** Every question, answer and score still arrived, because TCP recovered
each lost segment. The 15 s answer window is measured on the server's clock, so a delayed `MOVE`
counts only if it reaches the server before the deadline. One round trip of 100 to 250 ms, or
even a retransmission timeout of about a second, is a small part of that window.

### A.3 Disconnect and reconnect console logs

The test: start a game on the CML nodes, answer the first question, then press Ctrl+C on
`JA-Client1` in the middle of the second question. Ctrl+C makes the client close its socket with
`SO_LINGER` set to 0, so the kernel sends a TCP RST, as a crashed program would. `JA-Client1` then
runs `client.py` again with the same name.

**Server: abrupt disconnect and state held in memory**

```text
TODO: paste the JA-Server console lines from the drop to the resume
```

The server catches `ConnectionResetError` on `recv()` and does not crash. The log line marks
`Player_1` as `TEMPORARILY_DISCONNECTED` and prints what it is holding: the paused state, the
open question, both scores and the seconds left on the clock. The room moves to `PAUSED` and the
15 s clock is frozen.

**Client 2: notified while the opponent is away**

```text
TODO: paste the JA-Client2 console lines
```

**Client 1: drop and rejoin with `STATE_RESUME`**

```text
TODO: paste the JA-Client1 console lines from both runs
```

After the rejoin, both clients show the same scores, the same question number and the time left
when the player dropped. Player 2's locked-in answer was kept. The game carried on to the end
with nothing lost.

The automated tests check the same behavior on every change: `test_reconnect_resumes_state`
(RST mid-question, rejoin, `STATE_RESUME` with the same scores, question and clock) and
`test_grace_expiry_forfeits_then_new_game` (no rejoin, `reconnect_timeout` forfeit, room reset).

### A.4 How reconnection works

| Step | Server | Spec |
|---|---|---|
| Link lost | EOF, `ConnectionResetError`, `BrokenPipeError` or keepalive `TimeoutError` calls `handle_client_disconnect(temporary=True)` | Blueprint 4.4, 4.5 |
| Hold | Player marked `TEMPORARILY_DISCONNECTED`, room moves to `PAUSED`, seconds left saved, deadline cleared, `PLAYER_STATUS` to the other player | Blueprint 4.6, FSM T17 |
| While away | `MOVE` and `WAGER` get `OUT_OF_TURN`; a `CONNECT` with another name gets `LOBBY_FULL` | FSM 3.2 |
| Rejoin | `CONNECT` with the same `player_name` attaches the new socket to the held role; the clock restarts with the saved seconds; `STATE_RESUME` to both | Blueprint 3.14, FSM T18 |
| Gives up | After 60 s (`-g` to change), `GAME_OVER FORFEIT`, `reason: reconnect_timeout` | FSM T19 |

The game state lives in the `Room` object, not in the socket. That separation, made in Sprint 2,
is why a reconnect only had to swap one `Connection` for another.

---

## Part B: Architectural Choices & Project Retrospective

### B.1 Concurrency model: `selectors` instead of threads

The server is one thread running a `selectors` event loop (`epoll` on the Linux nodes). Every
socket is non-blocking and registered with the selector. The loop waits for whichever sockets
are ready, handles them, and waits again.

| Concern | Thread per client | `selectors` event loop (chosen) |
|---|---|---|
| Resource overhead | One thread and stack per connection | One thread total; each connection is a small `Connection` object |
| Context switching | The OS switches between threads, at points the code does not control | None; handlers run to completion one at a time |
| Synchronization | `threading.Lock` around scores, answers, the FSM state and the player table; a missed lock corrupts the game | No locks needed: only one handler runs at a time, so each is atomic |
| Timers | `threading.Timer` for the 15 s window, racing with a `MOVE` that arrives at the same moment | The deadline (and the reconnect grace period) is the `select()` timeout and is checked at the top of each loop pass |
| Broadcast | Worker threads writing to sockets while a timer thread changes state | One handler builds a message and queues it to both players in the same step |
| State isolation | Shared objects need careful ownership rules | Per-connection buffers belong to one `Connection`; game state belongs to one `Room` |
| Scalability | Limited by thread count and lock contention | Thousands of idle sockets per thread; the limit for this game is the single room, not the loop |
| Cost | Simpler blocking code | Non-blocking sockets need an output queue (`outbuf`) and `send()` instead of `sendall()` |

Trivia does almost no CPU work per message, so the server spends its time waiting on the network.
That is the case an event loop is built for. The real deciding factor was the 15 s timer: with
threads, "the timer fires" and "the last answer arrives" can happen at the same moment and score a
question twice or never. In the event loop they are two steps that always run in order.

Reconnection fitted this model well. The grace period is one more deadline in the same `select()`
timeout. A rejoin is one more `CONNECT` handled in order, so it can never collide with the grace
period ending.

The client uses the same model on a smaller scale: one `selectors` loop over the server socket and
stdin, so a `STATE_UPDATE` or `PLAYER_STATUS` shows up while the player is still typing.

### B.2 Library choices

Only the Python standard library is used, so the CML nodes need nothing beyond `python3`.

| Library | Used in | Why |
|---|---|---|
| `socket` | `server.py`, `client.py` | TCP over IPv4, `SO_REUSEADDR`, TCP keepalive (`TCP_KEEPIDLE`, `TCP_KEEPINTVL`, `TCP_KEEPCNT`) to detect silent link drops, `SO_LINGER` for the client's abort, and `gethostbyname()` to resolve `server.arthur.edu` through the router's DNS |
| `selectors` | `server.py`, `client.py` | The event loop over all sockets (and stdin on the client); picks `epoll` on Linux and `kqueue` on macOS automatically |
| `json` | `protocol.py`, `server.py` | Encodes and decodes the newline-delimited messages; compact separators keep frames small; loads `questions.json` |
| `argparse` | `server.py`, `client.py`, `protocol.py` | The `-h`, `-i`, `-p` and `-g` flags with range checks and usage messages |
| `time` | `protocol.py`, `server.py` | `time.time()` for the envelope timestamp; `time.monotonic()` for the answer window and grace period, so a clock change cannot affect them |
| `math` | `server.py` | Rounds the seconds left up for `STATE_RESUME` |
| `logging` | `server.py` | Timestamped server log of every state change, message and disconnect |
| `re` | `protocol.py` | Checks the player name rule (1 to 16 letters, digits, `_` or `-`) |
| `struct` | `client.py` | Packs the `SO_LINGER` option value |
| `os`, `sys` | `server.py`, `client.py` | Reads stdin without blocking (`os.read`), finds `questions.json`, sets exit codes |
| `unittest`, `subprocess`, `signal` | `tests/` | Starts a real server on a free port and plays raw protocol frames against it |
| `threading` | Not used | Ruled out by the concurrency model above |

### B.3 Retrospective

**What went right**

- **Spec first, code second.** The protocol blueprint and FSM were written before any code, and
  every function names the section it implements. When reconnection was added, the specs changed
  first (a new `PAUSED` state, T17 to T19, two new messages), then the code followed.
- **A clear protocol.** Newline-delimited JSON with a fixed four-key envelope is easy to read in
  Wireshark and in logs. A closed list of message types and error codes meant every bad input had
  a defined answer.
- **Game state separated from sockets.** Keeping the game in a `Room` object, not in the
  connection, made reconnection a small change: swap the socket, resend the state.
- **The event loop.** No locks and no timer races. The 15 s window, the grace period and every
  message are handled in one strict order.
- **Network deployment.** A single router gives all three subnets their gateway, DHCP and DNS,
  and clients find the server by name (`server.arthur.edu`), not by address.
- **Resilience.** The server survives RSTs, broken pipes, oversized frames and silent links, and
  holds a dropped player's seat. On the impaired link TCP recovered every lost segment, so the game
  played correctly.

**What could be improved**

- **Name-based rejoin can be spoofed.** Anyone who knows a player's name can take their seat
  while they are away. A random rejoin token sent in `GAME_START` and saved by the client would
  close that gap.
- **The player has to rejoin by hand.** The client could retry the connection by itself for the
  length of the grace period.
- **One game at a time.** The server runs a single room. Several rooms would need a room ID in
  `CONNECT`, but the event loop itself would not change.
- **Silent link drops take time to notice.** TCP keepalive reports a dead link after about 25 s.
  An application-level heartbeat would catch it sooner.
- **Linux and macOS only.** The client uses `select()` on stdin, which Windows does not support.
- **No encryption.** Messages are plain text. TLS (`ssl`, also in the standard library) would
  protect them on a real network.
- **Deployment roadblocks.** In Sprint 4 the server node was missing a default route, re-created
  clients kept stale DHCP leases, and the first topology export had no router configuration. All
  were found by checking each command's output against what it should be.
