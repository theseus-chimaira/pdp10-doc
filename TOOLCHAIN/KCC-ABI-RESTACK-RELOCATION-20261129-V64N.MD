# Native KCC v64n: fixed ABI argument stack maps in KOPT

Compiler d8c0b2c, parent 93261d7. DAIMOS-testkit fa398d2.

KGEN shares the argument word-map calculation between callee entry
and outgoing compatibility calls. A 36-bit map contains four 9-bit
fields for AC1 through AC4. Zero means no register word; a nonzero
field is its top-down stack index plus one. KGEN retains type
classification, argument evaluation, allocation, and stackoffset.
KOPT expands incoming stack insertion and outgoing compaction;
the integrated compiler uses the same fixed emitter.

The entry path preserves the return PC in AC6 and uses volatile
AC7 for overlapping stack moves. The outgoing path loads all ABI
argument registers before compaction and uses volatile AC6 for
stack-only words, which cannot alias the argument registers or
hidden result pointer. The previous 256-entry generator array
is removed. The existing 256-word outgoing compatibility limit
is retained. KPCODED version 17 rejects prior versions; KIR6 and
KPT are unchanged.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64m | v64n | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34931 | 34952 | +21 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 68447 | 68235 | -212 |
| KOPT | 29904 | 30144 | +240 |
| Total distinct images | 194203 | 194252 | +49 |

KGEN needs 6795 further words removed to reach the hard 61440-word
limit, or 10891 to reach the preferred 57344-word limit. KPARSE has
519 words of hard-limit headroom; KOPT has 31296 words. The total
static footprint grows by 49 words, accepted here to reduce the
largest phase and remove generator working storage. Peak physical
RAM and compiler execution speed remain unmeasured.

All native links, 80 integrated/split compiler comparisons,
32 PDP-6 guest runs, ten malformed-map rejections, and both
directions of KPCODE version rejection passed. The focused ABI
fixture also passed on KA10 and KI10 using the integrated hosted
compiler. Coverage includes holes after stack-only aggregates,
split pairs, hidden result pointers, variadic and old-style
arguments, and packed aggregate calls.

Evidence HOME/tmp/kcc-abi-v64n.ttPUQk (native.log, phase.log,
test.log, target-test.log, stage.log, local.tar.gz).
Hosted/guest evidence HOME/tmp/kcc-abi-restack-v64n.p8a73djz
and HOME/tmp/kcc-abi-targets-v64n.GdRHFN.
Archive SHA256:
c079e5f973a126aba7af4dd0a23e7a826c15a527b0f706314aa023e2d5a4de0b.
Installed into PDP10_PREFIX; all five installed DXRs matched
the staged files and passed dxrcheck. Rollback archive:
HOME/tmp/kcc-bootstrap-before-v64n.x4Ch5l/local.tar.gz.
Full native compiler execution under DAIMOS remains unverified.

Remaining ABI work includes the parallel-copy tail of
gccabi_direct_reg_args, with care for deferred-memory tail calls.
Static initializer interpretation remains the next larger
candidate; the generator's shared layout and literal state
must be preserved, without copying the complete typed tree.
