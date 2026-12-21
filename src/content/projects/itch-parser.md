---
title: 'ITCH 5.0 market-data feed handler in hardware'
summary: 'In progress. A feed handler that decodes real NASDAQ TotalView-ITCH 5.0 order messages, first in a C++ reference model (done) and now in SystemVerilog for an FPGA (in progress), checked against the model message by message.'
context: 'Personal project · high-frequency trading'
period: 'Nov 2026 – present'
date: 2026-12-20
status: in-progress
featured: false
order: 11
tags: ['C++', 'FPGA', 'SystemVerilog', 'Market data', 'ITCH 5.0', 'Binary protocols']
thumbnail: '../../assets/projects/itch-parser/01_parser_top.svg'
thumbnailAlt: 'Top-level block diagram of the SystemVerilog ITCH parser: framer, byte counter and decoder.'
cover: '../../assets/projects/itch-parser/01_parser_top.svg'
coverAlt: 'Top-level block diagram of the SystemVerilog ITCH parser. A byte stream (IN_VALID, IN_DATA[7:0]) enters the framer, which passes BODY_VALID, BODY_DATA[7:0] and MSG_LEN[15:0] to the decoder. A shared 16-bit byte counter, enabled by the framer, gives both blocks the byte position. The decoder outputs 12 fields and OUT_VALID.'
coverCaption: 'Top level of the hardware parser (step 2, in progress): framer, byte counter and decoder.'
keyFacts:
  - { value: '3,061,774', label: 'order messages decoded from real NASDAQ data' }
  - { value: '119,513', label: 'golden test messages for the HDL testbench' }
  - { value: '1 of 6', label: 'roadmap steps done, step 2 in progress' }
links:
  - { label: 'Code on GitHub', url: 'https://github.com/NicolasIzquierdoArruga/itch-fpga-feed-handler' }
---

## Overview

Trading firms receive exchange data as a stream of small binary messages, and the
first step in a trading system is to decode them as fast as possible. FPGA teams do this
in hardware, where the latency of each message can be counted in clock cycles.

This project builds that first stage for NASDAQ's full order book feed,
TotalView-ITCH 5.0. It starts with a C++ reference parser, which also produces the test
vectors, and continues with a SystemVerilog parser that must give the same output for every
message.

**This project is in progress.** Step 1 of 6 is done. Step 2, the SystemVerilog parser,
is in progress: the toolchain is set up, the architecture is drawn, and the first block
is written and tested.

## Roadmap

| # | Step | Status |
| --- | --- | --- |
| 1 | C++ parser for Add Order (A), Order Executed (E), Order Cancel (X) and Order Delete (D), and golden test vectors for one stock | Done |
| 2 | SystemVerilog parser: a byte stream in (8-bit data + valid), decoded fields and a valid pulse out, simulated with Verilator | In progress |
| 3 | cocotb testbench that streams the real messages and compares every field with the C++ output | Planned |
| 4 | Documentation: block diagram, test instructions, clock cycles per message | Planned |
| 5 | Port the SystemVerilog parser to VHDL, with the same ports and the same testbench | Planned |
| 6 | Extensions: top-of-book tracker, Vivado synthesis (Fmax, resources) from a scripted build, an FPGA board, Ethernet/UDP input | Later |

## How the format works

![Byte layout of an ITCH 5.0 Add Order message: 2-byte length, then type, stock locate, tracking number, 6-byte timestamp, order reference, side, shares, stock and price.](../../assets/diagrams/itch-message.svg)

Each message starts with a 2-byte big-endian length, followed by a body whose first byte
is the message type. All fields are fixed-width and big-endian, and the timestamp is
6 bytes (nanoseconds since midnight).

## Step 1: the C++ reference parser

### Design

- **Two layers.** The main loop reads the length prefix and then the whole message into a
  buffer. The decoder only sees that buffer, so it can be reused later for memory-mapped
  input or latency benchmarks.
- **The specification is the only source for offsets.** Every field offset and message
  length is a named constant in one header, checked against the ITCH 5.0 specification.
  The SystemVerilog will use the same names.
- **Validate before reading.** The decoder checks the message type and its exact length
  before it reads any field, so it never reads past the end of a message. Unknown types
  and wrong lengths are rejected.
- **Explicit big-endian loads** with small shift-based helpers, never by casting the buffer
  onto a struct, so there are no alignment or endianness assumptions.
- **One flat output record** with the fields of all four message types, laid out like the
  future HDL output ports. Prices are integers with 4 implied decimals; there is no
  floating point.

```cpp
// 6 bytes, big-endian (the ITCH timestamp)
inline uint64_t read_be48(const uint8_t* p) {
    return (uint64_t(p[0]) << 40) | (uint64_t(p[1]) << 32) | (uint64_t(p[2]) << 24) |
           (uint64_t(p[3]) << 16) | (uint64_t(p[4]) << 8)  |  uint64_t(p[5]);
}
```

