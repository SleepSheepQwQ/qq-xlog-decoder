# QQXlog Binary Format Analysis

## Extracted from QQ APK (libmarsxlog.so)

### Library Info
- **Source path**: `/Users/jchengchen/tencent_project/QQXlog/mars/log/jni/Java2C_Xlog.cc`
- **Namespace**: `mars::qqxlog` (not standard `mars::xlog`)
- **Size**: 662KB (arm64)

### Key Symbols
```
appender_open(XLogConfig const&)          - Initialize logger
appender_flush()                          - Flush async buffer
appender_flush_sync()                     - Flush synchronously
appender_android_extract_log(...)          - Extract/decode logs (Android)
appender_extract_log(...)                 - Extract/decode logs (generic)
appender_set_max_file_size(uint64)        - Max file size before split
appender_set_max_alive_duration(long)     - Max log file age
```

### Format Strings Found in Binary
```
~~~~~ begin of QQXlog mmap ~~~~~
~~~~~ end of QQXlog mmap ~~~~~%s
================= QQXlog open %s =================
```

### XLogConfig Struct (from disassembly)
QQ's XLogConfig has a different layout than standard Mars XLog. Fields observed:
- mode_ (int) - async/sync
- logdir_ (string)
- nameprefix_ (string) 
- pub_key_ (string) - ECDH public key for encryption
- compress_mode_ (int) - zlib/zstd
- compress_level_ (int)
- cachedir_ (string)
- cache_days_ (int)

### Magic Number
QQ uses custom magic `0x11` (decimal 17) in log entries.
Standard Mars magics: 0x01-0x0D. QQ's 0x11 is outside this range.

### Header Structure (hypothesis)
Standard Mars header for zstd/zlib:
```
magic(1) + seq(2) + begin_hour(1) + end_hour(1) + length(4) + crypt_key(64) = 73 bytes
```

QQ's header may differ. Sample data shows:
```
Offset 0x00: 11 01 00 00 06 ac 2c 96 ...
```

### Encryption
- Uses TEA (Tencent Encryption Algorithm) with ECDH key exchange
- LogCrypt class handles key exchange and encryption
- micro-ecc library (uECC) for secp256k1 curve
- BASE_KEY = 0xCC for key derivation

### Compression
- Supports Zlib (LogZlibBuffer) and Zstd (LogZstdBuffer)
- QQ likely uses Zstd (newer, better ratio)

### Log Volume
- QQ generates ~1.5GB/week of MSF logs
- Multiple processes: mobileqq (main), MSF, peak, tool, video, qzone
- Each process writes hourly files, 17-26MB each
- 7-day retention period
