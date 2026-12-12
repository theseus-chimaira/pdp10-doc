# DSH frozen-language and terminal job-control qualification (v41/v42)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

## V41 baseline after V40 DCS correction

All 115 historical language probes were executed in order, without
fail-fast, on separate private 96K D6FS guests with matched V40 SIMH.
The chained V37 GCC shell is identical in the KCC and GCC v260 system
builds. All 120 total probes (115 language, two minimal input and
TRUE/PS/HALT) pass in each. DCS 27397 TX bytes each, no stalls/drops,
both disks CLEAN. Fresh GCC standard-111 (editor, history, completion)
monolithic shell is 13998 initial words, identical to the V37 reference.
All 127 probes pass, 27746 TX bytes, zero stalls/drops, CLEAN.

The standard-101 default-history-off control passes all 115 language
probes and HALT but fails the inapplicable history recall assertion
(126/127). Manual postflight CLEAN. Two preliminary standard setup
attempts failed before boot (wrong d6block executable name and missing
DSHCOMP in the minimal fixture). Use a full standard build and
explicitly request DSH_ENABLE_HISTORY=1 for the history test.

Both V41 minimal systems pass 18/18 FG helper probes, including 13
additional probes for single and two-stage stopped jobs, raw and cooked
mode restoration, repeated stops, reclamation and shell recovery.
The test uses the existing daimos-dsh-foreground-v1.c KCC-built helper.
Both disks CLEAN, zero DCS stalls/drops.

## V42 defects and correction

Independent real-terminal tests send literal Ctrl-C/Ctrl-Z bytes,
not synthetic process events. V41 passes raw input cancellation and
foreground CAT Ctrl-Z stop on both systems, but subsequent FG consumes
the first character and returns to the shell before completing a line.
A separate control creates stopped CAT and HEAD jobs, then default FG
returns immediately instead of letting HEAD read a line. Both defects
reproduce on both system compilers. The self-stopping helper alone
does not detect them.

The kernel TTY mode change retires the canonical line extent on
switching to RAW. A stopped bulk reader resumes inside its hardware
loop. Previously tty_s6_read_check treated an absent base as ordinary
not-ready state and read the next character without allocating the
required buffer. V42 branches to existing foreground/mode validation
and line allocation if the base is absent, then rejoins the ready
check. Initial successful allocation also goes directly to that check
instead of rereading the base. The canonical input helper re-ensures
a missing line base in the authorized sleepable reader, so a mode
reset during a device-blocked read is also handled. No new line cache,
pin or retained extent. Allocation refusal and noncanonical input
remain errors. Mode changes still discard partial cooked input.

FG now selects COOKED if the job record has no saved foreground mode.
Saved RAW or COOKED modes remain authoritative. Mode is set while DSH
still owns the TTY, before foreground pgrp handoff and CONT. The old
HEAD control inherited shell RAW and its S6REC read was rejected.

## V42 acceptance and RAM

Rebuild 96K system profiles and the chained minimal shell with matched
GCC v260. Verify both overlay windows. All 115 probes pass again:

| System | Shell | Total probes | PS logical VM |
|---|---|---:|---:|
| KCC | chained minimal GCC | 120/120 | 14336 |
| GCC v260 | chained minimal GCC | 120/120 | 14336 |
| GCC v260 | monolithic standard-111 GCC | 127/127 | 15360 |

All three orderly HALTs, D6FS CLEAN, zero DCS stalls/drops; TX counts
identical to V41. Both minimal systems pass all 18 helper probes again.
The real-terminal test on fresh copies of each V42 minimal guest and
the standard-111 guest passes raw Ctrl-C cancel, CAT Ctrl-Z stop,
FG resumed input, foreground Ctrl-C nonzero exit/reclamation, most-
recent default FG with the older CAT retained, and clean HALT. The
strengthened exact recency/cancellation oracle also passes replay
of the two minimal transcripts and fresh standard execution.

KCORE image 025267 -> 025272 (KCC), 024776 -> 025001 (GCC), +3 words
each. TTY object TEXT 167 -> 168, no BSS change. DSH minimal image
022011/BSS 004460 unchanged (12617 initial logical words including
origin and stack); standard initial 13998 unchanged. Chained bundle
byte-identical to V37. No extra permanent allocation or new compiler
defect. PS is not a high-water measurement. The V37 matched 14K peak
remains historical; the 12K and 8K goals are open. Physical Type 630,
multiline contention, separately induced external stop inside blocked
driver, all pressure/DTFS/TSFS cases and broad compiler deployment
remain unqualified. Four job slots and single default BG are covered
by the 115 suite; separate multi-job default BG remains open.

## Testkit and evidence

New testkit files:

    probes/daimos-dsh-fg-tty-20261207-v41.txt
    tests/validation/daimos-dsh-terminal-jobs-20261207-v41.py

The latter consumes a clean EDCORE run's boot.ini, clones its writable
media, uses the supplied private SIMH, captures actual TCP input/output,
and checks guest HALT and disk consistency. Its signal/recency modes
isolate independent failures. No guest register or kernel injection.

Evidence root HOME/tmp/dsh-conformance-v41.QDJhAs. V42 shell hashes:

    DXR      a9628e541f765dc996af9149ae1d06acaec175b59037b1a7257b7f5f7d56755a
    block    49e13060c00b75f99b367025b1c37ca68573504930e1699a2c6cb2964c34ef41
    DSHOVL02 52564c27d05d702e6d06289ebf39c66b1bb6620424bace28f5071d69d59f39ba
    standard cd439379667f8aef4b34d3451e704621d057fa1507ae9fed737dce7725b0bc79

Retained HOME/tmp guest directories:

    edcore-dsh-live-v4-kcc-off.hkYLbW (V41 language)
    edcore-dsh-live-v4-gcc-off.urLbon (V41 language)
    edcore-dsh-live-v4-gcc-on.gmBm0q (V41 standard-101 mismatch)
    edcore-dsh-live-v4-gcc-on.6Uucwa (V41 standard-111)
    edcore-dsh-live-v4-kcc-off.Umylss (V41 FG helper)
    edcore-dsh-live-v4-gcc-off.Of7FTI (V41 FG helper)
    edcore-dsh-live-v4-kcc-off.6Q7qMs (V42 FG helper)
    edcore-dsh-live-v4-gcc-off.bySZVn (V42 FG helper)
    edcore-dsh-live-v4-kcc-off.dZCHUx (V42 language)
    edcore-dsh-live-v4-gcc-off.otenc4 (V42 language)
    edcore-dsh-live-v4-gcc-on.EIsDnl (V42 standard-111)

Independent terminal-kcc-v41/terminal-gcc-v41 and recency-kcc-v41/
recency-gcc-v41 failed copies and successful terminal-kcc-v42,
terminal-gcc-v42 and terminal-standard-v42 reside under the evidence
root. Fixed simulator is the V40 private build. No install or commit.
