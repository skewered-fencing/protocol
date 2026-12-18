# Protocol Specification

This document describes the serial/wireless protocol for the Skewered Fencing
scoring boxes as of build 731. The protocol may change in future releases, but
changes are made to stay backwards compatible where possible: new fields use
bits that older firmware always sends as 0, and new events use new IDs.

# Overview

The communication protocol is described in two layers:

- The data layer describes the types of packets that may be transmitted and
  their structure.

- The transport layer describes encapsulation of the data packets according to
  the specific transport mechanism (e.g. serial port, wireless, usb).

# Data layer

There are currently two types of data packets: state updates and event
notifications.

## State updates

State update packets are available at intervals of up to every 5ms, although the
actual transmission rate depends on the transport layer.

### Structure

State update packets consist of 13 data bytes:

```text
   ┌─── byte index in data packet
   │
   │     1 byte Type prefix: 0xee
  ━┷   ---------------------------------------------------------
  00     1 byte config flags
  01     1 byte match info
  02     3 byte clock info
  --   ----
  05     1 byte raw strip input state
  06     1 byte basic lights
  07     3 byte hit timing values
  --   ----
  10     2 byte fencer score data
  12     1 byte fencer penalty cards
       ---------------------------------------------------------
```

### Fields

- **config flags** <br>
  This byte provides overall system flags:

  ```
  High bit is always 0
  Subsequent bits are zero until defined flags below as the low bits:
  W = wireless connections are enabled on the box (see below)
  B = bout review: the box is dedicated to driving an external video replay
      system and forwards its remote-control inputs instead of acting on them.
      Reserved for a future mode; released firmware always sends 0.
  R = reviewing last touch, may also be used to indicate video replay review
  P = live preview is on for any video replay system.
  L = Lockout has started. This will stay on until touch resets.
  S = sleep mode enabled
  (^- lowest bit)

  E.g. | 00WB RPLS |
  ```

  The `W` flag reflects the box's wireless setting. A box with wireless on
  accepts a limited number of simultaneous wireless connections, and stops
  advertising as connectable once they are all in use; with wireless off it
  still advertises its state but never accepts connections. A client that
  sees a non-connectable advertisement can use `W` to tell the two apart:

  | Connectable advertisement | `W` | Meaning                              |
  | ------------------------- | --- | ------------------------------------ |
  | yes                       | 1   | accepting connections                |
  | no                        | 1   | all connection slots are in use      |
  | no                        | 0   | wireless connections are turned off  |

  Builds up to and including 731 predate this flag and always send `W = 0`.
  A client therefore cannot tell an older, full box from one with wireless
  turned off; phrasing that covers both, such as "not accepting connections",
  avoids misleading users.

- **match info** <br>
  This byte encodes informatino about the current match configuration:

  ```
  priority: 2 bits (00 = none, 01 = left, 10 = right, 11 = reserved)
  weapon: 2 bits (00 = sabre, 01 = epee, 10 = foil, 11 = reserved)
  period: 4 bits (1-9, or 15 = pool bout "P") (*NOTE: should never be 0, minimum is 1)

  E.g.  | PP WW pppp |
  ```

- **clock info** <br>
  These 3 bytes encode the state of the bout clock:

  ```
  clock flags:
    00 = highest 2 bits are reserved, always 0
    expired: 1 bit
    on_break: 1 bit
    centiseconds: 1 bit, 0 = seconds, 1 = centiseconds
    running: 1 bit
  remaining_time: 10 bits (in seconds or centiseconds)
    (when time remaining is 10s or less, it's sent as centiseconds)
    The highest 2 bits are jammed into the lower 2 bits of the flags,
    and the remaining 8 bits are sent as the following byte.
  passivity clock: 8 bits (in seconds, maxes out at 99s)

  E.g.:  | 00 ffff rr | rrrrrrrr | pppppppp |
         high         |          |        low

     where ffff = flags, rr...rr = remaining time, pp...pp = passivity time
  ```

