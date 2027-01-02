# rtsp

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-external-dependency streaming and IP-camera protocol core supporting **RTSP 1.0**, **RTMP 1.0**, **RTP / RTCP**, **SDP**, **H.264 FU-A / STAP-A**, **HTTP-FLV**, **GB/T 28181 SIP-Lite**, and **ONVIF WS-Discovery**. 100% safe pure Lin (zero `unsafe`, zero FFI), compiling cleanly on native (`x86_64` / `aarch64`), `wasm32-wasi`, and `js-none`.

## Features

- **RTP / RTCP, H.264 & Bounded GOP Cache (`src/rtp.lin`, `src/rtcp.lin`, `src/h264_gop.lin`)**:
  - RFC 3550 RTP parser & zero-alloc `WriteRtpPacketInto` (`V=2`, P/X/CC/M/PT/Seq/Timestamp/SSRC/CSRC/Extension/Padding with overflow-safe subtraction bounds).
  - RFC 3550 / 4585 RTCP codecs: `SR (200)`, `RR (201)`, `SDES (202)`, `BYE (203)`, `NACK (205)`, `PLI (206)`.
  - RFC 6184 H.264 FU-A fragmentation & streaming `H264Depacketizer` (Single-NALU, STAP-A, FU-A) with `MAX_NALU_BYTES = 4 MiB` frame-bomb protection and automatic packet-loss recovery.
  - Bounded `GopCache` (`MAX_GOP_FRAMES = 300`, `MAX_GOP_BYTES = 16 MiB`) storing SPS/PPS and rotating cleanly on every IDR keyframe for instant live playback.
- **SDP Parser & Generator (`src/sdp.lin`)**:
  - RFC 4566 `v=` / `o=` / `s=` / `c=` / `t=` / `y=` / `m=` / `a=rtpmap` / `a=fmtp` (including `sprop-parameter-sets`) / `a=control` / direction attributes.
  - Hard caps `MAX_SDP_BYTES = 64 KiB`, `MAX_SDP_TRACKS = 16`, `MAX_SDP_ATTRS = 128`, plus CRLF injection guards.
- **RTSP 1.0 Sans-IO State Machine & Anti-Replay Digest Auth (`src/rtsp_proto.lin`, `src/rtsp_response.lin`, `src/rtsp_transport.lin`, `src/rtsp_auth.lin`, `src/rtsp_session.lin`)**:
  - Full request/response parser & serializer (`OPTIONS`, `DESCRIBE`, `ANNOUNCE`, `SETUP`, `PLAY`, `PAUSE`, `RECORD`, `TEARDOWN`, `GET_PARAMETER`), `Transport` (TCP interleaved / UDP ports / SSRC), and TCP `$` interleaved framing (`MAX_RTSP_HEADER_BYTES = 16 KiB`, `MAX_INTERLEAVED_FRAME = 64 KiB`).
  - `DigestAuthenticator` supporting **SHA-256** (default) and legacy IP-camera **MD5**, with monotonic server nonces, per-nonce strictly monotonic `nc` anti-replay enforcement, `std.crypto.ConstantTimeEq`, and `std.crypto.Zeroize`.
  - Sans-IO `RtspServerSession` (`Init -> Ready -> Playing/Recording -> Closed`).
- **RTMP 1.0, AMF0 & HTTP-FLV (`src/rtmp.lin`, `src/rtmp_chunk.lin`, `src/amf_flv.lin`)**:
  - RTMP 1.0 C0/C1/C2/S0/S1/S2 (`1536B`) handshake state machine.
  - Chunk Stream demuxer/muxer (`fmt 0/1/2/3`, `SetChunkSize` clamped `[128, 65536]`, `WindowAckSize`, Video `9`/Audio `8`/Data `18`/Command `20`, hard `MAX_RTMP_MSG_BYTES = 4 MiB`).
  - Bounded AMF0 codec (`Number`, `Boolean`, `String`, `Object`, `Null`, `ECMAArray`, `StrictArray`, hard `MAX_AMF_DEPTH = 16`).
  - Zero-alloc HTTP-FLV header (`FLV\x01`) and Script/Video/Audio Tag muxer & validator.
- **GB/T 28181 SIP-Lite & ONVIF WS-Discovery (`src/gb_onvif.lin`)**:
  - GB/T 28181 `REGISTER`, `INVITE` (with SDP `y=` SSRC), `ACK`, `BYE`, `MESSAGE` Keepalive & Catalog with CRLF injection protection and XML escaping.
  - ONVIF WS-Discovery `Probe` / `ProbeMatches` with strict XXE (`<!DOCTYPE` / `<!ENTITY`) rejection.

## Usage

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

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on `aarch64-macos` (`Lin 0.22.0`, `rtsp 0.1.4`, 100% safe pure Lin / zero `unsafe`):

| Benchmark | `0.1.3` (`pre_opt`) | `0.1.4` Median | Delta | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchRtpParseBuild` | `719.1 ns` | `616.0 ns` | `-14.3%` | `1.83 GB/s` | `0 B` | `0` |
| `BenchH264FuAReassembly64KB` | `5.9 us` | `5.9 us` | `-0.9%` | `10.38 GB/s` | `64.0 KB` | `2` |
| `BenchRtspRequestParse` | `1.7 us` | `1.5 us` | `-7.4%` | `119.3 MB/s` | `567 B` | `5` |
| `BenchRtmpChunkDemux16KB` | `1.8 us` | `1.7 us` | `-6.5%` | `8.90 GB/s` | `16.1 KB` | `4` |
| `BenchFlvTagMux` | `1.8 us` | `1.7 us` | `-5.0%` | `2.25 GB/s` | `0 B` | `0` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
