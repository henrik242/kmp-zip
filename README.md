# kmp-zip

Kotlin Multiplatform ZIP, GZIP, and zlib/raw DEFLATE library for JVM, Android, iOS, macOS, Linux, Windows, Kotlin/JS, and Kotlin/Wasm (wasmJs) targets, with encryption support.

Provides `ByteArrayInputStream`, `ByteArrayOutputStream`, `ZipInputStream`, `ZipOutputStream`, `GzipInputStream`, `GzipOutputStream`, `InflateInputStream`, and `DeflateOutputStream` with a common API across platforms. Supports reading and writing encrypted ZIP archives:
- **WinZip AES** (AES-128/192/256, AE-1 and AE-2 formats) — strong encryption, compatible with 7-Zip, WinRAR, etc.
- **PKWare traditional** (ZipCrypto) — legacy encryption compatible with all ZIP tools including macOS `zip` and Windows Explorer

All ZIP, GZIP, and crypto logic is implemented in common Kotlin. Platform-specific code is limited to thin wrappers around native primitives: `java.util.zip` + `javax.crypto` on JVM, `platform.zlib` + `CommonCrypto` on Apple targets, `platform.zlib` + a pure-Kotlin AES/HMAC/PBKDF2 fallback on Linux and Windows native targets, and on js and wasmJs the same pure-Kotlin crypto + `kmp-zlib`, a pure-Kotlin port of [pako](https://github.com/nodeca/pako)'s zlib (MIT and Zlib licenses).

## Modules

| Artifact | Description |
|----------|-------------|
| `no.synth:kmp-zip` | Core I/O, ZIP, and GZIP streams |
| `no.synth:kmp-zlib` | Pure-Kotlin zlib (raw DEFLATE, zlib, gzip) ported from pako, for every target. kmp-zip uses it on js and wasmJs; on JVM and native it uses the faster platform zlib. MIT and Zlib licenses. See [kmp-zlib](#kmp-zlib-deflater-and-inflater). |
| `no.synth:kmp-zip-kotlinx` | [kotlinx-io](https://github.com/Kotlin/kotlinx-io) `Source`/`Sink` adapters (both directions) for the core streams |
| `no.synth:kmp-zip-okio` | [OkIO](https://square.github.io/okio/) `BufferedSource`/`BufferedSink`/`Source`/`Sink` adapters (both directions) for the core streams |
| `kmp-zip-cli` | Command-line tool for ZIP/GZIP operations — ships as standalone native binaries on macOS / Linux / Windows, with a JVM fallback. Not published to Maven Central. |

## Targets

- **JVM** (Java 8 baseline, class version 52; also consumable from Android, minSdk 21)
- **iosArm64**, **iosSimulatorArm64**
- **macosArm64**
- **linuxX64**, **linuxArm64**
- **mingwX64**
- **js** (browser, Node 20+) — see [JS notes](#js-and-wasmjs-notes) below
- **wasmJs** (browser, Node 20+) — see [JS notes](#js-and-wasmjs-notes) below

**Intel Macs (`macosX64`):** Kotlin 2.5.0 no longer compiles for this target, so 3.0.0 and later do not support it. Use 2.1.0, the last version that publishes `macosX64` and the `kmpzip-macos-x64` CLI binary ([release](https://github.com/henrik242/kmp-zip/releases/tag/v2.1.0)).

The published JVM artifacts are compiled with `jvmTarget = 1.8` and `-Xjdk-release=1.8`, so they emit class version 52 and link only against Java 8 APIs, and the published Gradle metadata declares `org.gradle.jvm.version = 8`. CI checks the class version of every published jar, runs the JVM test suites on a real JDK 8, and resolves the published artifact from a Java 8 consumer build.

## JS and wasmJs notes

Both JS-hosted targets ship the same library API as every other target, and share one implementation — only the `ByteArray` <-> `Uint8Array` marshalling is written per target. There is no `kmp-zip-cli` for either, and no `zipTo`/`unzipFrom` filesystem helpers in the adapter modules — work with `ByteArray` and the stream classes, and wire any file I/O on the host side.

A working browser sample lives in [`samples/browser-demo`](samples/browser-demo) — a single page that picks a `.gz` or `.zip` file from disk, runs it through `GzipInputStream` / `ZipInputStream` in the browser tab, and prompts for a password if the archive is encrypted. It builds from one source set for both targets, so pick either:

```sh
./gradlew :samples:browser-demo:jsBrowserDevelopmentRun
./gradlew :samples:browser-demo:wasmJsBrowserDevelopmentRun
```

That builds the bundle, starts a webpack dev server on `http://localhost:8080`, and opens it. The sample also ships `jsNodeTest` / `wasmJsNodeTest` harnesses that run every archive in `kmp-zip/src/commonTest/resources/testdata/` through the sample's pipeline — see [`samples/browser-demo/README.md`](samples/browser-demo/README.md).

### Runtime caveats:

- **No npm dependencies.** Deflate/inflate comes from `kmp-zlib`, an ordinary Maven dependency. After upgrading from 2.0.0, which used pako, `./gradlew kotlinUpgradeYarnLock` drops pako from your `yarn.lock`.
- **Bundles include MIT- and Zlib-licensed code.** `kmp-zlib` is a port of pako (MIT) and zlib (Zlib license). Its jars carry the notices in `META-INF/LICENSE`, but a js/wasmJs bundle does not; if you ship one, include [`kmp-zlib/LICENSE`](kmp-zlib/LICENSE) with your third-party notices.
- **`fileSeekableSource` is Node-only, and on `js` it breaks browser bundling.** It binds Node's `node:fs`, which a bundler resolves statically: on `js`, merely referencing `fileSeekableSource` from code reachable in a browser bundle fails the build with `Can't resolve 'node:fs'`. Keep it behind a Node-only entry point, or use `ByteArraySeekableSource` in the browser. Unreachable references are dropped cleanly on both targets.
- **`Crypto.randomBytes` requires Web Crypto.** Calls `globalThis.crypto.getRandomValues`, which is available in any browser context (HTTPS *or* plain `http://`) and Node 20+. If the runtime doesn't expose Web Crypto — sandboxed JS realms, browsers with Web Crypto disabled by policy — the call throws `IllegalStateException` naming the likely cause.
- **Long-running compression blocks the UI thread.** The codec is synchronous; deflating a multi-MB archive on the main browser thread can stall rendering for hundreds of ms. For anything beyond small archives, run kmp-zip in a `DedicatedWorker`. Neither target depends on `window`/`document`, so a worker works without extra setup.

## Threat model

**Don't encrypt long-lived archives in a browser tab.** Use the JVM/Apple targets or do encryption server-side. The pure-Kotlin AES used on Linux, Windows, js, and wasmJs is table-based and leaks key bits via cache-timing on shared hardware. In a browser, same-origin attacker JS runs in the same renderer process; an in-process leak there recovers the AES key directly — strictly worse than the PBKDF2 brute-force baseline that protects an archive at rest. (PBKDF2 forces an attacker with only the encrypted bytes to brute-force the password; an in-process AES leak skips that step entirely.) JVM and Apple targets use platform AES (`javax.crypto` / `CommonCrypto`) and are not affected.

Decrypting attacker-supplied archives with a user-typed password in the browser is fine — the password is already there. PBKDF2 and HMAC-SHA1 are not table-based and have no known cache-timing leakage in the pure-Kotlin impl.

**Decompression bombs.** kmp-zip does not enforce an upper bound on inflated output. A 1 KB compressed stream can inflate to 1 GB. Cap untrusted ZIP reads explicitly:

```kotlin
val MAX_BYTES = 100L * 1024 * 1024  // 100 MB
val out = ByteArray(8192)
var total = 0L
while (true) {
    val n = zis.read(out)
    if (n == -1) break
    total += n
    if (total > MAX_BYTES) error("Entry exceeds size limit")
    sink.write(out, 0, n)
}
```

The `ZipEntry.size` field declares the uncompressed size up front and can be checked before reading; the running counter handles archives that lie about declared size. js and wasmJs are the most exposed targets — browser-side ZIP reading of untrusted input is a liability and should be validated accordingly.

## Installation

Published on [Maven Central](https://central.sonatype.com/artifact/no.synth/kmp-zip). No special repository configuration needed.

```kotlin
kotlin {
    // Add the targets you need, including the JS-hosted ones:
    // js { browser(); nodejs() }
    // wasmJs { browser(); nodejs() }

    sourceSets {
        commonMain {
            dependencies {
                implementation("no.synth:kmp-zip:2.1.0")

                // Optional: kotlinx-io adapters
                implementation("no.synth:kmp-zip-kotlinx:2.1.0")

                // Optional: OkIO adapters
                implementation("no.synth:kmp-zip-okio:2.1.0")

                // Optional: the zlib codec alone, without kmp-zip
                implementation("no.synth:kmp-zlib:2.1.0")
            }
        }
    }
}
```

## API

### `kmp-zip` — `no.synth.kmpzip.io`

| Type | Description |
|------|-------------|
| `InputStream` | Abstract class — `read()`, `read(ByteArray, off, len)`, `available()`, `skip()`, `close()`, etc. |
| `OutputStream` | Abstract class — `write(Int)`, `write(ByteArray, off, len)`, `flush()`, `close()` |
| `ByteArrayInputStream` | Reads from a `ByteArray`. Full Java-compatible API. |
| `ByteArrayOutputStream` | Auto-growing buffer with `toByteArray()`, `size()`, `reset()`, `writeTo()` |
| `InputStream.readBytes()` | Extension that reads all remaining bytes |
| `IOException` | Base for all read-path exceptions. On the JVM it is `java.io.IOException` (typealias); in common code, catch `no.synth.kmpzip.io.IOException`. See [Error handling](#error-handling). |
| `NoProgressException` | A source or codec that neither advances nor ends (would otherwise loop forever). Extends `IOException`. |
| `SeekableSource` | Random-access, read-only byte source — positional `read(position, into, off, len)` + `size`. Used by `ZipFile`. |
| `ByteArraySeekableSource(ByteArray)` | In-memory `SeekableSource`; works on every target including js/wasmJs in the browser |
| `fileSeekableSource(path)` | File-backed `SeekableSource` that reads lazily by position. JVM/Apple/Linux/Windows native and js/wasmJs on Node (not browser). Windows native is capped at 2 GB (32-bit file offsets). |

### `kmp-zip` — `no.synth.kmpzip.zip`

| Type | Description |
|------|-------------|
| `ZipInputStream(InputStream, password?, verifyCentralDirectory?)` | Reads ZIP entries — `nextEntry`, `closeEntry()`, `read()`, `readBytes()`. Pass a password (`ByteArray` or `String`) to decrypt encrypted entries (auto-detects AES or legacy). `nextEntry` throws `ZipFormatException` if the input ends, or an unknown `PK` record follows, before the central directory. With `verifyCentralDirectory = true` (pass it by name), it also reads the central directory when the entries end and checks it against them; see [Verify a streamed ZIP](#verify-a-streamed-zip). |
| `ZipInputStream(ByteArray, password?, verifyCentralDirectory?)` | Convenience factory |
| `ZipFile(SeekableSource, password?)` | Random-access reader — parses the central directory, then `getEntry(name)` / `entries` / `getInputStream(entry)` seek straight to one entry without streaming the whole archive. Decrypts AES and legacy entries like `ZipInputStream`. Reads ZIP64. |
| `ZipFile(ByteArray, password?)` | Convenience factory |
| `ZipOutputStream(OutputStream, password?, encryption?, aesStrength?)` | Writes ZIP entries — `putNextEntry()`, `closeEntry()`, `write()`, `finish()`, `setMethod()`, `setLevel()`. Pass a password to encrypt all entries. Writes ZIP64 records where needed (entries or offsets of 4 GiB or more, 65535+ entries); set `ZipEntry.size` up front on a DEFLATED entry known to be that large. Entries are streamed, encrypted ones included. A STORED entry needs `size` and `crc` set before `putNextEntry` (AE-2 only `size`). |
| `ZipEntry` | Entry metadata — `name`, `size`, `compressedSize`, `crc`, `method`, `isDirectory`, `time`, `comment`, `extra` |
| `isZip(ByteArray)` | Four-byte sniff: `true` if the data starts with a local-file-header or end-of-central-directory signature. Not validation. |
| `ZipConstants` | `STORED = 0`, `DEFLATED = 8` |
| `ZipEncryption` | `AES` (default, strong), `LEGACY` (PKWare traditional, for compatibility) |
| `AesStrength` | `AES_128`, `AES_192`, `AES_256` (default) |
| `ZipException` | Base for archive failures; extends `IOException`. (Simple name collides with `java.util.zip.ZipException` on the JVM — alias one if you import both.) |
| `ZipFormatException` | Malformed, corrupt, or truncated archive |
| `ZipUnsupportedFeatureException` | Valid archive, unimplemented feature (split/spanned, unknown method) |
| `ZipPasswordException` | Missing or wrong password (see [Error handling](#error-handling)) |

### `kmp-zip` — `no.synth.kmpzip.crypto`

| Type | Description |
|------|-------------|
| `Crypto.pbkdf2(password, salt, iterations, keyLengthBytes)` | PBKDF2 key derivation with HMAC-SHA1 |
| `Crypto.hmacSha1(key, data)` | HMAC-SHA1 message authentication |
| `Crypto.crc32(data)` | CRC-32 checksum (pure Kotlin, no platform dependency) |
| `Crypto.randomBytes(size)` | Cryptographically secure random bytes |

### `kmp-zip` — `no.synth.kmpzip.gzip`

| Type | Description |
|------|-------------|
| `GzipInputStream(InputStream)` | Decompresses a GZIP stream — `read()`, `available()`, `close()` |
| `GzipInputStream(ByteArray)` | Convenience factory |
| `GzipOutputStream(OutputStream)` | Compresses data in GZIP format — `write()`, `finish()`, `flush()`, `close()` |
| `isGzip(ByteArray)` | Two-byte sniff: `true` if the data starts with the GZIP magic `0x1f 0x8b`. Not validation. |
| `GzipException` | Base for GZIP stream failures; extends `IOException`. |
| `GzipFormatException` | Not GZIP format, corrupt, or truncated. On the JVM, `java.util.zip` codec errors are mapped to this type too. |

### `kmp-zip` - `no.synth.kmpzip.deflate`

| Type | Description |
|------|-------------|
| `InflateInputStream(InputStream, format?)` | Decompresses zlib (default) or raw DEFLATE data. Verifies the zlib Adler-32 checksum. Ends with the compressed data, but may have read input past it. |
| `InflateInputStream(ByteArray, format?)` | Convenience factory |
| `DeflateOutputStream(OutputStream, format?, level?)` | Compresses as zlib (default) or raw DEFLATE, at level 0-9 or -1 for the codec default: `write()`, `finish()`, `flush()`, `close()` |
| `DeflateFormat` | `ZLIB` (RFC 1950: 2-byte header, Adler-32 trailer), `RAW` (RFC 1951, as stored in ZIP entries) |
| `DeflateException` | Base for DEFLATE stream failures; extends `IOException`. |
| `DeflateFormatException` | Corrupt or truncated data, a bad zlib header or checksum, or a preset dictionary (not supported). |

### `kmp-zip-kotlinx` — `no.synth.kmpzip.kotlinx`

| Type | Description |
|------|-------------|
| `SourceInputStream(Source)` | Wraps a kotlinx-io `Source` as an `InputStream` |
| `SinkOutputStream(Sink)` | Wraps a kotlinx-io `Sink` as an `OutputStream` |
| `InputStreamSource(InputStream)` | Wraps an `InputStream` as a kotlinx-io `RawSource` |
| `OutputStreamSink(OutputStream)` | Wraps an `OutputStream` as a kotlinx-io `RawSink` |
| `Source.asInputStream()` | Extension shorthand |
| `Sink.asOutputStream()` | Extension shorthand |
| `InputStream.asSource()` | Extension shorthand |
| `OutputStream.asSink()` | Extension shorthand |
| `ZipInputStream(Source)` | Factory — creates a `ZipInputStream` from a `Source` |
| `ZipOutputStream(Sink)` | Factory — creates a `ZipOutputStream` from a `Sink` |
| `GzipInputStream(Source)` | Factory — creates a `GzipInputStream` from a `Source` |
| `GzipOutputStream(Sink)` | Factory — creates a `GzipOutputStream` from a `Sink` |
| `InflateInputStream(Source, format?)` | Factory - creates an `InflateInputStream` from a `Source` |
| `DeflateOutputStream(Sink, format?, level?)` | Factory - creates a `DeflateOutputStream` from a `Sink` |
| `FileSystem.zipTo(target, sources, ...)` | Suspend helper — recursively zips files/directories into `target` |
| `FileSystem.unzipFrom(archive, target, ...)` | Suspend helper — extracts `archive` into `target`, rejecting unsafe entry names |

### `kmp-zip-okio` — `no.synth.kmpzip.okio`

| Type | Description |
|------|-------------|
| `SourceInputStream(BufferedSource)` | Wraps an OkIO `BufferedSource` as an `InputStream` |
| `SinkOutputStream(BufferedSink)` | Wraps an OkIO `BufferedSink` as an `OutputStream` |
| `InputStreamSource(InputStream)` | Wraps an `InputStream` as an OkIO `Source` |
| `OutputStreamSink(OutputStream)` | Wraps an `OutputStream` as an OkIO `Sink` |
| `BufferedSource.asInputStream()` | Extension shorthand |
| `BufferedSink.asOutputStream()` | Extension shorthand |
| `InputStream.asSource()` | Extension shorthand |
| `OutputStream.asSink()` | Extension shorthand |
| `ZipInputStream(BufferedSource)` | Factory — creates a `ZipInputStream` from a `BufferedSource` |
| `ZipOutputStream(BufferedSink)` | Factory — creates a `ZipOutputStream` from a `BufferedSink` |
| `ZipFile(FileHandle, password?)` | Factory — random-access `ZipFile` over an okio `FileHandle` (open via `FileSystem.openReadOnly(path)`) |
| `FileHandle.asSeekableSource()` | Adapts an okio `FileHandle` to a `SeekableSource` |
| `GzipInputStream(BufferedSource)` | Factory — creates a `GzipInputStream` from a `BufferedSource` |
| `GzipOutputStream(BufferedSink)` | Factory — creates a `GzipOutputStream` from a `BufferedSink` |
| `InflateInputStream(BufferedSource, format?)` | Factory - creates an `InflateInputStream` from a `BufferedSource` |
| `DeflateOutputStream(BufferedSink, format?, level?)` | Factory - creates a `DeflateOutputStream` from a `BufferedSink` |
| `FileSystem.zipTo(target, sources, ...)` | Suspend helper — recursively zips files/directories into `target` |
| `FileSystem.unzipFrom(archive, target, ...)` | Suspend helper — extracts `archive` into `target`, rejecting unsafe entry names |

## Error handling

Read failures throw typed exceptions. All extend `no.synth.kmpzip.io.IOException`, which
on the JVM is a typealias to `java.io.IOException`, so existing `catch (IOException)`
handlers keep working there; in common code, import and catch `no.synth.kmpzip.io.IOException`.
Each format also has a catchable base (`ZipException`, `GzipException`, `DeflateException`):

```kotlin
import no.synth.kmpzip.zip.ZipException
import no.synth.kmpzip.zip.ZipFormatException
import no.synth.kmpzip.zip.ZipPasswordException
import no.synth.kmpzip.zip.ZipUnsupportedFeatureException
// NB: ZipException collides by simple name with java.util.zip.ZipException on the JVM;
// alias one import if you use both.

try {
    ZipInputStream(bytes, password).use { /* read entries */ }
} catch (e: ZipPasswordException) {          // missing/wrong password
} catch (e: ZipUnsupportedFeatureException) { // split/spanned, unknown method
} catch (e: ZipFormatException) {            // not a ZIP, corrupt, or truncated (also from nextEntry)
} catch (e: ZipException) {                  // any other archive-level failure
}
```

New subtypes may appear in future versions, so always keep the base (`ZipException` /
`GzipException` / `DeflateException`, or `IOException`) as a fallback branch. WinZip AES entries carry a MAC,
so a wrong password is reported as `ZipPasswordException` and later corruption as
`ZipFormatException`; legacy PKWare ZipCrypto has no MAC, so it cannot tell the two apart
and its `ZipPasswordException` message says so.

On the JVM, catching `java.io.IOException` unifies these with I/O errors from the
underlying source (files, streams); on other targets, `no.synth.kmpzip.io.IOException`
covers only kmp-zip's own exceptions, not errors thrown by a source you supply.

## Usage

### Read a ZIP from a ByteArray

```kotlin
ZipInputStream(zipBytes).use { zis ->
    while (true) {
        val entry = zis.nextEntry ?: break
        println("${entry.name}: ${zis.readBytes().decodeToString()}")
    }
}
```

### Extract one entry without scanning the whole archive

`ZipInputStream` walks entries front-to-back. When you only need a specific entry
from a large archive — e.g. read the database now, defer the media — use `ZipFile`,
which reads the central directory and seeks straight to the entry you ask for.

```kotlin
import no.synth.kmpzip.io.fileSeekableSource

// File-backed: only the central directory and the entry you read are touched —
// the archive is never fully loaded into memory.
ZipFile(fileSeekableSource("/path/to/backup.zip"), password = "secret").use { zip ->
    val db = zip.getEntry("diary.sqlite") ?: error("missing db")
    val bytes = zip.getInputStream(db).use { it.readBytes() }
    // ...import bytes now; extract media entries later, in any order.
}
```

In a browser (js or wasmJs) there is no synchronous random file access — back `ZipFile`
with `ByteArraySeekableSource(bytes)` (or just `ZipFile(bytes)`) instead.

### Create a ZIP into a ByteArray

```kotlin
val buf = ByteArrayOutputStream()
ZipOutputStream(buf).use { zos ->
    zos.putNextEntry(ZipEntry("hello.txt"))
    zos.write("Hello, world!".encodeToByteArray())
    zos.closeEntry()
}
val zipBytes = buf.toByteArray()
```

### Read an AES-encrypted ZIP

```kotlin
ZipInputStream(zipBytes, password = "secret").use { zis ->
    while (true) {
        val entry = zis.nextEntry ?: break
        println("${entry.name}: ${zis.readBytes().decodeToString()}")
    }
}
```

### Create an AES-encrypted ZIP

```kotlin
val buf = ByteArrayOutputStream()
ZipOutputStream(buf, password = "secret").use { zos ->
    zos.putNextEntry(ZipEntry("hello.txt"))
    zos.write("Hello, encrypted world!".encodeToByteArray())
    zos.closeEntry()
}
val encryptedZipBytes = buf.toByteArray()
```

By default, entries are encrypted with AES-256 and DEFLATED compression. You can choose a different strength:

```kotlin
ZipOutputStream(buf, password = "secret", aesStrength = AesStrength.AES_128)
```

### Create a legacy-encrypted ZIP (ZipCrypto)

For maximum compatibility with older tools (macOS Finder, Windows Explorer, `unzip`):

```kotlin
val buf = ByteArrayOutputStream()
ZipOutputStream(buf, password = "secret", encryption = ZipEncryption.LEGACY).use { zos ->
    zos.putNextEntry(ZipEntry("hello.txt"))
    zos.write("Hello, legacy encrypted!".encodeToByteArray())
    zos.closeEntry()
}
```

Reading works the same regardless of encryption method — `ZipInputStream` auto-detects AES vs legacy.

### Standalone crypto primitives

The `Crypto` object provides cross-platform cryptographic primitives that can be used independently of ZIP:

```kotlin
import no.synth.kmpzip.crypto.Crypto

// PBKDF2 key derivation
val salt = Crypto.randomBytes(16)
val key = Crypto.pbkdf2(
    password = "secret".encodeToByteArray(),
    salt = salt,
    iterations = 100_000,
    keyLengthBytes = 32,
)

// HMAC-SHA1
val mac = Crypto.hmacSha1(key, data = "message".encodeToByteArray())

// CRC-32 checksum
val checksum = Crypto.crc32("Hello".encodeToByteArray())

// Secure random
val nonce = Crypto.randomBytes(12)
```

### GZIP compress and decompress

```kotlin
// Compress
val buf = ByteArrayOutputStream()
GzipOutputStream(buf).use { gzos ->
    gzos.write("Hello, world!".encodeToByteArray())
}
val gzipped = buf.toByteArray()

// Decompress
val text = GzipInputStream(gzipped).use { gzis ->
    gzis.readBytes().decodeToString()
}
```

### zlib and raw DEFLATE

```kotlin
// Compress as zlib (the default); pass DeflateFormat.RAW for bare DEFLATE data
val buf = ByteArrayOutputStream()
DeflateOutputStream(buf, level = 9).use { dos ->
    dos.write("Hello, world!".encodeToByteArray())
}
val compressed = buf.toByteArray()

// Decompress
val text = InflateInputStream(compressed).use { iis ->
    iis.readBytes().decodeToString()
}
```

### Verify a streamed ZIP

`ZipInputStream` streams without seeking, so by default it never reads the central directory. To catch dropped or damaged entries anyway, verify the central directory and read every entry (reading checks each entry's CRC-32 or AES auth code):

```kotlin
ZipInputStream(zipBytes, verifyCentralDirectory = true).use { zis ->
    while (true) {
        val entry = zis.nextEntry ?: break // throws ZipFormatException on a mismatch
        zis.readBytes()
    }
}
```

For seekable input, `ZipFile` reads the central directory directly.

### kmp-zlib: Deflater and Inflater

`no.synth:kmp-zlib` also works on its own, on every target. `Deflater` and `Inflater` work on byte array slices and report how much they consumed and produced. Use one instance per stream; they are not thread-safe.

```kotlin
import no.synth.kmpzlib.Deflater
import no.synth.kmpzlib.Inflater
import no.synth.kmpzlib.ZlibFormat

val deflater = Deflater(level = 6, format = ZlibFormat.GZIP)
val buf = ByteArray(16 * 1024)
var off = 0
do {
    // With finish = true, pass all input not yet consumed: a finishing deflater treats
    // what it is given as the last input. Keep calling until the stream ends.
    val r = deflater.deflate(data, off, data.size - off, buf, 0, buf.size, finish = true)
    off += r.bytesConsumed
    out.write(buf, 0, r.bytesProduced)
} while (!r.streamEnd)

val inflater = Inflater(ZlibFormat.GZIP)
// inflate(...) likewise, until streamEnd; it throws ZlibDataException on corrupt data.
```

`Crc32` computes CRC-32 like `java.util.zip.CRC32`. On the JVM, mind the imports: `Deflater` and `Inflater` share their names with `java.util.zip`.

### kotlinx-io: read/write ZIPs via Source/Sink

```kotlin
import kotlinx.io.Buffer
import no.synth.kmpzip.kotlinx.ZipInputStream
import no.synth.kmpzip.kotlinx.ZipOutputStream

val buffer = Buffer()

// Write
ZipOutputStream(buffer).use { zos ->
    zos.putNextEntry(ZipEntry("hello.txt"))
    zos.write("Hello from kotlinx-io!".encodeToByteArray())
    zos.closeEntry()
}

// Read
ZipInputStream(buffer).use { zis ->
    val entry = zis.nextEntry ?: error("Expected entry")
    println("${entry.name}: ${zis.readBytes().decodeToString()}")
}
```

### OkIO: read/write ZIPs via BufferedSource/BufferedSink

```kotlin
import okio.Buffer
import no.synth.kmpzip.okio.ZipInputStream
import no.synth.kmpzip.okio.ZipOutputStream

val buffer = Buffer()

// Write
ZipOutputStream(buffer).use { zos ->
    zos.putNextEntry(ZipEntry("hello.txt"))
    zos.write("Hello from OkIO!".encodeToByteArray())
    zos.closeEntry()
}

// Read
ZipInputStream(buffer).use { zis ->
    val entry = zis.nextEntry ?: error("Expected entry")
    println("${entry.name}: ${zis.readBytes().decodeToString()}")
}
```

### Stream data from a ZIP entry via Source

The `InputStream.asSource()` adapter lets you read a ZIP entry through a `Source`, which is useful
for streaming deserialization (e.g. kotlinx-serialization's `decodeFromBufferedSource`).

**OkIO:**

```kotlin
import okio.buffer
import no.synth.kmpzip.okio.ZipInputStream
import no.synth.kmpzip.okio.asSource

ZipInputStream(source).use { zis ->
    val entry = zis.nextEntry
    if (entry != null) {
        val entrySource = zis.asSource().buffer()
        // Stream directly from the ZIP entry — e.g. Json.decodeFromBufferedSource(serializer, entrySource)
        println("${entry.name}: ${entrySource.readUtf8()}")
    }
}
```

**kotlinx-io:**

```kotlin
import kotlinx.io.buffered
import kotlinx.io.readString
import no.synth.kmpzip.kotlinx.ZipInputStream
import no.synth.kmpzip.kotlinx.asSource

ZipInputStream(source).use { zis ->
    val entry = zis.nextEntry
    if (entry != null) {
        val entrySource = zis.asSource().buffered()
        // Stream directly from the ZIP entry — e.g. Json.decodeFromBufferedSource(serializer, entrySource)
        println("${entry.name}: ${entrySource.readString()}")
    }
}
```

### Stream data directly into a ZIP entry via Sink

The `OutputStream.asSink()` adapter lets you write into
a ZIP entry through a `Sink`, which is useful for streaming serialization (e.g. kotlinx-serialization's
`encodeToSink`).

**OkIO:**

```kotlin
import okio.buffer
import no.synth.kmpzip.okio.ZipOutputStream
import no.synth.kmpzip.okio.asSink

ZipOutputStream(sink).use { zos ->
    zos.putNextEntry(ZipEntry("data.json"))
    val entrySink = zos.asSink().buffer()
    // Stream directly into the ZIP entry — e.g. Json.encodeToSink(serializer, value, entrySink)
    entrySink.writeUtf8("""{"hello": "world"}""")
    entrySink.flush()
    zos.closeEntry()
}
```

**kotlinx-io:**

```kotlin
import kotlinx.io.buffered
import kotlinx.io.writeString
import no.synth.kmpzip.kotlinx.ZipOutputStream
import no.synth.kmpzip.kotlinx.asSink

ZipOutputStream(sink).use { zos ->
    zos.putNextEntry(ZipEntry("data.json"))
    val entrySink = zos.asSink().buffered()
    // Stream directly into the ZIP entry — e.g. Json.encodeToSink(serializer, value, entrySink)
    entrySink.writeString("""{"hello": "world"}""")
    entrySink.flush()
    zos.closeEntry()
}
```

### Suspend filesystem helpers

Both `kmp-zip-okio` and `kmp-zip-kotlinx` ship `suspend` extensions on their respective `FileSystem` types that zip files and directories straight from disk and extract archives back to disk. The helpers run their I/O on a configurable `CoroutineContext` (defaulting to `Dispatchers.IO` on JVM and `Dispatchers.Default` on native) and are cooperatively cancellable at every read/write chunk and entry boundary.

**OkIO:**

```kotlin
import okio.FileSystem
import okio.Path.Companion.toPath
import no.synth.kmpzip.okio.unzipFrom
import no.synth.kmpzip.okio.zipTo

suspend fun example() {
    val fs = FileSystem.SYSTEM
    fs.zipTo(
        target = "out/archive.zip".toPath(),
        sources = listOf("src/main".toPath(), "README.md".toPath()),
        password = "swordfish",  // optional — AES-256 by default
    )
    fs.unzipFrom(
        archive = "out/archive.zip".toPath(),
        target = "extracted".toPath(),
        password = "swordfish",
    )
}
```

**kotlinx-io:**

```kotlin
import kotlinx.io.files.Path
import kotlinx.io.files.SystemFileSystem
import no.synth.kmpzip.kotlinx.unzipFrom
import no.synth.kmpzip.kotlinx.zipTo

suspend fun example() {
    SystemFileSystem.zipTo(
        target = Path("out/archive.zip"),
        sources = listOf(Path("src/main"), Path("README.md")),
    )
    SystemFileSystem.unzipFrom(
        archive = Path("out/archive.zip"),
        target = Path("extracted"),
    )
}
```

Both helpers walk directories recursively, follow symlinks, do not preserve Unix mode bits, and reject extracted entry names that would escape `target` (absolute paths, drive letters, parent traversal, control chars).

The helpers are not provided for the `js` and `wasmJs` targets — a browser has no filesystem, and Node's filesystem is not exposed by these adapter modules. Use the streaming `ByteArray` API there.

## CLI

The `kmp-zip-cli` module provides a command-line tool for ZIP and GZIP operations, powered by the core library.

### Installing

`kmpzip` is [available through Homebrew](https://github.com/henrik242/homebrew-brew) on macOS and Linux:

```sh
brew install henrik242/brew/kmpzip
```

Prebuilt binaries for macOS, Linux, and Windows are also attached to each [GitHub release](https://github.com/henrik242/kmp-zip/releases).

Alternatively, build a native binary from source:

```sh
./gradlew :kmp-zip-cli:linkReleaseExecutableMacosArm64   # or LinuxX64, LinuxArm64, MingwX64
kmp-zip-cli/build/bin/macosArm64/releaseExecutable/kmpzip-macos-arm64 <command> [options] [args]
```

Hosts without a native target can run the CLI on the JVM: `./gradlew :kmp-zip-cli:jvmRun --args="list archive.zip"`.

### Running

```sh
kmpzip <command> [options] [args]
```

**Password encoding:** the `-p` argument is encoded as UTF-8. ASCII passwords interoperate with all common ZIP tools. Non-ASCII passwords work between kmp-zip's own implementations (JVM, native, library API), but may not match `unzip` / Info-ZIP, which use the system locale / CP437.

**Linux binary portability:** the `linuxX64` / `linuxArm64` builds dynamically link the host's glibc. They run on common distros (Debian, Ubuntu, RHEL/Alma/Rocky) and on `gcr.io/distroless/cc-debian12`, but not on Alpine / musl or `gcr.io/distroless/static`. zlib is statically linked, so there's no `libz.so.1` runtime dependency.

### Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `list <file.zip>` | `l` | List ZIP contents (method, size, compressed size, name) |
| `unzip <file.zip> [-d dir] [-p password]` | `x` | Extract ZIP contents to a directory |
| `zip <file.zip> [-p password] [--legacy] <files..>` | `c` | Create ZIP from files and directories (recursive) |
| `gzip <file>` | `z` | GZIP compress a file (creates `<file>.gz`) |
| `gunzip <file.gz>` | `u` | GZIP decompress a file |
| `help` | `-h`, `--help` | Show usage information |

### Examples

```sh
# List contents of a ZIP file
kmpzip list archive.zip

# Extract to a specific directory
kmpzip unzip archive.zip -d output/

# Create a ZIP from files and directories
kmpzip zip archive.zip file.txt src/

# Create an AES-encrypted ZIP (default)
kmpzip zip secret.zip -p mypassword file.txt

# Create a legacy ZipCrypto-encrypted ZIP (compatible with macOS Finder, Windows Explorer)
kmpzip zip compat.zip -p mypassword --legacy file.txt

# Extract an encrypted ZIP (auto-detects AES or legacy)
kmpzip unzip secret.zip -p mypassword -d output/

# GZIP compress / decompress
kmpzip gzip largefile.txt
kmpzip gunzip largefile.txt.gz
```

## Building

Requires JDK 21 and Xcode (for iOS targets). The Java 8 baseline comes from compiler flags rather than a toolchain pin, so no JDK 8 install is needed.

```sh
./gradlew build                      # Full build
./gradlew jvmTest                    # JVM tests
./gradlew iosSimulatorArm64Test      # iOS simulator tests
```

To run the JVM tests on a real JDK 8 (it must already be installed):

```sh
./gradlew jvmTest -Ptest.jvm=8
./gradlew publishToMavenLocal && scripts/check-java8-artifacts.sh
./gradlew -p scripts/java8-consumer run -PkmpzipVersion=2.1.0
```

The kmp-zlib throughput benchmark is skipped unless `-Pkmpzlib.bench` is set. It prints MB/s to stdout and always reruns. Any kmp-zlib test task works, e.g. on js, wasmJs or native:

```sh
./gradlew :kmp-zlib:jvmTest -Pkmpzlib.bench
./gradlew :kmp-zlib:jsNodeTest -Pkmpzlib.bench
./gradlew :kmp-zlib:wasmJsNodeTest -Pkmpzlib.bench
./gradlew :kmp-zlib:linuxX64Test -Pkmpzlib.bench
```

## Publishing

Tagging a release triggers the GitHub Actions workflow to publish to Maven Central:

```sh
git tag v2.1.0
git push origin v2.1.0
```

## License

[Mozilla Public License 2.0 (MPL-2.0)](https://opensource.org/license/mpl-2-0)
