# P10SUPER pair admission and Policy reuse V291

P10SUPER is a host DOBJ analyzer. It reports candidate rewrites,
not verified transformations or optimized objects. The user approves
reuse of existing Policy for the future optimizer.

## Admission correction

The existing CAI-zero/JRST, ADDI/SUBI-one/JUMP and ADDI/SUBI-one/JRST
report paths checked named and local relocation entries into word two,
but missed preceding skip instructions. Indexed destinations can also
observe the modified AC at a different point in execution; indirect
conditional destinations can introduce EA accesses on a formerly
untaken path. The old analyzer reports such cases. V291 shares a
single pair admission function using existing CFG skip predicates and
entry checks, rejects preceding I/O conservatively, LH relocations
on either word, first-word RH relocation and target I/X fields.
The direct target restriction follows the existing GCC LABEL_REF
AOJA/SOJA context, rather than assuming generic effective addresses.
This is a narrower candidate domain, not a complete legality proof.

## Policy references and regression

Reuse GCC control guard V128, control domains V210 and control/stack
V245. V245 qualifies bounded printer/EA/selected flag contexts and
explicitly does not prove transformation reachability or flag liveness.
Full equivalence, arbitrary entry exclusions and source mapping remain
required before emitting rewritten ASM. Do not invent a separate
machine oracle. No new verifier has been implemented.

Ordinary DAS assembles a fixture with three direct positives and seven
negative sites. New analyzer reports exactly offsets 0,2,4 (octal);
old reports nine sites, six extra. --peephole-only matches the full
fixture report and avoids the expensive global planning phase. Exact
V287 object set reports three possible one-word shortenings in 0.07s
on the host (including one existing assembly object). This is not a
linked or runtime RAM result. No installation or application changes.

Tools branch experiment/p10super-v291-pair-policy-20261210-v1,
commit c44c2f6a224f2dc2e635a2869d4f569b0768d7aa; testkit ba06ee4,
tests/experiments/daimos-p10super-pair-policy-20261210-v291.sh.
Evidence HOME/tmp/p10super-policy-20261210-v291.Q60WMg.
