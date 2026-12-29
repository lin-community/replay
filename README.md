# replay

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) deterministic `"LREP"` binary frame-input recorder and replayer built on [`lin-community/input`](https://github.com/lin-community/input).

No `std.net`, `std.fs`, `std.time`, FFI, or `unsafe` — compiles cleanly for Native, `wasm32`, and `js`.

## Features

- **Deterministic `"LREP"` v1 Wire Format**: little-endian binary stream aligned with `"LINA"` and `"LVEC"`, featuring `"LREP"` magic, `U16` version, `U64` PRNG seed, `U32` frame count, per-frame `dtMs`, optional `U64` state hash, verbatim `input.InputEvent` list (all 12 variants), and a trailing IEEE 802.3 CRC-32 (`std.hash.Crc32`).
- **Strict IEEE-754 Encoding**: finite `F64` values (including `-0.0`, subnormals, `DBL_MIN`, and `DBL_MAX`) round-trip bit-identically via `BitCast` (`F64ToBits`/`BitsToF64`) and `core.mem` unaligned little-endian reads; `NaN`, `+Inf`, `-Inf`, and negative `dtMs` are rejected on both encode and decode.
- **Defense-in-Depth Pre-Allocation Limits**: enforces `maxBytes`, `maxFrames`, `maxEventsPerFrame`, `maxTotalEvents`, plus remaining-payload lower-bound checks *before* pre-allocating lists so even forged valid-CRC headers cannot trigger OOM.
- **Corruption & Tamper Detection**: rejects bad magic, unsupported versions, CRC-32 mismatches, truncation at any byte offset, trailing garbage before the CRC trailer, unknown frame flags, unknown event tags, and non-finite/negative floats.
- **State Hash Verification**: ships a zero-GC FNV-1a 64-bit `StateHasher` for integer and fixed-point simulation state (avoiding cross-platform libm rounding drift) and reports `StateHashMismatch` when a replayed frame diverges.
- **Direct `input.InputState` Integration**: `ReplayPlayer.StepAndFeed(state)` replays frames directly into `input.InputState` while preserving frame edge inspection (`Pressed`, `Released`, `Wheel`) prior to `state.EndFrame()`.

## Wire Format (`"LREP"` v1, Little-Endian)

| Section | Size | Field | Description |
| --- | --- | --- | --- |
| Header | 4 B | `magic` | ASCII `"LREP"` (`0x4C 0x52 0x45 0x50`) |
| Header | 2 B | `version` | `U16` (`1`) |
| Header | 8 B | `seed` | `U64` deterministic PRNG seed |
| Header | 4 B | `frameCount` | `U32` number of frames |
| Frame × N | 8 B | `dtMs` | Finite non-negative IEEE-754 `F64` (`-0.0` canonicalized to `+0.0`) |
| Frame × N | 1 B | `flags` | Bit `0` (`0x01`) = `hasStateHash`; bits `1..7` must be `0` |
| Frame × N | 0 or 8 B | `stateHash` | Present iff `flags & 0x01 != 0` (`U64`) |
| Frame × N | 4 B | `eventCount` | `U32` number of events in this frame |
| Event × M | 1 B + payload | `event` | Tag `0..11` matching `input.InputEvent` verbatim |
| Trailer | 4 B | `crc32` | IEEE 802.3 CRC-32 (`std.hash.Crc32`) over bytes `0 .. len - 4` |

## Installation

```toml
[dependencies]
"lin-community/replay" = "0.1.3"
```

Depends on `"lin-community/input" = ">=0.1.0"`. Requires Lin `>=0.22.0`.

## Quick Start

```lin
import input
import replay

let map = input.InputMap.New()
_ = map.BindKey("jump", input.KEY_SPACE)

// Record
let rec = replay.ReplayRecorder.New(2026u64)
let live = input.InputState.New(map)
let events: List[input.InputEvent] = [.KeyDown(input.KEY_SPACE)]
live.Feed(events[0])

var h = replay.StateHasher.New()
h.WriteBool(live.Pressed("jump"))
h.WriteBool(live.Down("jump"))
_ = rec.RecordFrameWithHash(16.0, events.AsSlice(), h.Finish())
live.EndFrame()

let bytes = match rec.Encode() {
	.Ok(b) => b
	.Err(e) => panic(e.ToString())
}

// Replay and verify state hash
let player = match replay.ReplayPlayer.FromBytes(bytes.AsSlice()) {
	.Ok(p) => p
	.Err(e) => panic(e.ToString())
}
let sim = input.InputState.New(map)
match player.StepAndFeed(sim) {
	.Some(_) => {
		var check = replay.StateHasher.New()
		check.WriteBool(sim.Pressed("jump"))
		check.WriteBool(sim.Down("jump"))
		match player.VerifyLastFrameHash(check.Finish()) {
			.Ok(_) => {}
			.Err(e) => panic(e.ToString())
		}
		sim.EndFrame()
	}
	.None => {}
}
```

## API Overview

- **Errors**: `ReplayErrorKind` (`BadMagic`, `BadVersion`, `BadCrc`, `Truncated`, `TrailingData`, `Corrupt`, `InvalidData`, `LimitExceeded`, `StateHashMismatch`, `EndOfReplay`), `ReplayError` (`New`, `ToString`).
- **Limits & Codec**: `ReplayLimits` (`Default`, `maxBytes = 64 MiB`, `maxFrames = 1,000,000`, `maxEventsPerFrame = 65,536`, `maxTotalEvents = 10,000,000`), `IsFiniteF64`, `F64ToBits`, `BitsToF64`, `ValidateDtMs`.
- **Core Data**: `ReplayFrame` (`New`, `WithHash`), `ReplayData` (`New`, `FrameCount`, `TotalEvents`, `Encode`, `EncodeWithLimits`, `Decode`, `DecodeWithLimits`), `StateHasher` (`New`, `Reset`, `WriteU8`, `WriteBool`, `WriteI32`, `WriteU32`, `WriteI64`, `WriteU64`, `WriteFixed`, `Finish`).
- **Recording**: `ReplayRecorder` (`New`, `NewWithLimits`, `Seed`, `FrameCount`, `TotalEvents`, `RecordEvent`, `CommitFrame`, `CommitFrameWithHash`, `RecordFrame`, `RecordFrameWithHash`, `Reset`, `Finish`, `Encode`).
- **Playback**: `ReplayPlayer` (`New`, `FromBytes`, `FromBytesWithLimits`, `Seed`, `FrameCount`, `Cursor`, `Remaining`, `IsDone`, `Reset`, `PeekFrame`, `NextFrame`, `StepAndFeed`, `VerifyStateHash`, `VerifyLastFrameHash`).

## Performance Baselines

Historical baseline measured with `lin bench . --samples 5 --time 200ms` on `Lin 0.20.2` (`aarch64-macos`, `warmup=50ms`), prior to the `0.1.3` `BitCast` and unaligned LE codec optimizations:

| Benchmark | Median | +/- | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncode1000Frames` | 46.6 ms | 14.7% | 46.3 ms | 75.3 KB | 2 |
| `BenchDecode1000Frames` | 55.3 ms | 83.8% | 75.2 ms | 203.2 KB | 2002 |
| `BenchReplayStep1000Frames` | 1.0 ms | 27.8% | 1.1 ms | 15.9 KB | 40 |
| `BenchStateHasher10k` | 2.9 ms | 74.2% | 4.0 ms | 0 B | 0 |

Note: on `Lin 0.20.2`, roughly 34 ms of the ~46 ms encode and ~55 ms decode times for the ~75 KB benchmark payload is spent inside `std.hash.Crc32` (table lookup overhead in `hash_core.lin` compared with `0.5 ms` for `std.hash.Fnv1a64` on the same buffer).

## Known Limitations

- In-memory binary serialization only; file I/O, compression, and network transport are intentionally out of scope so the package stays portable to `wasm32` and `js`.
- Only LREP format version `1` is supported; no automatic schema migration or delta compression across frames yet.
- State verification uses caller-supplied integer/fixed-point hashes (`StateHasher` or custom `U64`); raw floating-point simulation state may still vary across libm implementations.
- `ReplayData.Encode` / `Decode` use `std.hash.Crc32` for wire integrity rather than a cryptographic MAC, so they detect accidental corruption rather than authenticated adversarial tampering.

## License

Apache-2.0 — see [LICENSE](LICENSE).
