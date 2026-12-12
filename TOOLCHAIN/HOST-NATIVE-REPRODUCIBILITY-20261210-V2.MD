# Native host toolchain reproducibility V2

2026-12-10: Linux x86_64 glibc 2.43 and Android AArch64 Bionic
installations built from the same 14-repository committed snapshot.
The host C compiler is GCC 14.4 on Linux and clang 21.1.8 on Android.
The core toolchain includes DAS, KCC, PDP-10 GCC, DAIMOS host tools
and target libc. GCC source c22505ee794f2bd919755fc9df0aa6b3a03f2154,
KCC 7ce790fa2d533131d7a2d0119a2fcdd6172567ca, DAS 810ac11,
daimos-tools ec8cf0c, DAIMOS 3073b1214d36b6e94494a00d3f56039e3e124c7d,
SIMS 7211d5a, daimos-testkit e2e6e53523845e399180114e575fa962ce7a6487.

Use the repository build.sh entry points, with daimos-tools --bootstrap
before DAS, KCC --host-only before GCC, and full KCC and DAIMOS after
GCC. Set TMPDIR to HOME/tmp if needed, PDP10_PREFIX to a dedicated
writable prefix, PDP10_INSTALL_PRIV=never, and the intended host
compiler and job count. Explicitly set PREFIX=PDP10_PREFIX for GCC:
Termux's inherited PREFIX otherwise selects its system directory.
The first incorrect-prefix Android invocation was stopped before
publishing, and the corrected native compiler installation passed.
The host loader is /lib64/ld-linux-x86-64.so.2 on Linux and
/system/bin/linker64 on Android. No Android glibc container is needed.

SIMH PDP-6, KA10, KI10, KL10, KS10 and six IBM 7000-series targets
were rebuilt and installed on each host. Linux uses native static
headless SDL2; Android uses native Termux libraries. All eleven Android
internal register checks passed. The original PDP-6 emulator, KLH10,
KX10, TS10, PDP10-JS and source snapshot installations passed on both.
On Android the KLH10 default link lacked libandroid-shmem; building
all three configurations with LIBS=-landroid-shmem and
NETLIBS='-lpcap -landroid-shmem' resolved the documented dependency.
Both installed prefixes contain 106 bin entries. PDP-6 and KA10
SIMH startup/quit checks passed on both hosts.

## Reproducible target outputs

| Target/compiler | Exclusive end (octal) | SHA256 on both hosts |
| --- | --- | --- |
| PDP-6 GCC | 026551 | 07c224a10233e804321a1335b6d8134bacc45a104e330190dd3f2e7730a898a0 |
| KA10 GCC | 026571 | 334ff6d0260a04d58eaa483b2aa4b8d0ad1437715564ad06c9e93e47980b75df |
| KA10 KCC | 027062 | ec01ecdc80896840808aa5207a5e7c54619d0d399a173261ad674a25a02f12ff |

PDP-6 libgcc.a SHA256 is identical to V1 on both hosts:
2b04b3b2dd19b46ce6565d5ab870744f664f85793f5e9007eca7258ab9ceda6a.
Primary compiler v326 (12 real compilations), static libgcc v102,
and native provider-lock v327 passed on both hosts.
These are reproducible links and focused regressions, not full OS
acceptance. All three KCORE images still exceed the strict 8K gate.

## Distributed test execution

The DAIMOS host dispatcher uses one active job per selected worker,
separate temporary build directories, and existing make and testkit
entry points. Three offline scheduler tests pass. A five-job two-host
dispatch (two PDP-6 links, KA10 GCC and KCC links, compiler selection)
passed, including byte-identical PDP-6 images. A parallel provider-lock
native emulator regression passed on both hosts. Separate Android
KA10 links, compiler selection and static-libgcc dispatch also passed.
The first test was concurrent with Android's simulator build; timings
do not establish comparative throughput. Candidate deployment and
full guest regression coverage are not qualified by these tests.
