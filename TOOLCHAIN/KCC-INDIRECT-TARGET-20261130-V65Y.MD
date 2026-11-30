# KCC v65y: stable preserved indirect call target

KCC a8973fc; PDP10-testkit 58c08f5f; parent 0bbdb40.
Branch kcc-repair-20261130-v65s. Shared main and installed
toolchain remain unchanged.

## Implementation

The previous general indirect call path snapshots the function
designator on the stack before argument generation to avoid AC16
scratch clobber (2cda889). Keep that path for complex or volatile
designators, volatile-register targets and effectful arguments.
For a nonvolatile register variable in a reserved call-preserved
AC and side-effect-free arguments, the target remains stable
throughout argument evaluation. Load AC16 at the final call edge;
the existing peephole can fold the load into the indexed PUSHJ.
The optimized original fixture calls through AC10, the unoptimized
fixture loads AC16 immediately before PUSHJ. No KIR8 or KPCODED v27
format change. No new permanent storage.

The original policy required an early MOVE 16,1 and exact use of
AC16; that form is not generally safe around scratch-using
argument expansions. The replacement verifies incoming register
values at the call edge, the function target and all three argument
ACs, and permits only original preserved-register saves before
the call (no additional target or argument snapshots).

## Verification

- Original eight baseline assemblies rejected; eight candidate
  assemblies accepted. Assembled text 155 -> 151 words optimized,
  208 -> 205 unoptimized, one relocation fewer in both modes.
  One temporary stack word removed.
- 44 new semantic executions (original source and companion).
  Companion covers pure byte-pointer arithmetic and stack arguments,
  nested argument calls, volatile and complex function designators.
- 120 wider ABI, pointer and call regressions pass.
- 8 real call-edge positives, 40 rejected mutations and 32
  companion shape checks; 16 actual split-pipeline executions.
- 82 phase identities and declared-oracle audit (464 directives,
  29 additional assertions) pass.
- 392 policy guard cells: 162 pass, 230 fail. Exact eight recoveries,
  no new failure identities; all other 384 assemblies byte-identical.

Manifest:
pdp10-testkit/manifests/PDP10-KCC-INDIRECT-TARGET-REPLAY-20261130-v65y.tsv.
Remaining 230 policy failures across 71 sources (52 optimized,
178 unoptimized), 132 other runtime failures. Total 362 actionable
historical failures; no compile/link/timeout, unsupported 2008
unchanged. No full matrix replay. No other policy relaxed.
Continue wide arithmetic and noopt policy audit before runtime.

## Native footprint and staging

Decimal 36-bit words, same configuration as v65w:

| Phase | Image | BSS | Total | Delta v65w |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31843 | 3464 | 35307 | -8 |
| KPARSE | 58856 | 3301 | 62157 | -16 |
| KGEN | 59275 | 1400 | 60675 | +34 |
| KOPT | 26005 | 3785 | 29790 | -8 |

Total static images +2 words. BSS unchanged. All native images link
and pass DXR validation. Complete native compiler execution and
peak memory unverified. Size reduction remains suspended; the
small KGEN increase is accepted for genuine call-code improvement.

Evidence: $HOME/tmp/kcc-indirect-target-v65y.4e7mnpaB/.
Host package install-v65y/local.tar.gz SHA256:
5928a6e4ae2f9c9d6dbf890008d0776641d6660caee1dd679fabd49081774411.
Compiler SHA256:
4ed2eee5a876bc61122f4520f0f4d219eb95e0a86d4d87ee8194e7b7d93c7bc6.
Installed into isolated prefix-v65y only; shared v65q untouched.
