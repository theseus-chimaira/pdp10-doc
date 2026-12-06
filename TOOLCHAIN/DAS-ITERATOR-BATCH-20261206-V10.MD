# DAS V10 prepared iterator values

2026-12-06. Native PDP-6, SIMH/D6FS. Based on V9. The cold
iterator spec routine parses the bounded list directly in the
parent work buffer, emits contiguous existing repetition records,
and returns exclusive start/end offsets. Layout validates each
record header and advances by its encoded length. The existing
IRP/IRPC list parsers are retained; host behavior unchanged.
Remove per-value/end child transitions and three full-width
parser-state fields per frame. Offsets remain full width.
Invalid lists may be detected earlier; controlled cleanup
retained. No resident list cache. First experiment copied and
reread a raw list; final implementation parses directly.

Image 2483, BSS 11126 (75 fewer), stack 1024, origin 16:
14649 logical. Rounded VM 15360, U-area 328, direct peak 15688.
313 logical words to next allocation boundary. Layout 10015,
cold 10001, emit 10379, window 10400, protected tail 272.
DOVL02 42024 words. No rounded RAM reduction yet.
V10 high-water 775/1024 across six observed exits, bad=0.

Six paired workloads V9 -> V10: cold 79 -> 59, loads 188 -> 148,
seeks 170 -> 130, backward 85 -> 65, read calls 14209 -> 11009,
words 1781803 -> 1376078, instruction boundaries 44960372 ->
39560561. All other cold operation counts unchanged. Actual
SIMH file-level measurements, not elapsed time or tape motion.

V10 trace 13/13, maximum-depth/parallel stress 63/63,
new iterator edge tests 11/11; V9 edge also 11/11. Empty fields,
trailing commas, quotes, nested delimiters, bracket literals,
IRPC whitespace and nested same-name iterators compared to
manually expanded source assembled with fresh matched host tools.
Three invalid lists and cleanup checks pass. Final native pair
byte-identical to candidate. No TSFS/DTFS test, kernel changes,
shared-prefix install or commit. Stable clean DAIMOS plus prior
packaging; concurrent GCC/DSH work not qualified. Stack reduction
is separate from V10 qualification.

Evidence: /home/theseus/tmp/das-iter-batch-20261206-v1.dR4I04
io-comparison-v1.tsv, trace-v10, stress-v1, edge-v9, edge-v10,
final-build-v10.log, final-native-v10. Testkit:
tests/validation/das-iter-batch-20261206-v1.
SHA256:
das.c: ffc95552538cda4c6e1fbd4a3d81980a2b346b37a897db7e448f3fd0bd5e4a26
Makefile: 3a35ee8f07b33d2a272159f311aa0a6c7f14504495db2696f4dd55506a588bd7
das.dxr: b4200e9c630efe10f58bcc5bad7fa9bd481658fdfdb89bc77527deb8c2bac232
DOVL02: 0cc8a02304c7e0d6abfbaae0ed755f10cbb9c4df5c57c7a4b74ccbb4b5ffe386
