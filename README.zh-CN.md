# rtsp

[English](README.md) | 简体中文

纯 Lin、零外部依赖的流媒体与安防推拉流协议核，完整实现 **RTSP 1.0**、**RTMP 1.0**、**RTP / RTCP**、**SDP**、**H.264 FU-A / STAP-A**、**HTTP-FLV**、**GB/T 28181 SIP-Lite** 与 **ONVIF WS-Discovery**。100% 安全纯 Lin（零 `unsafe`、零 FFI），在原生（`x86_64` / `aarch64`）、`wasm32-wasi` 与 `js-none` 目标下零警告通过编译。

## 特性

- **RTP / RTCP、H.264 与有界 GOP 秒开缓存（`src/rtp.lin`、`src/rtcp.lin`、`src/h264_gop.lin`）**：
  - RFC 3550 RTP 解析器与零分配写入器 `WriteRtpPacketInto`（严格校验 `V=2`、P/X/CC/CSRC/扩展头/Padding，全量无溢出减法边界）。
  - RFC 3550 / 4585 RTCP 编解码：`SR (200)`、`RR (201)`、`SDES (202)`、`BYE (203)`、`NACK (205)`、`PLI (206)`。
  - RFC 6184 H.264 FU-A 分片与流式重组器 `H264Depacketizer`（支持单 NALU、STAP-A、FU-A），内置 `MAX_NALU_BYTES = 4 MiB` 帧炸弹上限与丢片安全自愈。
  - 有界 `GopCache`（`MAX_GOP_FRAMES = 300`、`MAX_GOP_BYTES = 16 MiB`），缓存 SPS/PPS 并在每个 IDR 关键帧自动轮转，支持直播首帧秒开。
- **SDP 解析与生成（`src/sdp.lin`）**：
  - 完整支持 RFC 4566 `v=` / `o=` / `s=` / `c=` / `t=` / `y=` / `m=` / `a=rtpmap` / `a=fmtp`（含 `sprop-parameter-sets`） / `a=control` / 媒体方向属性。
  - 硬上限 `MAX_SDP_BYTES = 64 KiB`、`MAX_SDP_TRACKS = 16`、`MAX_SDP_ATTRS = 128`，拦截 CRLF 注入。
- **RTSP 1.0 Sans-IO 状态机与防重放 Digest 认证（`src/rtsp_proto.lin`、`src/rtsp_response.lin`、`src/rtsp_transport.lin`、`src/rtsp_auth.lin`、`src/rtsp_session.lin`）**：
  - 完整解析与生成 `OPTIONS`/`DESCRIBE`/`ANNOUNCE`/`SETUP`/`PLAY`/`PAUSE`/`RECORD`/`TEARDOWN`/`GET_PARAMETER`、`Transport`（TCP 交织 / UDP 端口 / SSRC）与 TCP `$` 交织帧（`MAX_RTSP_HEADER_BYTES = 16 KiB`、`MAX_INTERLEAVED_FRAME = 64 KiB`）。
  - `DigestAuthenticator` 默认支持 **SHA-256** 并兼容传统摄像机 **MD5**，内置单调 nonce、每 nonce 严格递增 `nc` 防重放窗口、`std.crypto.ConstantTimeEq` 常数时间比较与 `std.crypto.Zeroize` 密钥清零。
  - Sans-IO `RtspServerSession` 状态机（`Init -> Ready -> Playing/Recording -> Closed`）。
- **RTMP 1.0、AMF0 与 HTTP-FLV（`src/rtmp.lin`、`src/rtmp_chunk.lin`、`src/amf_flv.lin`）**：
  - RTMP 1.0 C0/C1/C2/S0/S1/S2（`1536B`）完整握手状态机。
  - Chunk Stream 分包/重组（`fmt 0/1/2/3`、`SetChunkSize` 夹紧 `[128, 65536]`、`WindowAckSize`、Video `9`/Audio `8`/Data `18`/Command `20`，单消息硬上限 `MAX_RTMP_MSG_BYTES = 4 MiB`）。
  - 有界 AMF0 编解码（Number/Boolean/String/Object/Null/ECMAArray/StrictArray，硬嵌套深度上限 `MAX_AMF_DEPTH = 16`）。
  - 零分配 HTTP-FLV 文件头（`FLV\x01`）与 Script/Video/Audio Tag 封装与解析。
- **GB/T 28181 SIP-Lite 与 ONVIF WS-Discovery（`src/gb_onvif.lin`）**：
  - 支持 GB28181 `REGISTER`、`INVITE`（含 SDP `y=` SSRC）、`ACK`、`BYE`、`MESSAGE` Keepalive & Catalog，具备 CRLF 注入拦截与 XML 转义。
  - ONVIF WS-Discovery `Probe` / `ProbeMatches` 编解码，严格拦截 `<!DOCTYPE` / `<!ENTITY` 防止 XXE 攻击。

## 使用示例

```lin
import rtsp

fun ParseIncomingRtp(wire: Slice[U8]) -> I64 {
	let hdr = match rtsp.ParseRtpPacket(wire) {
		.Ok(h) => h
		.Err(err) => panic err.message
	}
	hdr.payloadLen
}
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0`、`rtsp 0.1.4`，100% 安全纯 Lin / 零 `unsafe`）下运行 `lin bench --opt speed --time 100ms --samples 3 .` 实测结果：

| Benchmark | `0.1.3` (`pre_opt`) | `0.1.4` 中位数 | 变化 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRtpParseBuild` | `719.1 ns` | `616.0 ns` | `-14.3%` | `1.83 GB/s` | `0 B` | `0` |
| `BenchH264FuAReassembly64KB` | `5.9 us` | `5.9 us` | `-0.9%` | `10.38 GB/s` | `64.0 KB` | `2` |
| `BenchRtspRequestParse` | `1.7 us` | `1.5 us` | `-7.4%` | `119.3 MB/s` | `567 B` | `5` |
| `BenchRtmpChunkDemux16KB` | `1.8 us` | `1.7 us` | `-6.5%` | `8.90 GB/s` | `16.1 KB` | `4` |
| `BenchFlvTagMux` | `1.8 us` | `1.7 us` | `-5.0%` | `2.25 GB/s` | `0 B` | `0` |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
