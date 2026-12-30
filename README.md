# replay

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) deterministic `"LREP"` binary frame-input recorder and replayer built on [`lin-community/input`](https://github.com/lin-community/input).

No `std.net`, `std.fs`, `std.time`, FFI, or `unsafe` — compiles cleanly for Native, `wasm32`, and `js`.

## Features

- **Deterministic `"LREP"` v1 Wire Format**: little-endian binary stream aligned with `"LINA"` and `"LVEC"`, featuring `"LREP"` magic, `U16` version, `U64` PRNG seed, `U32` frame count, per-frame `dtMs`, optional `U64` state hash, verbatim `input.InputEvent` list (all 12 variants), and a trailing IEEE 802.3 CRC-32 (`std.hash.Crc32`).
- **Strict IEEE-754 Encoding**: finite `F64` values (including `-0.0`, subnormals, `DBL_MIN`, and `DBL_MAX`) round-trip bit-identically via safe `F64.ToBits()`/`F64.FromBits()` (`F64ToBits`/`BitsToF64`) and portable little-endian reads (`0 unsafe`); `NaN`, `+Inf`, `-Inf`, and negative `dtMs` are rejected on both encode and decode.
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
"lin-community/replay" = "^0.1.4"
```

Depends on `"lin-community/input" = ">=0.1.0"`. Requires Lin `>=0.22.0-rc.1`.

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

## Performance Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with official `Lin 0.22.0-rc.1` (`lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | `0.1.3` | `0.1.4` (`0 unsafe`) | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncode1000Frames` | `1.1 ms` | `773.2 us` | `1.42x` | `75.3 KB` | `2` |
| `BenchDecode1000Frames` | `1.1 ms` | `955.9 us` | `1.15x` | `203.2 KB` | `2002` |
| `BenchReplayStep1000Frames` | `171.9 us` | `176.3 us` | `0.98x` | `15.9 KB` | `40` |
| `BenchStateHasher10k` | `259.4 us` | `183.2 us` | `1.42x` | `0 B` | `0` |

## Known Limitations

- In-memory binary serialization only; file I/O, compression, and network transport are intentionally out of scope so the package stays portable to `wasm32` and `js`.
- Only LREP format version `1` is supported; no automatic schema migration or delta compression across frames yet.
- State verification uses caller-supplied integer/fixed-point hashes (`StateHasher` or custom `U64`); raw floating-point simulation state may still vary across libm implementations.
- `ReplayData.Encode` / `Decode` use `std.hash.Crc32` for wire integrity rather than a cryptographic MAC, so they detect accidental corruption rather than authenticated adversarial tampering.

## License

Apache-2.0 — see [LICENSE](LICENSE).
