# KCC v62d: preserve complete target-word arithmetic operands

Date: 2026-11-28. KCC 4ddae8b; testkit bb66978b. Based on v62c (6a2a988).

## Defect

The optimized historical loop-3b.c timed out on all eleven execution
configurations. Its subtraction by INT_MAX/8 is subtraction by
4294967295 on a native 36-bit machine. foldplus() in ccopt.c normalized
the constant into a negative ADD operand, then classified it with
switch ((int) q->Pvalue). On a hosted compiler with 32-bit int, the
negative value was narrowed to positive one. The ADD with memory
writeback was replaced with AOS. The loop therefore incremented rather
than decrementing.

Classify q->Pvalue directly, using the existing INT target-word
representation. No changes to the native arithmetic ABI or instruction
selection for genuine -1, 0, and +1 constants. The optimized loop now
loads the negative full-word constant, executes ADDB and tests with
JUMPG.

A focused audit found only one other explicit Pvalue-to-int cast in
ccopt.c, after a check restricting the value to one through three.
Other narrow casts of instruction metadata and addressing fields
were inspected, but this is not an exhaustive audit of every compiler
integer conversion.

## Verification

- Original loop-3b.c: 11/22 to 22/22. All eleven optimized timeouts
  recovered without changing the historical source or timeout.
- New kcc-word-addb-fold-v62d.c: 11/22 to 22/22. Six full-word
  constants, their returned and stored results, and true unit/zero
  operations. The old optimized assembly selects AOS, MOVE, SOS,
  SOS, MOVE, AOS for the six large operands; the new assembly uses
  ADDB for all six. The genuine unit/zero instructions stay the same
  in every optimized execution profile.
- Runtime replay: 416 cells, 347 pass, 68 run_fail, one timeout.
  Exact failure identities: 80 to 69, only the eleven loop-3b.c cells
  removed. New versioned remaining-runtime manifest in testkit.
- Historical compilation replay: 1042 cells, 892 pass, 84 compile_fail,
  66 run_fail; all 150 failure identities unchanged.

Native PDP-6 ccopt was cross-compiled with the same v62c compiler,
target flags, and unchanged headers. Before and after DOBJ objects
are byte-for-byte identical: text=4404, data=0, bss=0.
No new node storage, native code, or runtime routines.

## Separate open KS10 simulator defect

The remaining optimized KS10 960321-1.c failure uses an ADJBP of a
relocatable byte pointer with the constant part of a large index
already folded into its word address. An independent raw instruction
test, without a compiler or POINT directive, establishes that the
installed KS10 simulator loses high adjustment-count bits.

Starting local pointer (P=27, S=9, word address 01000):
331100001000 octal. A count of +/- 2^18 bytes corresponds to
+/- 2^16 words. Expected positive=331100201000,
negative=331100601000. Both observed results are 331100001000.

The simulator source currently interprets the count using RSIGN and
RMASK (18-bit fields). DEC Processor Reference Manual (June 1982),
pp. 2-89 to 2-90, describes the signed accumulator count:
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/1982_ProcRefMan.pdf
The instruction-only reproducer is preserved at
misc/validation/ks10-adjbp-count-v62d in pdp10-testkit. It is not
registered as a passing matrix test. Fixing the simulator and proving
that the original C test recovers requires separate work, including
verification of local/global pointers, alignment, signs, and count
boundaries. No simulator, assembler, or other compiler code changed.

## Evidence

$HOME/tmp/kcc-word-fold-v62d.zWhYhT

## Paired guard and host-width checks

The same 1894 registered cells (127 source files) were replayed on
baseline and candidate. Baseline: 1756 pass, 54 compile_only,
22 link_fail, 40 policy_fail, 11 run_fail, 11 timeout.
Candidate: 1778 pass, 54 compile_only, 22 link_fail, 40 policy_fail.
Exactly 22 failures removed (11 each original loop and new semantic
fixture), zero new failure identities. An initial guard inventory
included one unregistered standalone fixture; filtered the inventory
to registered sources before both replays. No matrix policy changes.
The separate hosted KCC_HOST_LONG32 build, using long long for INT,
passes the new fixture in all 22 configurations. This exercises the
alternate type selection, not an actual 32-bit host ABI.

## Installation

The tested hosted compiler was installed via install-v62d/local.tar.gz.
The previous binary is preserved as install-v62d/previous-kcc-v62c.
Native phase executables and runtime libraries are unchanged.
No full-matrix sweep, native self-host, peak RAM or timing measurement.
SHA256:
786a8c7bc1e32f222f1dfb96bd32a73124d666b1657af381eb24f8f8b5fc17e0  /home/theseus/cross/bin/kcc
afbd0db9c8fc2bb3b205c012a5283ef83fab3fb9c34c2573f0fb0fed1e3ebc2d  /home/theseus/tmp/kcc-word-fold-v62d.zWhYhT/install-v62d/local.tar.gz
