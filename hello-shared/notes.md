# Notes

- Host: Ubuntu 24.04 x86_64
- Cross compiler prefix: `aarch64-linux-gnu-` for the GNU toolchain, or `aarch64-linux-` for the Bootlin toolchain
- Build command: `make CROSS_COMPILE=aarch64-linux-gnu-`
- Runtime-loader choice: `-Wl,-rpath,'$ORIGIN'` embeds a search path relative to the directory containing `hello`. The loader can therefore find `libmessage.so` alongside the executable after both are copied to the target, without an absolute host path. `readelf -d hello` showed `RPATH` as `$ORIGIN`.
- `readelf -d hello | grep NEEDED` showed dependencies on `libmessage.so` and `libc.so.6`.
- The ARM64 executable was not run: no suitable hardware was available, and QEMU was not used.
