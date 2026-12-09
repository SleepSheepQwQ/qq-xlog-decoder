# QQXlog Decoder

Decode QQXlog log files — Tencent's private branch of Mars XLog framework.

## Background

QQ uses a modified version of [Mars XLog](https://github.com/Tencent/mars) (namespace `mars::qqxlog` instead of `mars::xlog`). The library is `libmarsxlog.so` extracted from the QQ APK.

### QQXlog Format

- **Header**: `~~~~~ begin of QQXlog mmap ~~~~~`
- **Binary body**: compressed (zstd/zlib) and optionally encrypted (TEA + ECDH) log entries
- **Footer**: `~~~~~ end of QQXlog mmap ~~~~~[range][timestamp]`

### Magic Numbers

Standard Mars XLog magics (0x01-0x0D) are supported. QQ uses a custom magic `0x11` which may have a different header layout.

### Log Volume

QQ generates ~1.5GB of MSF logs per week across multiple processes (mobileqq, MSF, peak, tool, video, qzone).

## Building

```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
```

## Usage

```bash
./decode_qqxlog <logfile.qqxlog>
# Output: <logfile>.log
```

## Files

- `decode_qqxlog.c` — Modified decoder with QQ magic 0x11 support
- `decode_log_file.c` — Original decoder from Rprop/decode_mars_log_file
- `libmarsxlog.so` — QQ's native library (for binary analysis)
- `samples/` — Sample QQXlog files for testing
- `micro-ecc-master/` — ECDH library for decryption

## TODO

- [ ] Determine QQ's exact header format for magic 0x11
- [ ] Extract QQ's ECDH private key for decryption
- [ ] Support QQ's TEA encryption variant
- [ ] Add brute-force header detection mode
