# Native glibc host-toolchain reproducibility V1

2026-12-10. A separate Linux x86_64 glibc 2.43 host installation
was built from matched DAIMOS, DAS, KCC, GCC, daimos-tools and SIMH
sources. The original musl host installation was not modified.
Host libc is distinct from the 36-bit target ABI and runtime.

The bootstrap order is daimos-tools --bootstrap (provides SIXMD
validator), DAS, KCC --host-only, PDP-10 GCC, full KCC, DAIMOS
host tools and target libc. Existing build.sh entry points were used,
with a private writable prefix, PDP10_INSTALL_PRIV=never, TMPDIR,
and GCC 14.4 as the legacy GCC host compiler. Other tool Makefiles
may select the system cc. SIMH 7211d5a was built natively using
its STATIC=1 headless SDL2 path for PDP-6 and KA10; both start/quit
smoke tests pass. ELF interpreter checks confirm glibc for native
tools and static ELF linkage for the two simulators.

DAIMOS source 3073b1214d36b6e94494a00d3f56039e3e124c7d,
pdp10-gcc d959effe, das 810ac11, kcc 7ce790f, daimos-tools ec8cf0c,
daimos-testkit 1b35df0. Fresh lowmem disk-root KCORE DXRs match the
original musl-host reference byte for byte:

| Target/compiler | Exclusive end (octal) | SHA256 |
| --- | --- | --- |
| PDP-6 GCC | 026551 | 07c224a10233e804321a1335b6d8134bacc45a104e330190dd3f2e7730a898a0 |
| KA10 GCC | 026571 | 334ff6d0260a04d58eaa483b2aa4b8d0ad1437715564ad06c9e93e47980b75df |
| KA10 KCC | 027062 | ec01ecdc80896840808aa5207a5e7c54619d0d399a173261ad674a25a02f12ff |

PDP-6 libgcc.a SHA256 also matches:
2b04b3b2dd19b46ce6565d5ab870744f664f85793f5e9007eca7258ab9ceda6a.
The primary compiler v326 (12 real compilations), static libgcc v102
and native provider-lock v327 tests pass with the new prefix.
This establishes matched-build reproducibility and focused native
execution, not full OS acceptance, emulator throughput or the strict
8K KCORE size goal. No target-source changes were necessary.
