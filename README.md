# qjs-win7

A Windows 7 build of [QuickJS-ng](https://github.com/quickjs-ng/quickjs)
version 0.18.0, for computers that still run Windows 7.

This is **not a fork** of QuickJS-ng, and it contains no QuickJS source code
of its own. It is just a build of the upstream
[quickjs-ng/quickjs](https://github.com/quickjs-ng/quickjs) release
`v0.18.0`, compiled for Windows 7.

## Why this build exists

The official Windows build of QuickJS-ng needs the Universal CRT, which a
stock Windows 7 does not have, so it will not run there. This build is
compiled with [llvm-mingw](https://github.com/mstorsjo/llvm-mingw) using the
`msvcrt` variant, so the resulting `qjs-win7.exe` links only against
`KERNEL32.dll` and `msvcrt.dll` and runs on a plain Windows 7.

It is used by the
[CloudUploader NVDA add-on](https://github.com/Nadayy/CloudUploader) on
Windows 7: since yt-dlp 2025.11.12, YouTube downloads need an external
JavaScript runtime, and the add-on downloads this file on first use and
passes it to yt-dlp with `--js-runtimes quickjs:<path>`.

## License

QuickJS-ng is MIT licensed. The full license text, including the copyright
notices, is in [LICENSE](LICENSE), and it applies to this build too. The
only requirement is that the copyright notice and the permission notice are
included in all copies — that is what the `LICENSE` file here is for.

## The published binary

`qjs-win7.exe` (1,585,152 bytes), QuickJS-ng 0.18.0:

```
SHA-256: df14d92941b3f613074a19cf588db7d54088bea48e29b03c566de4b4e01f3d5d
```

Verified working on Windows 7. It imports only `KERNEL32.dll` and
`msvcrt.dll` — no Universal CRT, no `api-ms-win-*` DLLs.

## Rebuilding it

The build is reproducible: rebuilding from the commands below produces a
byte-identical `qjs.exe` (same SHA-256), except for the embedded PE
timestamp. Setting `SOURCE_DATE_EPOCH` to the original build time makes
the output byte-identical.

```sh
# 1. Toolchain: llvm-mingw 20261202, msvcrt variant
curl -sL -o llvm-mingw-20261202.tar.xz \
  https://github.com/mstorsjo/llvm-mingw/releases/download/20261202/llvm-mingw-20261202-msvcrt-ubuntu-22.04-x86_64.tar.xz
tar -xJf llvm-mingw-20261202.tar.xz

# 2. Source: quickjs-ng v0.18.0
git clone --depth 1 --branch v0.18.0 \
  https://github.com/quickjs-ng/quickjs.git quickjs-src

# 3. Configure and build (Linux host, cross-compiling for Windows)
TC="$PWD/llvm-mingw-20261202-msvcrt-ubuntu-22.04-x86_64/bin"
cmake -S quickjs-src -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_C_COMPILER="$TC/x86_64-w64-mingw32-clang" \
  -DCMAKE_CXX_COMPILER="$TC/x86_64-w64-mingw32-clang++"
cmake --build build --target qjs_exe

# The binary is build/qjs.exe. Rename it to qjs-win7.exe.
# For a byte-identical rebuild, set SOURCE_DATE_EPOCH=1796360348
# (the original build time) before the cmake --build step.
```

Rebuilt and verified byte-identical on 2026-12-04 with the commands above
(CMake 3.x, llvm-mingw 20261202, clang 23.1.7).
