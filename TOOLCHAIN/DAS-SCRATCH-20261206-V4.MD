# DAS V4: configurable scratch location
2026-12-06

## Completed scope

Experimental single-process native DAS now accepts -T directory,
then exported DAS_SCRATCH, then /SCRATCH. The selected path is
independent of input and output paths; missing, empty, non-directory,
overlong or unwritable locations fail. No implicit fallback or directory
creation. Counted SIXBIT startup environment records are read directly.
A startup-only overlay (stage 6, payload index 5) owns argument parsing,
scratch selection and store initialization. Existing layout/prepare/
emit/finish/cold payload indices remain unchanged.

The filesystem is deliberately not classified. Read-only TSFS can
supply executable, overlays and source; ordinary writable seekable
word files on other media supply scratch and output. User decision:
MEMFS is outside the minimum-RAM target (96K+ profiles); no special
MEMFS admission or accounting policy is added to DAS. The experimental
mount-provider check was discarded, not installed. No KCORE changes.

Scratch stems use D followed by six octal process-slot digits and one
file-kind letter (Y,T,P,R,O,M). Eight characters fit flat DTFS's
eleven-character bound. No private directory is needed. The stored
file kind is an integer rather than a pointer into evictable overlay
text. Live DAS process slots are distinct; a stale existing name is
refused and never intentionally truncated. Native OPEN lacks an
atomic exclusive-create flag: the STAT/OPEN sequence is not an
adversarial race guarantee. Concurrent native jobs and exceptional
cleanup remain to be qualified. Fatal assembler diagnostics now close
owned scratch stores through resident code; fatal loader restoration
failure and all possible output cleanup paths are not yet qualified.

Host DAS supports explicit -T and DAS_SCRATCH with the same precedence.
Configured spills use exclusive mkstemp and anonymous open/unlink
files; named host phase files are created in the configured directory.
The host cross-tool's unconfigured behavior stays unchanged to avoid
requiring /SCRATCH on Unix hosts. The legacy native phase pair is
unchanged and does not accept -T. DAS.SIXMD documents the distinction.

## Build and size

make native-overlay-bundle-v4 PREFIX=$PDP10_PREFIX

The strict 15360-word user-extent packer gate passes. Default window
10512 words. Decimal 36-bit words:

| Component | TEXT |
| --- | ---: |
| Resident stage | 1742 |
| Layout | 10271 |
| Preparation | 1905 |
| Encoding | 10379 |
| Finalization | 8562 |
| Cold | 10004 |
| Setup | 1136 |

All six overlays are TEXT-only; manifest 28 words. Bundle 42285
words, fixed logical window base 006604 octal. Linked image 2472
words, BSS 11484 (including window), reserved stack 1024, origin 16:
14996 logical words, rounded 15360. Compared with V3, linked image
and logical extent shrink by 330 words. Static user allocation plus
known 328-word U-area is 15688, but V4 physical high-water and stack
have not yet been remeasured. V3's measured values remain historical.

## Qualification

Final repository executable/bundle: strict packer/relink and DXR
validation pass. Clean DAIMOS 5ddb81d3 full guest, 13/13 targeted
probes pass: default, option, exported environment, override of invalid
environment by option; four independent exact word-file comparisons;
invalid environment, non-directory, empty option; clean /SCRATCH and
/WORK directory listings. No scratch files or failed output survived
these cases. Earlier same-stage candidate without the mount-provider
check passed all seven native assembly/reference comparisons. Host
configured DXR/DOBJ, precedence and cleanup passed; host fast suite
and SIXMD validation passed. Final native-source host mock passed 34 differential cells (68 byte
comparisons), explicit selection and stale-file preservation. Final
guest tests use the actual final build. A separate instrumented experimental
guest failed at login before DAS execution; it supplies no qualification.
The previous guest runner was edited while one earlier test was still
running, causing an extraneous shell error after its completed probes;
the final targeted runner and results are unaffected.

## Open

Actual TSFS-root with independent writable DTFS, simultaneous native
jobs, maximum nesting/stack, failure cleanup, and V4 physical
high-water and performance remain open. No production installation
or commit. No MEMFS-specific work item. Tests are in daimos-testkit
tests/validation/das-scratch-20261206-v1; the existing overlay guest
runner accepts EXTRA_SCRATCH_CASES=1 and SCRATCH_ONLY=1.

Evidence:
/home/theseus/tmp/das-scratch-20261206-v1.lDBY5X
Final bundle:
/home/theseus/tmp/das-scratch-20261206-v1.lDBY5X/final-native-v4/overlay-v4-10512/bundle-v4.231X1q
Guest results: guest-final-v4/guest-v1/run/results.tsv.
Host fast: host-fast-v4.log.
Final native differential: native-differential-final-v4.log.
Final SHA256:
das.c: 043d492349691aa5dd40bc3118bb1a990a97111250a1df5fb2790d84b28812da
das-overlay-v4.dxr: 442af0cd7aeec0eeeeeb8b65164c11cd4ef46e83ec53d5f828a1532ec1d7c26b
DOVL01: 1cd27dd7f7ec52b18f9e1e73ab19384e26c18e445bc803b5ef9be6eb58817f58
