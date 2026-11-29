# GCC v60o: local PUSHJ return addresses

GCC `5819cc1e`; testkit `9026f94c`. Parent v60n.

Local PUSHJ saves processor flags in the left half and the return PC in
RH18. The former RETURN_ADDR_RTX read the full saved word as a C void
pointer, so otherwise identical call sites could compare unequal.
The new target helper reads the same frame slot with the frame alias
set and uses HRLI to replace flags with the established GCC GNU label
pointer selector (POINT 9,pc,35). This costs one instruction per observed
return address, no extra stack words or runtime helper. Frame traversal
and the extended-target return-word path are unchanged. Nonzero depths
still require the corresponding caller frame to exist; arbitrary
optimized frame-chain walking and extended-section PCs are not proven.

Historical pdp10-return-address-depth-v1.c: 10/16 to 16/16 PASS.
Independent C/assembly exact-PC oracle: 0/16 to 16/16 PASS across
PDP-6, KA10, KI10, KS10 at O0/O1/O2/Os. The separately assembled caller
compares the complete pointer against a literal POINT relocation at
exactly the instruction following PUSHJ; tests level zero and level one
with a real dynamic allocation in the intermediate caller.
Run tools/test-gcc-return-pc-local-v60o.py in pdp10-testkit.

Guard comparison: 252 exact cells, before 162 pass, 36 compile_only,
54 run_fail; after 208 pass, 36 compile_only, 8 run_fail. The six
historical failures above and forty additional upstream 20010122-1.c
failures were eliminated. Eight pre-existing nested-function failures
unchanged. No added failures.

The first independent oracle experiment exposed file-scope asm text
loss and DAS rejection of #APP. The next experiment with GNU labels
exposed undefined local branch labels after abort. Neither was used
for acceptance; reproducers are preserved in evidence as
 gcc-file-scope-asm-v60p.c and gcc-label-after-abort-v60p.c.
These are separate unresolved toolchain defects, not changes to the
return-PC contract.

Evidence: $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h,
return-depth-guards-{before,stage}-v60o, return-pc-oracle-*-v60o.log,
return-depth-installed-v60o. Install via install-v60o/local.tar.gz
SHA256 8ec0cc2e4086517272469f59f42f6e0510d9f2d8a8d0f62b7f5001d20a41759a.
Installed cc1 SHA256 114eb7a3fe30e3fbe0749001ebac4ef56071d55901845bd68e8f8ca097dc5956.
No DAIMOS changes or full-matrix sweep claimed.
