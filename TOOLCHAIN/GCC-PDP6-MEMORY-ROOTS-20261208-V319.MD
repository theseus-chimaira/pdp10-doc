# GCC PDP-6 scalar memory and byte transfers v319

Continue original v300 coverage on unchanged private v301.
Codes 4/5/12/99/100/115/253/428/430/431/432: four base/PDP-6
native71/raw72 profiles, 332 accepted printer cases, no rejects.
Use direct symbols, scalar flags where required, volatile and
nonvolatile operands, masked narrow result checks, register
and immediate word copies, adjacent memory checks, and explicit
scratch clobber for memory-to-memory byte transfers.

158 positive and 22 intended negative guest groups pass both
models, 360 outcomes including 2212 positive checks and 44
negative outcomes. Eight additional groups fail both models.
Code100 (*move_dpb2) expresses an eight-bit field at position
zero and a source masked by 255, but emits MOVE followed by
DPB with POINT 9. Both aliased and disjoint source/destination
memory show wrong results. The printer delegates to a byte
store helper whose default width is nine. Record exact failure
artifacts and correct this only in the combined repair phase.

Natural C reproducer:
    struct record { unsigned field : 8; unsigned tail : 28; };
    void copy_field(struct record *d, const unsigned *s)
    {
        d->field = *s & 255U;
    }

Both ABIs select *move_dpb2 at O2/Os. Link the actual emitted
objects and execute a separate word-level assembly oracle.
Both O0 cells pass; all four O2/Os cells fail at the nonvolatile
copy (exit=1, fail_id=2) on both models. The volatile copy
control precedes the failing call and passes, emitting POINT 8.
Check the low 28 surrounding bits and neighboring word.
Thus natural reachability and a wrong result are established:
four passing and eight failing natural model runs.

24 conservative default length overestimates for code430;
no underestimates. Ten additional bounded PASS roots; code100
failed. Dynamic ledger: 82 PASS, five failed/suspect, 34 pending.
No general metadata, indexed addressing or timing closure.

A duplicate report key in the natural-test harness was corrected.
Remove 45 obsolete pilot/retry files after matching actual
compiled object identities. Two manual tests registered;
ownership audit still reports 36 issues across 18 scripts.
User explicitly requires the remaining 34 roots to be tested
before target/ownership repair. No target repair, installation,
commit or KA10 work in this block.

Manifest PDP6-GCC-MEMORY-ROOTS-20261208-V319.json.
SHA256 135647b6f4c0f2046ec9fa75bbb186094079457f541f26a18f2081bacd2df2a8.
source_complete=false, deployment_ready=false.
