# replay

[English](README.md) | 简体中文

基于 [`lin-community/input`](https://github.com/lin-community/input) 构建的纯 [Lin](https://github.com/linlang-dev/lin) 确定性 `"LREP"` 帧输入二进制录制与回放库。

不依赖 `std.net`、`std.fs`、`std.time`、FFI 或 `unsafe`，可直接面向 Native、`wasm32` 和 `js` 编译。

## 核心特性

- **确定性 `"LREP"` v1 二进制格式**：采用小端字节序，与 `"LINA"` / `"LVEC"` 保持一致；包含 `"LREP"` 魔数、`U16` 版本号、`U64` 随机种子、`U32` 帧数、每帧 `dtMs`、可选 `U64` 状态校验哈希、与 `input.InputEvent` 完全对齐的 12 种输入事件，以及尾部 IEEE 802.3 CRC-32（`std.hash.Crc32`）。
- **严格且无损的 IEEE-754 编码**：通过 `BitCast`（`F64ToBits`/`BitsToF64`）与 `core.mem` 非对齐小端读取实现所有有限 `F64`（包括 `-0.0`、次正规数、`DBL_MIN`、`DBL_MAX`）逐位无损往返；编码与解码双端均拒收 `NaN`、`+Inf`、`-Inf` 及负数 `dtMs`。
- **预分配上限防护**：强制校验 `maxBytes`、`maxFrames`、`maxEventsPerFrame`、`maxTotalEvents`，并在预分配数组前先校验剩余负载字节下界，即使攻击者伪造了合法 CRC32 的超大计数头也无法触发 OOM。
- **完整性与损坏拒收**：精确识别并拒绝错误魔数、不支持版本、CRC32 失配、任意字节位置截断、CRC 尾部前的多余脏数据、未知帧标志位、未知事件 tag 以及非有限/负浮点数。
- **整数/定点状态校验**：内置零 GC 的 64 位 FNV-1a `StateHasher`，优先对整数与定点数状态做摘要以避免跨平台 libm 末位舍入差异；回放状态偏离时返回 `StateHashMismatch`。
- **直连 `input.InputState`**：`ReplayPlayer.StepAndFeed(state)` 可按录制顺序把当帧事件送入 `input.InputState`，由调用方在 `EndFrame()` 前读取边沿状态。

## 二进制格式（`"LREP"` v1，小端）

| 区域 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 文件头 | 4 B | `magic` | ASCII `"LREP"`（`0x4C 0x52 0x45 0x50`） |
| 文件头 | 2 B | `version` | `U16`（固定为 `1`） |
| 文件头 | 8 B | `seed` | `U64` 确定性随机种子 |
| 文件头 | 4 B | `frameCount` | `U32` 总帧数 |
| 帧 × N | 8 B | `dtMs` | 有限非负 IEEE-754 `F64`（`-0.0` 归一化为 `+0.0`） |
| 帧 × N | 1 B | `flags` | 第 0 位（`0x01`）表示存在 `stateHash`，其余位必须为 `0` |
| 帧 × N | 0 或 8 B | `stateHash` | 仅在 `flags & 0x01 != 0` 时存在（`U64`） |
| 帧 × N | 4 B | `eventCount` | `U32` 当帧事件数量 |
| 事件 × M | 1 B + 载荷 | `event` | Tag `0..11`，与 `input.InputEvent` 12 个变体一一对应 |
| 文件尾 | 4 B | `crc32` | 对字节区间 `0 .. len - 4` 计算的 IEEE 802.3 CRC-32 |

## 安装

```toml
[dependencies]
"lin-community/replay" = "0.1.3"
```

依赖 `"lin-community/input" = ">=0.1.0"`，要求 Lin `>=0.22.0`。

## 快速上手

```lin
import input
import replay

let map = input.InputMap.New()
_ = map.BindKey("jump", input.KEY_SPACE)

// 录制一帧并附带状态哈希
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

// 解码回放并校验状态哈希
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

## API 概览

- **错误类型**：`ReplayErrorKind`（`BadMagic`、`BadVersion`、`BadCrc`、`Truncated`、`TrailingData`、`Corrupt`、`InvalidData`、`LimitExceeded`、`StateHashMismatch`、`EndOfReplay`）、`ReplayError`（`New`、`ToString`）。
- **上限与编解码**：`ReplayLimits`（`Default`，默认 `maxBytes = 64 MiB`、`maxFrames = 1,000,000`、`maxEventsPerFrame = 65,536`、`maxTotalEvents = 10,000,000`）、`IsFiniteF64`、`F64ToBits`、`BitsToF64`、`ValidateDtMs`。
- **数据结构与哈希**：`ReplayFrame`（`New`、`WithHash`）、`ReplayData`（`New`、`FrameCount`、`TotalEvents`、`Encode`、`EncodeWithLimits`、`Decode`、`DecodeWithLimits`）、`StateHasher`（`New`、`Reset`、`WriteU8`、`WriteBool`、`WriteI32`、`WriteU32`、`WriteI64`、`WriteU64`、`WriteFixed`、`Finish`）。
- **录制器**：`ReplayRecorder`（`New`、`NewWithLimits`、`Seed`、`FrameCount`、`TotalEvents`、`RecordEvent`、`CommitFrame`、`CommitFrameWithHash`、`RecordFrame`、`RecordFrameWithHash`、`Reset`、`Finish`、`Encode`）。
- **回放器**：`ReplayPlayer`（`New`、`FromBytes`、`FromBytesWithLimits`、`Seed`、`FrameCount`、`Cursor`、`Remaining`、`IsDone`、`Reset`、`PeekFrame`、`NextFrame`、`StepAndFeed`、`VerifyStateHash`、`VerifyLastFrameHash`）。

## 性能基准

历史基线，在 `Lin 0.20.2`（`aarch64-macos`，`warmup=50ms`）上执行 `lin bench . --samples 5 --time 200ms` 实测（早于 `0.1.3` 的 `BitCast` 与非对齐小端编解码优化）：

| 基准项 | 中位数 | 波动 +/- | 均值 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncode1000Frames` | 46.6 ms | 14.7% | 46.3 ms | 75.3 KB | 2 |
| `BenchDecode1000Frames` | 55.3 ms | 83.8% | 75.2 ms | 203.2 KB | 2002 |
| `BenchReplayStep1000Frames` | 1.0 ms | 27.8% | 1.1 ms | 15.9 KB | 40 |
| `BenchStateHasher10k` | 2.9 ms | 74.2% | 4.0 ms | 0 B | 0 |

说明：在 `Lin 0.20.2` 中，约 75 KB 负载下 `BenchEncode1000Frames`（~46 ms）与 `BenchDecode1000Frames`（~55 ms）有约 34 ms 消耗在 `std.hash.Crc32` 的查表开销上（同尺寸缓冲区 `std.hash.Fnv1a64` 仅需约 `0.5 ms`）。

## 已知限制

- 仅提供纯内存二进制编解码，不包含文件落盘、压缩或网络传输，以保持对 `wasm32` 与 `js` 目标的完整可移植性。
- 当前仅支持 `"LREP"` 版本 `1`，暂未提供版本迁移与帧间差分压缩。
- 状态一致性校验依赖调用方传入的整数/定点数哈希；若直接对浮点模拟状态求哈希，仍可能受不同平台 libm 末位舍入影响。
- `std.hash.Crc32` 仅用于防偶然损坏校验，不提供密码学防篡改认证。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