- **raw strip state** <br>
  This byte indicates the instantaneous state of the strip. That is, even if a
  touch has occured and a colored light may be on, if the blade is not currently
  in contact with the target area then "valid" will be off. Likewise, a valid
  hit contact may be occurring but too short to trigger a touch.

  ```
  0 high bit always 0
  X blade contact = 1 bit
  S short = 2 bits (Left high, Right low)
  F fault = 2 bits (Left high, Right low)
  V valid = 2 bits (Left high, Right low)

  E.g.  | 0 X SS FF VV |
              LR LR LR
  ```

- **latched lights** <br>
  This byte indicates the state of the latched lights that should remain on when
  a touch is detected and the buzzer sounds.

  ```
  bit 7: always 0
  bit 6: hide_extra_hits flag (1 = hide late/short hits from display, 0 = show all)
  left: 3 bits: 0 = off, 1 = valid, 2 = nonvalid, 3 = short hit, 4 = late, 5+ = reserved
  right: 3 bits: 0 = off, 1 = valid, 2 = nonvalid, 3 = short hit, 4 = late, 5+ = reserved

  E.g.:  | 0H LLL RRR |
  ```

  The `hide_extra_hits` flag is set when the scoring box is configured NOT to
  show additional hit timing and allows repeater displays to respect that
  setting.

  A short hit is a contact that ended before it lasted long enough to score:
  a sabre whipover, or a foil or épée contact shorter than the weapon's minimum
  contact time (14ms in foil, 2ms in épée).

  Values 5 and above are reserved, but a decoder that receives one rejects the
  whole state packet, so they cannot be introduced without breaking existing
  clients.

- **hit timing values** <br>
  These 3 bytes carry timing for each side's latched light. The left and right
  sides are each allocated a 10 bit value for additional timing information.
  The interpretation of this value depends on the
  type of latched hit:
  - **0 (off)**: No additional timing information, the value is always 0.
  - **1 (valid)**: Milliseconds since the hit occurred.
  - **2 (nonvalid)**: Milliseconds since the hit occurred.
  - **3 (short hit)**: Duration of the short contact in milliseconds.
  - **4 (late hit)**: Time of the hit in milliseconds since the lockout started.
    <br>(For example, value of 183 in sabre indicates a hit that occurs 183ms
    after the opponents touch, which is 13ms late.)

  In all cases, the range of encoded values is 0 - 999. If the actual value
  exceeds that, the encoded value is capped at 999.

  The values for valid and nonvalid allow clients to synchronize hit timing.
  Both sides' values in one packet are measured from the same instant, so when
  both lights are on and neither value is capped, the difference between them
  is the time between the two hits. Compute it from a single packet: values
  taken from different packets include transport delay. Firmware from before
  March 2025 sends 0 for valid and nonvalid hits, so treat two zeros as
  unknown timing rather than simultaneous hits.

  The structure of these 3 bytes is:

  ```
  high bit always 0 (reserved)
  10 bits left time indicator (0-999), only set on a left hit
  2 bits always zero (reserved)
  10 bits right time indicator (0-999), only set on a right hit
  low bit always 0 (reserved)

  E.g.: | 0LLL_LLLL | LLL_00_RRR | RRRR_RRR0 |
        high        |            |         low
  ```

- **score info** <br>
  These two bytes provide scores for each player as well as the "last scored"
  flag:
  ```
  left score: 7 bits (0-99) + high bit set if last changed
  right score: 7 bits (0-99) + high bit set if last changed
  (note that both 'last changed' bits may be set,
   e.g. double score in epee)
  ```

  The 'last changed' bits are **sticky**: they stay set on every subsequent
  state packet until the next score (or a reset), identifying *which* side
  scored most recently — not *when*. Don't treat a set bit as "a touch just
  landed"; that fires once per state packet instead of once per touch. To
  react to scoring events (sounds, score-blink animations, ...), compare
  consecutive states and trigger only when the marker or a score actually
  changes — the crate provides `ScoreChangeDetector` (and
  `State::last_scored_side()` for the raw marker) to do this:

  ```rust
  let mut detector = skewered_protocol::ScoreChangeDetector::new();
  // For each decoded state of a connection, in arrival order:
  if let Some(side) = detector.update(&state) {
      // `side` just scored (Left/Right/Both) — trigger per-touch behavior.
  }
  ```
