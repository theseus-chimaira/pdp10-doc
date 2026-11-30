# KCC v65k: initialized producer slot finalization

KCC d99dd7e; PDP10-testkit 8f56597c; parent 3f9e768 (v65j).

## Ring lifetime and ownership

Previously both normal drains and overflow called realcode with
mincode already incremented. The late foldtrna could then search
backward outside the live ring. Overflow also published maxcode
before initializing the new slot, allowing successor searches to
see an old instruction. These are allocator-ring lifetime bugs, not
KPCODE encoding issues.

The shared producer finalization step emit_first_v65k now invokes
foldtrna before consuming the oldest initialized slot. The assembly
writer and KPCODE serializer no longer invoke that ring-dependent
function. Overflow drains before publishing a new slot and stops
at the end of the initialized range. The existing prvskip state
tracks emitted non-NOP instructions across holes and partial drains;
an emitted previous pointer is cleared. foldtrna rejects an incoming
skipped TRNA, including when its predecessor has already been emitted.
No additional persistent data or PCODE fields. The native producer
ring remains 64 slots; the 16-slot variant is only a focused test.

## Validation

The registered test-kcc-finalizer-v65k.py uses the real KGEN ring,
optimizer and serializer. Four cases each pass at MAXCODE=64 and
16: wrapped live range with stale predecessor, incoming skip flag,
overflow with a stale uninitialized successor, and NOP-hole skip
preservation. The v65j baseline fails the first wrapping control.
The 82-case integrated/split-phase suite passes. All 32 executed
v65i address regressions pass. The 392 policy guard outcomes remain
132 pass/260 policy_fail, with identical failing keys/status.
Historical failures remain 440; no full historical replay was done.

## Native static footprint and installation

Decimal 36-bit words, image plus BSS:

| Phase | Image | BSS | Total | Delta v65j |
| --- | ---: | ---: | ---: | ---: |
| KCC/KCPP | 31820 | 3464 | 35284 | 0 |
| KPARSE | 58222 | 3301 | 61523 | 0 |
| KGEN | 60382 | 1391 | 61773 | +7 |
| KOPT | 24914 | 3785 | 28699 | 0 |

All native images link. Native images are not installed; native
execution and dynamic memory peaks remain unmeasured. The installed
host compiler was replaced using local.tar.gz after the tests passed.
The previous host binary is backed up. Installed SHA256:
a6bef72bd7c54bf74d4e61687f74caabb2e7b8f19220528cd390ff7ffb2090c8.
Archive SHA256:
c712e9ddae79ad5228bc9bce455594cb55298f45430d32e65e225e5cedfc4391.

Evidence: HOME/tmp/kcc-finalizer-v65k.3KBHw0lT/ (host-v65k.log,
focused-v65k.log, baseline-v65k.log, phase-v65k.log, policy-v65k/,
ea-v65k.log, native-v65k/, install-v65k/).

## Remaining work

The output interface no longer mutates the producer ring, but
foldtrna still runs in KGEN. Its successor rewrite, skip-slot
metadata, and possible jump/skip conversions require a separately
verified final-output rule before relocation. Overflow slots still
bypass the explicit-flush late optimizer. Introduce capacity-only
continuations without merging semantic barriers (volatile accesses,
labels, fixed expansions or symbol lifetime boundaries); ensure that
NOP holes never count as physical skip targets. Keep the integrated
and split paths consistent, and do not claim a smaller safe native
ring merely because the focused 16-slot test passes. Liveness and
actual KGEN code removal remain open.
