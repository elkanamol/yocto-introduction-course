# Homework answers

## 1. Position-independent code

The library object is compiled with `-fPIC`. Position-independent code avoids assumptions about the virtual address at which `libmessage.so` will be loaded. The dynamic loader may place a shared library at a different address in each process, so PIC is required for relocatable shared-library code.

## 2. Architecture-specific compilation

Successful compilation on the x86_64 host does not prove that the program can run on that host. `hello` and `libmessage.so` contain instructions for the target architecture. An x86_64 Linux PC cannot execute AArch64 instructions, even though the source compiles successfully for AArch64.

The build must use an AArch64 cross compiler and produce ARM64 ELF artifacts for Raspberry Pi 4.

## 3. Dynamic linkage

- `hello` has a `DT_NEEDED` entry for `libmessage.so`.
- `print_message` is undefined in `hello` and is defined in `libmessage.so`.
- `message.c` calls `puts`, supplied by `libc.so.6`.
- Runtime lookup uses an `$ORIGIN` RPATH. The executable is linked with `-Wl,-rpath,'$ORIGIN'`, so the loader searches in the directory containing `hello` for `libmessage.so`. This does not use an absolute host path.

Build-time linking and runtime lookup are separate:

- `-L.` tells the linker where to find libraries.
- `-lmessage` selects `libmessage.so`.
- The runtime `RPATH`/`RUNPATH` tells the dynamic loader where to find it after deployment.

### Inspection commands and output

Run these commands from `hello-shared/`. The output below is from the cross-built artifacts.

```text
$ readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

$ readelf --dyn-syms -W hello | grep print_message
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

$ readelf --dyn-syms -W libmessage.so | grep print_message
     8: 00000000000005c0    12 FUNC    GLOBAL DEFAULT   11 print_message

$ readelf --dyn-syms -W libmessage.so | grep -E 'puts|printf'
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)

$ readelf -d libmessage.so | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

$ readelf -d hello | grep -E 'RPATH|RUNPATH'
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

`UND` means the symbol is undefined in that object and must be resolved from another library. Section index `11` shows that `print_message` is defined in `libmessage.so`. The library's `puts` dependency is supplied by `libc.so.6`.