- **penalty card info** <br>
  This byte indicates the status of cards and p-cards for each fencer:

  ```
  left: 2 bits for normal card, 2 bits for p card (Red/Yellow)
  right: 2 bits for normal card, 2 bits for p card (Red/Yellow)
  For example:
          76 54   32 10 (lowest bit)
          RY RY   RY RY   <-- color: R=red, Y=yellow)
         |-rght-|-left-|  <-- side
          PP|NN   PP|NN   <-- type of card (P- or Normal)
  bit 0 is left normal yellow card on/off.
  bit 7 is right red p-card on/off.

  Note that currently it's not allowed to have both cards active for a fencer.
  ```

## Event notifications

Event notifications emit almost all of the input data that is processed by the
scoring box. These are informational and completely independent of the state of
the box or the processing of these events. These can also be sent to the box to
control/configure the machine.

### Structure

Event data packets consist of 3 data bytes:

```
   ┌─── byte index in data packet
  ━┷   ---------------------------------------------------------
  00     1 byte event ID (see below)
  01     1 byte extra data (depending on the event ID)
  02     1 byte dropped event count up to 250
  --   ---------------------------------------------------------
```

The dropped notification count should always be 0. If it is non-zero, it
means that notifications could not be sent to the client fast enough and some
notifications have been lost. (The UpdateMode event below reuses this byte as
part of its fixed payload.)

A decoder should ignore packets with an unknown event ID rather than treat
them as an error on the connection, since newer firmware may add events.

### Event IDs

- `0x00`: Ignored / Invalid. These should not be sent but might be. <p>
- **System configuration**
  - `0x01`: SetWeapon(weapon)
    <br> The next byte is the selected weapon mode:
    - `0x01`: Sabre
    - `0x02`: Epee
    - `0x03`: Foil
  - `0x02`: EnterMenu
  - `0x03`: MenuKey(key)
    <br>The next byte is the key:
    - `0x00`: Other/Ignored
    - `0x01`: Up
    - `0x02`: Down
    - `0x03`: Left
    - `0x04`: Right
    - `0x05`: Select
    - `0x06`: Exit
    - `0x07`: Func
  - `0x04`: SleepNow
  - `0x05`: SetStripID/RemoteAddress(id)
    <br> The next byte is the ID: 0 - 99
  - `0x06`: RemoteBatteryLevel(charge)
    <br>The next byte is the charge level percetage: 0 - 100
  - `0x07`: NextWeapon
    <br> Emulates the remote's MODE/SEL button: the receiver shows the current
    weapon if it is idle, or advances to the next weapon if the weapon is
    already being shown. The show-vs-advance decision is time-sensitive and is
    made by the receiver, so this event carries no extra data.
  - `0x08`: RemoteKey(code)
    <br> Emulates pressing one button on the IR handheld remote: the receiver
    handles it exactly as if it came from the remote, including whatever that
    button does in the current mode (menus, time entry, and so on). The next
    byte is the button's remote code:

    | Button | Code | Button | Code | Button | Code |
    | --- | --- | --- | --- | --- | --- |
    | Left score up | 68 | Time start/stop | 69 | Priority | 72 |
    | Left card | 7 | Time 1-min pause | 71 | Timeline back | 70 |
    | Left P-card | 17 | Time adjust up | 90 | Undo | 73 |
    | Left score down | 22 | Time adjust down | 8 | Next weapon | 25 |
    | Right score up | 67 | Time set | 21 | Timeline forward | 64 |
    | Right card | 9 | Time set custom | 31 | Func | 74 |
    | Right P-card | 19 | Period up | 102 | Configure | 100 |
    | Right score down | 13 | Period down | 103 | Sleep | 101 |
    | Clear | 28 | | | | |

    Other codes are invalid.
  - `0x09`: UpdateMode
    <br> The sender is in its firmware-update mode, and its receivers may
    enter theirs: a scoring box sends this to its repeaters while it waits for
    an update. The next byte is always `0xD5` and the one after it (the
    dropped count in other events) always `0x2A`; a packet with any other
    values is invalid. Receivers should act only on several of these in a
    row.
