# MM free PI6-only ownership exclusion and DSH regression (v39)

## Correction and invariant

The v38 DSH pipeline diagnosis identified Type 270 DRL while the
other process's mm_free held the global PI gate closed across lookup,
owner/type/pin proof and sorted extent deletion. See
USER/DSH-PIPELINE-MM-PI-20261207-V38.MD. The current kernel source
reproduces the same HALT with a fresh build; the KCORE DXR SHA256
is identical to the older diagnostic fixture.

In mm_pdp6.s, mm_free now saves CONI PI, inhibits only scheduler
PI6 (CONO PI,01002), and restores that enable bit (CONO PI,02002)
only if set on entry. Global PI and the other level masks are
unchanged. The owner/type/pin proof and deletion remain within
one MM transaction. A caller that already masked PI6 or global
PI retains its state. AC1 returns the original exact 0/-4/-5;
AC2 is scratch. The previous transient result-save word is no
longer needed. No new resident words, heap allocation, I/O retry,
or change to root fail-stop. Linear lookup and deletion are
unchanged to isolate the correctness change.

This follows the previously verified v1742 allocation and v1745
relocation PI6-only contract. Source review: Type 136 PI3 moves
data and handles the final count; PI5 disk completion updates the
request and wakes its owner. DCS/GE/CTY wakeup leaves update event
and runqueue state, not the MM extent table. DPY list allocation
and release are ordinary executive calls, not PI7 refresh.
APR/CLK fault and scheduling entry are on PI6; user-fault teardown
is redirected outside PI context. No new MM writer in these
reviewed non-scheduler device paths was identified. The shared
MM exclusion contract must remain valid if a future interrupt
handler acquires MM ownership. Other global PI critical sections
are not changed or qualified here.

## Source-linked and live validation

The new testkit native PDP-6 fixture
tests/validation/daimos-k01-mm-free-pi6-20261207-v39.sh checks eight
scenarios: wrong owner/type, absent base, multiple pins, a pin at
lock entry, middle deletion with two shifted records, nested PI6
mask, and global PI disabled entry. It observes actual CONI PI
bits inside the transaction and after return; the scheduler pin
actor is modeled at the lock/delete edges. Global masking,
missing PI6 exclusion, and unconditional PI6 restore mutants
all return an explicit failing test status. The old v1697 test
entry now invokes this stronger current-source fixture.

Additional source-linked tests pass: v1683 swap free, v1698 pin,
v1699 pinned mutation, v1700 verify, v1742 allocation, v1745
relocation pin race, v1710 current-owner exclusion and repaired
v955 typed MM failure matrix. Full guest v898 TTY pinned release
and v899 PIPE pinned release pass their real MM pin/refusal/retry
oracles. The old v1678 compactor fixture lacked proc_current_slot
and v955 lacked PROC_FINALIZE_PREVM_LH; both link failures also
occur on pre-change source. Both fixture omissions corrected,
both tests pass. The first ten K01 matrix cases then pass; the
v1688 rollback source mutation assertion fails on both baseline
and corrected source. Separately v1704 has a stale proc injection
anchor on both. No claim of complete K01 matrix acceptance.

Fresh independent 96K full-profile D6FS image builds used the
installed KCC for control/corrected kernel and user commands;
the GCC control uses private v260 r4 for the kernel and selected
GCC userland (native DAS still its normal KCC build). All boot
repacks use the exact same v37 chained-overlay block DXR/bundle,
current DAS V19 pair, separate writable media and installed SIMH.
The unchanged control passes seven probes then HALTs at 004545.
Corrected KCC 17/17 minimal probes PASS and CLEAN; extended
pipeline/failed-launch suite 16/16 PASS and CLEAN, including
two/three/five/six/eight-stage pipelines, final status, no payload,
sequential RUN, failed launch 127, no leftover zombie, next
pipeline, external TRUE and orderly HALT. Fresh GCC v260 system
boot 17/17 minimal probes PASS and CLEAN, resolving the previously
open boot blocker for this diagnostic profile. No install or
commit, full GCC deployment qualification remains open.

| Build | KCORE image octal | BSS octal | Image words |
|---|---:|---:|---:|
| KCC control | 025270 | 000416 | 10936 |
| KCC corrected | 025267 | 000416 | 10935 |
| GCC v260 corrected | 024776 | 000416 | 10750 |

MM object TEXT 864 -> 863, DATA=1 and BSS=6 unchanged. All measured
successful shell PS samples 14336 logical words; no new high-water
or physical footprint claim. The 12K shell runtime goal is open.

The 115-case legacy DSH conformance sequence on the corrected
KCC kernel reaches 20/115 original probes PASS (plus two runner
probes), then HELP DAS fails by timeout with visibly missing
pieces of terminal output. A new focused testkit probe
probes/daimos-help-das-output-20261207-v39.txt confirms the file
redirection succeeds on both KCC and GCC, with SOURCE FILE present
and SOURCE FORM excluded. Direct GCC DCS output fails the required
SOURCE FILE assertion, then TRUE, PS and orderly HALT pass; manual
postflight D6FS check CLEAN. This is not a new DSH parser failure.
The DCS driver emits DATAO without checking the transmit readiness
advertised by the existing simulator v79/99269d8 contract; SIMH
tmxr_putc_ln return is ignored. The exact first queue-stall event,
disconnected-carrier semantics and lossless bounded flow control
remain to be established. Do not waive terminal-output tests,
shorten the manual, or introduce a simulator-only indefinite wait.

## Provenance

Evidence root HOME/tmp/dsh-mm-pi-v39.bz9lKK, independent control,
fixed and full-gcc260 build trees. KCORE hashes respectively:

    03dfc313f1454ea6a6da5b9601abc62c093cd413a4e4160ab587b9ceb5eeb8e9
    52ae96349b501dcdc32a6697f0305958e9a158f690f0b2a42c1be2527dc34a7b
    2b18bafeb96ca0ccb3681eb8b590bab223f2516ab00b43c6df02c53ae9173683

V37 block DXR SHA256 d1a38527b12317d66a75d3ca143720ec20777825add21dd91829528582c09836.
V37 DSHOVL02 SHA256 52564c27d05d702e6d06289ebf39c66b1bb6620424bace28f5071d69d59f39ba.
GCC v260 cc1 SHA256 05c90a3705e0bdbd63c1807b64fb9b0f06f4f0a4e0733fd4345a03333b971009.
Installed SIMH SHA256 17c73389d9d30ae64baa996fc8c86810f99e7b1cbe72710030e6d5a26a2ac5a3.

Retained HOME/tmp guest runs:

    edcore-dsh-live-v4-kcc-off.Nmb0y3 (control failure)
    edcore-dsh-live-v4-kcc-off.feDMOV (17/17)
    edcore-dsh-live-v4-kcc-off.bks6Fp (16/16)
    edcore-dsh-live-v4-gcc-off.4epZF8 (17/17)
    edcore-dsh-live-v4-kcc-off.QmgC9c (conformance blocked)
    edcore-dsh-live-v4-kcc-off.QoQxPu (HELP file/TTY diagnostic)
    edcore-dsh-live-v4-gcc-off.SJbaYK (HELP file/TTY diagnostic)
    daimos-k01-mm-free-pi6-v39.SzNTUR (native and mutants)
    daimos-k01-native-acceptance-v1715.pROu3S (partial K01 matrix)
