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
| Latency | 150 ms |
| Jitter | 20 ms |
| Packet loss | 10 % |

![CML link condition on Gi0/3](docs/images/sprint5/link_condition.png)

### A.2 Wireshark analysis of `sprint_5_degraded_network.pcap`

The capture was taken on the same link while two players played a full game, tiebreaker
included, with one reconnect in the middle. It has 165 frames over 90 s. Client 2 is
`192.168.11.2:59348` for the whole game. Client 1 starts on `192.168.10.2:50086` and rejoins on
`192.168.10.2:55676`. Both talk to `192.168.20.100:5457`. Frame numbers below are Wireshark's,
and the labels in brackets (`TCP Retransmission`, `TCP Dup ACK 89#1`) are Wireshark's own
analysis.

| What | Frames | Result |
|---|---|---|
| Retransmissions | 12, 48, 60, 86, 88, 151, 160 | 7 segments re-sent: 2 `STATE_UPDATE` + `QUESTION` from the server, 3 lost handshake segments, and at the end of the game the `GAME_OVER` data to Client 2 and the FIN to Client 1 |
| Duplicate ACKs | 90, 103, 153 | `Dup ACK 89#1` after a re-sent SYN/ACK, `Dup ACK 83#1` answering a keepalive probe, and `Dup ACK 143#1` when the FIN arrived ahead of the `GAME_OVER` data |
| Out of order | none | Each side sends one message and waits, so a connection rarely has two segments in flight |
| Round-trip time | 53 data segments ACKed without a retransmission | 132 to 212 ms, average 161 ms |
| Timeouts | 45 to 49, 55 to 61 | 900 ms and 2,187 ms from first send to ACK, against about 160 ms normally |

Every message still arrived, and the game finished normally with `GAME_OVER`.

**TCP retransmissions** (`tcp.analysis.retransmission`)

![Retransmissions](docs/images/sprint5/wireshark_retransmission.png)

A segment that is never acknowledged is sent again with the same sequence number when the
sender's retransmission timer fires. In frame 45 the server sends `STATE_UPDATE` + `QUESTION`
(599 bytes) to Client 2. No ACK comes back, so it sends the same bytes again 747 ms later
(frame 48), and Client 2's ACK arrives in frame 49. Frame 60 is the same thing on Client 1's
connection, but the timer had backed off further: the re-send comes 2,049 ms after the original
(frame 55).

Loss also hits the TCP handshake. Client 1's first SYN/ACK is re-sent in frame 12, and when
Client 1 reconnects, both its SYN (frame 86) and the server's SYN/ACK (frame 88) have to be sent
twice. A lost SYN costs about one second before the connection even exists.

Because the protocol is newline-delimited JSON over TCP, a retransmitted frame is handed to
`FrameReader` once and in order. The server never sees a duplicate `MOVE`, so it never answers
with `OUT_OF_TURN`.

**Duplicate ACKs and out-of-order segments** (`tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`)

![Duplicate ACKs](docs/images/sprint5/wireshark_dup_ack.png)

The three duplicate ACKs each have a different cause:

- **Frame 90** (`Dup ACK 89#1`): the server's SYN/ACK was sent twice (frames 87 and 88), and
  both copies arrived. Client 1 acknowledges each one, so the second ACK is a duplicate.
- **Frame 103** (`Dup ACK 83#1`): Client 2 had been idle for 10 s, so the server's TCP keepalive
  sent a probe (frame 101). A keepalive probe re-sends one old byte, and the answer is a repeat of
  the last ACK, `Ack=4787`. The same probe on Client 1's dead connection (frame 99) is answered
  with a RST (frame 100), which is how the server learned that Client 1 had gone.
- **Frame 153** (`Dup ACK 143#1`): at the end of the game the server's FIN to Client 2 (frame
  150) arrived before the `STATE_UPDATE` + `GAME_OVER` data (frame 151). Client 2 repeats
  `Ack=7071` to point at the missing bytes and adds a SACK block for the FIN it already holds.

This capture has no segments that Wireshark labels `TCP Out-Of-Order`. The game is
request/response: each side sends one message and waits, so a connection usually has only one
segment in flight. A lost segment is repaired by the retransmission timer instead of by duplicate
ACKs, and nothing can arrive ahead of it. The only time a second segment followed the data was
the FIN in frame 150, which is what produced the duplicate ACK in frame 153.

**Delays and timeouts** (delta time)

![Delta time](docs/images/sprint5/wireshark_delta_time.png)

With View > Time Display Format > Seconds Since Previous Displayed Packet and a filter on one
stream, the gap between a data segment and its ACK shows the round-trip time. For the 53 messages
that were ACKed without a retransmission, it is 132 to 212 ms, 161 ms on average, so every one is
above 100 ms. For example, on Client 2's connection the SYN (frame 2) is answered by the SYN/ACK
153 ms later (frame 3). The spread comes from the 20 ms jitter and the time each program takes to
answer. When a segment or its ACK is lost, the gap jumps to the retransmission timeout: frame 45
is re-sent after 0.747 s (frame 48) and ACKed 0.152 s after that.