- **Bout operations**
  - `0x10`: ClearScores
  - `0x11`: ScoreUpByOne(side)
    <br> The next byte is the side affected (`0x01` = left, `0x02` = right, `0x03` = both)
    <br> (in epee both sides can score)
  - `0x12`: ScoreDownByOne(side)
    <br> The next byte is the side affected (`0x01` = left, `0x02` = right, `0x03` = both)
  - `0x13`: CycleCard(side)
    <br> The next byte is the side affected (`0x01` = left, `0x02` = right, `0x03` = both)
  - `0x14`: CyclePCard(side)
    <br> The next byte is the side affected (`0x01` = left, `0x02` = right, `0x03` = both)
  - `0x15`: CyclePriority
- **Clock operations**
  - `0x20`: Reset (to 3 min)
  - `0x21`: EnterTime (enter time-editing mode)
  - `0x22`: StartStop
  - `0x23`: StartBreak
  - `0x24`: AdjustSec(amount)
    <br> The next byte is the number of seconds adjusted as a signed int8. Values
    are generally just +1 (`0x01`) or -1 (`0xff`).
  - `0x25`: AdjustPeriod(amount)
    <br> The next byte is the amount of adjustment as a signed int8. Amount is
    usually just +1 (`0x01`) or -1 (`0xff`).
- **Timeline / Misc**
  - `0x30`: ReviewTimelineBack / ToggleVideoReplay
  - `0x31`: Undo
  - `0x32`: ReviewTimelineFwd
  - `0x33`: Func
  - `0x34`: ToucheOccurred
  - `0x35`: Rearm
    <br> A request to clear the latched hit lights now instead of waiting out
    the re-arm time. A scoring box sends it when the referee re-arms from the
    remote, and accepts it as a command. It is a request, not a result: the
    box ignores it while there is no hit light to clear or the touch is still
    settling (until shortly after the lockout ends), so watch the lights in
    the state packet to see whether the box re-armed. The scores and the clock
    are not affected.

# Transport Layers

## Serial Port

The serial protocol is full-duplex RS-485, operating at 115200 baud, 8 data
bits, 1 stop bit, no parity bits. Below is a reference hardware design for a peripheral.

![Serial Connection Schematic](serial-hardware/serial-schematic.svg)

The data emitted from the box is a continuous stream of packets that correspond
to the data packets wrapped in an envelope consisting of 1 prefix byte and 2
suffix bytes:

- Packet type (1 byte):
  - `0xEE`: State update packet
  - `0xED`: Event notification packet
- ...data packet...
- Checksum (1 byte): wrapping sum of the packet type byte and all data bytes, truncated to one byte.
- Terminator (1 byte): `0xFF`

For example, an event packet would look like:

```
   ┌───── byte index with envelope
   │   ┌─── byte index in data packet only
  ━┷   │
  00   │     1 byte Type prefix: 0xed
  --  ━┷   ---------------------------------------------------------
  01  00     1 byte event ID
  02  01     1 byte extra data
  03  02     1 byte dropped event count up to 250
  --  --   ---------------------------------------------------------
  04         1 byte checksum
  05         1 byte terminator: 0xff
  --       ----------------------------------------------------------
```

## Wireless advertisement

The scoring box will advertise itself by selecting a descriptive name and
including manufacturer-specific data under the manufacturer ID of `0x0E88`.

