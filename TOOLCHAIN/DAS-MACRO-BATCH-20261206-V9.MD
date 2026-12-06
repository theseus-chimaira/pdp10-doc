# DAS V9: fused macro preparation and materialization

2026-12-06. Native PDP-6, SIMH/D6FS only. V8 DOVL02 baseline.
No change to the bundle format or loader.

The native layout previously called cold operation 7 to validate
and retain macro invocation arguments, then operation 8 to
materialize the body. Each call evicted and restored layout.
V9 combines them in operation 7; operation 8 is no longer
dispatched. Layout retains name lookup, depth and recursion
checking. Invalid depth/recursion now fails before preparation;
valid argument checking, source serial, label extraction,
materialization, label emission and frame push order retained.
Pointers passed across the child call refer only to resident data,
protected layout tail or parent stack. No additional cache.
Host and legacy reference paths retain their old implementation.

## Size

V8 image 2483, BSS 11201, stack 1024, origin 16:
14724 logical words. V9 same. Window 10400, tail 272.
V8 layout 10120, V9 10063 (-57); V8 cold 10004, V9
10020 (+16). Emit 10379 still limits window; other payloads
unchanged. Bundle 42132 -> 42091 words. No actual RAM
allocation reduction. VM 15360 + U-area 328 = 15688 direct
owned words. Need 388 more logical words for 14336 VM.

## Actual overlay I/O

Private SIMH observer extends the V8 instruction-boundary
observer with operation IDs at the resident cold-call entry.
Both installed images built from exact frozen sources, kernel
maps identical to clean 5ddb81d3 plus packaging changes.
No guest-side counters or added resident storage.

| Metric, six paired workloads | V8 | V9 |
| --- | ---: | ---: |
| Cold calls | 94 | 79 |
| Payload loads | 218 | 188 |
| Seek calls | 200 | 170 |
| Backward seeks | 100 | 85 |
| Backward logical word distance | 4021597 | 3403661 |
| Read calls | 16702 | 14209 |
| Words read | 2086965 | 1781803 |
| User instruction boundaries | 49003827 | 44960372 |

Six observed exits per version. V8 max stack 778, V9 777/1024.
No bad observation, direct peak 15688 in every observed exit.
Both trace suites 13/13, exact DXR/DOBJ outputs. MACROS loads
39 -> 33, words 374368 -> 313341. PACKMIX (each DXR/DOBJ)
loads 69 -> 57, words 676348 -> 554433. SETMIX loads unchanged
31, words 295653 -> 295462. SIMPLE/PUBLIC each five loads,
two initial seeks. All old operation 8 calls disappear, exactly
two fewer payload loads per removed call. Other operation
counts unchanged. This measures file-level I/O and user
instruction boundaries, not physical tape movement or elapsed
speedup.

## Remaining work

IRP next (op 1): 20 calls, iterator substitution (9): 15,
fused macro (7): 15, literal canonicalization (10): 7.
Preparse bounded IRP/IRPC value lists once into scratch records,
consume sequentially in layout, preserving empty values,
quotes, nested delimiters and iteration/source-order behavior.
Then examine substitution and SET/literal paths. First separate
literal fast path experiment conservatively checks for any
possible name-start byte. Idea avoids canonicalization only
when no SET replacement can exist; preserve short output cap
behavior for canonicalizable expressions. Packer rejects emit
10406 vs 10400 (six words over). No gate relaxation or production
merge of this experiment; revisit with compact implementation.
No extra RAM cache and no TSFS/DTFS test.

Initial plain stress parallel probe exceeded 120 s during
concurrent GCC/SIMH activity. Fresh repeat uses 300 s host
probe timeout, with unchanged guest checks. Do not equate
host timeout with a target correctness bug. Old failure retained.

Final plain stress 63/63 PASS, including concurrent jobs and exact
outputs, 8+8+8 combined nesting, reader resumption, iteration,
depth failures and cleanup. Final regular native pair byte-identical
to tested candidate. Host das binary identical to V8.
No new full host or other filesystem tests. No shared prefix
installation, KCORE changes or commits. Concurrent current DSH/GCC
work not included in the clean-kernel qualification.

## Evidence

/home/theseus/tmp/das-batch-20261206-v1.FepYhI
io-comparison-v1.tsv, trace-v8 and trace-v9 guest logs/results,
stress-v2/guest-v1/run/results.tsv, stress-v1 timeout evidence,
build-v2.log literal fast path rejection, final-build-v9.log.
Testkit: tests/validation/das-batch-20261206-v1 (observer and
measurement script); reuse das-stream-20261206-v1 guest runners.
SHA256:
das.c: 22419da9e954a7f056d188742a99500f66d7d439b0dc7a582957760d1fb1d7b2
Makefile: fdd8f1a5100a8785a4c17820d3ab7db108ae5bea24c324a96e4be07e1c93b3c8
das.dxr: d7732c6c5d274fcf2e9257125f1f55726edafd39e504ad9271d266577c44f035
DOVL02: 709c7a043e1498896fd91eeca4380872da5592cdd096a3ad547fa681b3172042