### Testing on real data

I ran the parser on a 100 MB slice of NASDAQ's public sample file from 30 October 2019:

| Check | Result |
| --- | --- |
| A, E, X and D messages decoded | 3,061,774 |
| Other message types skipped by their length | 374,300 |
| Last message cut by the slice | Detected and reported cleanly |
| AddressSanitizer and UndefinedBehaviorSanitizer | Clean |
| One message of each type checked by hand against a hex dump | Matches |

### Golden test vectors

To test the hardware, I extracted every order message for one stock (TOT) into two files:
the raw messages in their original framing, which will be the testbench input, and the
expected decoded fields, one row per message. That is 119,513 messages: 45,820 Add,
45,746 Delete, 27,924 Cancel and 23 Executed (the slice is before the market opens, so
executions are rare). Feeding the raw file back into the parser gives the same 119,513
messages with none skipped.

## Step 2: the SystemVerilog parser (in progress)

### Toolchain

The RTL is simulated with Verilator and tested with cocotb 2.1, so the testbenches are
written in Python and can read the golden vectors from step 1 directly. The Python
environment is pinned in a `requirements.txt` so the setup is reproducible.

### Architecture

The parser takes one byte per clock cycle (8-bit data + valid) and is split into three
blocks, shown in the diagram at the top of this page:

- **Framer.** It reads the 2-byte big-endian length in front of each message, the same
  framing that MoldUDP64 uses for each message in a packet, and then passes the message
  body on, byte by byte, together with its length.
- **Byte counter.** A shared counter that gives the position of the current byte inside
  the message body. The framer enables it, and the decoder uses it to know which field
  each byte belongs to.
- **Decoder.** It fills the same 12 output fields as the C++ reference model and raises a
  valid pulse when the last byte of the message has arrived.

The framer is a three-state machine: high byte of the length, low byte of the length,
then the body, and back to the start when the counter reaches the message length.

![Framer ports and state machine: S_LEN_HI stores MSG_LEN[15:8], S_LEN_LO stores MSG_LEN[7:0] and enables the counter, S_BODY passes the body until COUNTER equals MSG_LEN, then returns to S_LEN_HI.](../../assets/projects/itch-parser/02_framer.svg)

*Framer: ports and state machine.*

The decoder has two parts. A common demultiplexer stores bytes 0 to 18, which have the
same layout in all four message types (type, stock locate, tracking number, timestamp and
order reference). A specific demultiplexer, selected by the message type, stores bytes 19
and up into the fields of A, E or X messages. D messages have no specific fields.

![Decoder: BODY_DATA, BODY_VALID and COUNTER feed a common demux (bytes 0 to 18, all four types) and a specific demux (bytes 19 and up, by M_TYPE). The outputs are the 12 fields. OUT_VALID is raised from BODY_VALID, COUNTER and MSG_LEN.](../../assets/projects/itch-parser/03_decoder.svg)

*Decoder: common fields (bytes 0 to 18) and type-dependent fields (bytes 19 and up).*

### First block: the byte counter

The byte counter is written, with its own cocotb testbench. It has a parameterised width
(16 bits in the parser), counts up on every valid byte, goes back to zero on the last
byte of a message, and holds its value when no byte arrives. The test drives the inputs
on the falling edge of the clock and checks the output against a table of expected
values, cycle by cycle, including the cycles where the input is not valid.

Next: the framer, then the decoder, then the full testbench that streams the 119,513
golden messages through the parser (step 3).

## How I use AI on this project

The project is a learning exercise, and I need to be able to explain every line. I use an
AI assistant as a reviewer and mentor: it explains design choices and C++ features, and
reviews my code for the mistakes an interviewer would catch. For step 2 it also helped me
set up the Verilator and cocotb toolchain and proposed the specification of the first
block. I write the parsing logic and the hardware logic myself, and every result is
checked against real data and the specification.

## Project log

New entries go at the top.

### December 2026

- Drew the block diagrams of the hardware parser: top level, framer, decoder and its two
  demultiplexers.
- Wrote the byte counter in SystemVerilog and its cocotb testbench.
- Added the MoldUDP64 specification to the repository.
- Set up the Verilator and cocotb toolchain and the Python environment.

### November 2026

- Repository renamed to `itch-fpga-feed-handler` and roadmap written.
- Step 1 finished: decoder, binary and CSV output of the golden test vectors for TOT,
  sanitizer runs and hand checks against hex dumps.
- Added the ITCH 5.0 specification to the repository and set up the project.
- Wrote the big-endian helpers and the message structure; decoding of Add, Execute,
  Cancel and Delete running.