The short name will be `SkF:#` where `#` is the configured strip id of the box
(one or two digits, 0-99). This is intended to quickly and trivially allow
identifying which strip a given wireless source is associated with.

Each advertisement packet will include (in the manufacturer's payload) an
up-to-date [State data packet](#state-updates).

The box keeps advertising whether or not it accepts connections. The
advertisement is connectable only while the box's wireless setting is on and
it has a free connection slot; see the `W` config flag for telling the other
cases apart. While the box is waiting for a firmware update it advertises the
same name but no state data.

# Rust crate

`skewered-protocol` is a rust crate for encoding and decoding the Skewered
Fencing scoring box serial/wireless protocol. `no_std` compatible, zero
allocations.

```toml
[dependencies]
skewered-protocol = { git = "https://github.com/skewered-fencing/protocol" }
```

## Usage

### Decoding

```rust
use skewered_protocol::{decode_packet, Message};

fn handle_packet(buf: &[u8]) {
    match decode_packet(buf).expect("valid packet") {
        Message::State(state) => {
            println!("weapon={:?} score={}-{} clock={}ms",
                state.weapon,
                state.left_score.score,
                state.right_score.score,
                state.clock.remaining.as_millis());
        }
        Message::Event(ep) => {
            println!("event={:?}", ep.event);
        }
    }
}
```

### Stream parsing (serial port)

Enable the `serial` feature for the `Packetizer` stream parser:

```toml
skewered-protocol = { git = "https://github.com/skewered-fencing/protocol", features = ["serial"] }
```

```rust
use skewered_protocol::{FeedResult, Packetizer};

let mut packetizer = Packetizer::new();
let mut data = &serial_bytes[..];
loop {
    let (result, rest) = packetizer.feed_bytes(data);
    data = rest;
    match result {
        FeedResult::Packet(packet) => {
            let message = packet.decode().expect("valid message");
            // ...
        }
        FeedResult::BadChecksum => {
            // Marker found but checksum failed — corruption on the wire.
            // Optionally inspect packetizer.buffer() for diagnostics.
        }
        FeedResult::NoMarker | FeedResult::Pending => break,
    }
}
```

### Encoding

```rust
use skewered_protocol::*;

// Encode a state into a 16-byte serial packet
let state = State { period: 1, clock: Clock { remaining: Millis::from_secs(180), ..Clock::default() }, ..State::default() };
let packet = encode_state_packet(&state);

// Encode an event into a 6-byte serial packet
let packet = encode_event_packet(&Event::ClockStartStop, 0);
```

# Python library

`skewered_protocol` is a Python library for encoding and decoding the Skewered
Fencing scoring box protocol. Mirrors the Rust crate's types and API.

## Usage

### Decoding

```python
from skewered_protocol import decode_packet, State, EventPacket

message = decode_packet(buf)
if isinstance(message, State):
    print(f"weapon={message.weapon} score={message.left_score.score}-{message.right_score.score} clock={message.clock.remaining_ms}ms")
elif isinstance(message, EventPacket):
    print(f"event={message.event.kind}")
```

### Stream parsing (serial port)

```python
from skewered_protocol import Packetizer, BadChecksum, NoMarker, State, EventPacket

packetizer = Packetizer()
data = serial_bytes
while data:
    result, data = packetizer.feed_bytes(data)
    if isinstance(result, (State, EventPacket)):
        # Decoded message
        ...
    elif isinstance(result, BadChecksum):
        # Marker found but checksum failed — corruption on the wire.
        # Optionally inspect packetizer.buffer() for diagnostics.
        ...
    else:
        # NoMarker or None — no packet found, wait for more data.
        break
```

### Encoding

```python
from skewered_protocol import *

state = State(period=1, clock=Clock(remaining_ms=180_000))
packet = encode_state_packet(state)

event = Event.clock_start_stop()
packet = encode_event_packet(event)
```

---