Wireshark shows some of Client 2's `MOVE` segments as `DPLAY`. Its DirectPlay heuristic misreads
them; the bytes are the game's own JSON `MOVE` messages.

**Effect on the game.** The 15 s answer window is measured on the server's clock, so a delayed
`MOVE` counts only if it reaches the server before the deadline. A round trip of 130 to 210 ms,
or even a 2 s retransmission timeout, is a small part of that window. In this game every answer
arrived in time.

### A.3 Disconnect and reconnect console logs

The test: start a game on the CML nodes (`ja-client1` on `JA-Client1` as Player 1, `ja-client2`
on `JA-Client2` as Player 2), then press Ctrl+C on `JA-Client2` in the middle of question R1Q3.
Ctrl+C makes the client close its socket with `SO_LINGER` set to 0, so the kernel sends a TCP RST,
as a crashed program would. `JA-Client2` then runs `client.py` again with the same name.

**Server: abrupt disconnect and state held in memory**

```text
14:54:54 [INFO] State -> PLAYER_TURN, QUESTION R1Q3
14:54:59 [WARNING] Connection to Player_2 lost abruptly: ConnectionResetError: [Errno 104] Connection reset by peer
14:54:59 [INFO] Closed connection to Player_2
14:54:59 [WARNING] Player_2 (ja-client2) is TEMPORARILY_DISCONNECTED; holding the game for 60 s. Preserved: PLAYER_TURN at R1Q3, scores {'Player_1': 0, 'Player_2': 0}, 9.7 s left on the clock
14:54:59 [INFO] State -> PAUSED
14:55:05 [INFO] Accepted connection from 192.168.11.2:42648
14:55:12 [INFO] 192.168.11.2:42648 <- CONNECT {'player_name': 'ja-client2'}
14:55:12 [INFO] Player_2 (ja-client2) reconnected from 192.168.11.2:42648
14:55:12 [INFO] State -> PLAYER_TURN (resumed)
14:55:21 [INFO] 15 s window expired in PLAYER_TURN
14:55:21 [INFO] Scored R1Q3: ... scores {'Player_1': 0, 'Player_2': 0}
14:55:21 [INFO] State -> PLAYER_TURN, QUESTION R2Q1
```

![JA-Server console](docs/images/sprint5/reconnect_server.png)

The server catches `ConnectionResetError` on `recv()` and does not crash. The log line marks
`Player_2` as `TEMPORARILY_DISCONNECTED` and prints what it is holding: the paused state, the
open question, both scores and the seconds left on the clock. The room moves to `PAUSED` and the
15 s clock is frozen with 9.7 s left. The player was away for 13 s (14:54:59 to 14:55:12). The
resumed window closed at 14:55:21, 9 s after the rejoin, so the clock picked up where it stopped
instead of running while the player was gone.

**Client 2: notified while the opponent is away**

```text
Round 1, Question 3  (100 points)
How many bits are in an IPv4 address?
   A) 32
   B) 48
   C) 64
   D) 128
>> Your Turn: answer A-D within 15 s:
[PAUSED] ja-client2 lost connection. The game is paused while they have 60 s to rejoin.
[RESUMED] ja-client2 is back.

------------------------------------------------------------
  GAME RESUMED  (2 of 9 questions played)
------------------------------------------------------------
Scores:
   ja-client1 (you)           0
   ja-client2                 0

Round 1, Question 3
How many bits are in an IPv4 address?
   ...
>> Your Turn: answer A-D within 10 s:
```

![JA-Client1 console](docs/images/sprint5/reconnect_client1.png)

**Client 2: drop and rejoin with `STATE_RESUME`**

```text
Round 1, Question 3  (100 points)
How many bits are in an IPv4 address?
   ...
>> Your Turn: answer A-D within 15 s: ^C
Connection dropped.
Run client.py again and enter the same name within 60 s to rejoin the game.
JA-Client2:~/CS457-Terminal-Trivia$ python3 client.py -i server.arthur.edu -p 5457
Resolved server.arthur.edu to 192.168.20.100. Connecting to port 5457...
Connected. Type 'quit' at any time to leave.
Enter your player name: ja-client2

------------------------------------------------------------
  GAME RESUMED  (2 of 9 questions played)
------------------------------------------------------------
Scores:
   ja-client2 (you)           0
   ja-client1                 0

Round 1, Question 3
How many bits are in an IPv4 address?
   ...
>> Your Turn: answer A-D within 10 s:
```

![JA-Client2 console](docs/images/sprint5/reconnect_client2.png)

After the rejoin, both clients show the same scores, the same question number and the time left
when the player dropped (10 s, rounded up from 9.7 s). The game carried on to round 2 with
nothing lost. The same run then dropped `JA-Client1` on R2Q2, and the server held that player the
same way (10.1 s left on the clock).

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
