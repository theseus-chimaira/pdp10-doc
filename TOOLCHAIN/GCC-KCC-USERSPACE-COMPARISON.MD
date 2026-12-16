# GCC/KCC native DAIMOS userspace function comparison

## Scope and reproducibility

This is a diagnostic opportunity inventory, not a new verification
gate, a compiler speed ranking, or an instruction-semantics proof.
The existing DAS label map and testkit DOBJ reader are used.

PDP-6 native71, GCC fa78b6c1 (-std=gnu99 -Os -march=pdp6 -mcpu=pdp6),
KCC 6a5aede (-Pgnu99 -O -x=pdp6 -m=gas), DAS a2658ee.
Both builds contain the same 100 regular DXR targets and standard-101
DSH (editor/completion enabled, history disabled).
DAIMOS base 332e8539 plus the measured pending MAKE, LOGIN, MOUNTALL,
SORT and LOGDRAIN source changes. The userland diff SHA256 is
165223540df444f310b60a97feb0121ca697763d01c0e56dc30b39ed124eb226.
The source snapshot is the one subsequently committed for those changes;
see PROJECT-STATE.MD for the commit.

Exact host compiler identities:
- cc1 5484171745dfb1cc36eb5b6ea714ec0436e85c0bc87abe49c6f6daa3752ffa89
- KCC 3c22dd517919785dada72be6458b3830e05a34fb0cf6db8f88585874e71d89b9

Use the original per-program compiler flags and include paths from
the two build logs. Reassemble the generated assembly with
DAS -F -C -L labels -O object. For diagnostic code/data boundaries
insert only unreferenced local labels in a private copy.
Every one of 466 reassembled objects matches its original bytes.
The diagnostic uses the existing object_data and words readers in
pdp10-testkit/tools/audit-pdp6-gcc-price-forms-v7.py.

Named source labels in TEXT are matched within corresponding
translation-unit variants, normalizing the KCC local dollar prefix.
Named data, compiler-generated local branches and private runtime
helper entries are not classified as C functions. Explicit data
directives in a function span are counted separately from instruction
words. End markers exclude the assembler's generated literal pool.
KCC %PC, %UID, %SIDE and %SIDD are intra-function labels; only
%ADJBPH and %SIDH helper entries are separate runtime code. The
initial incorrect split at internal percent labels was rejected.

There are 236 corresponding generated assembly files per build;
three generated syscall inputs have no independent DOBJ and are
excluded. All 233 actual paired objects were measured, zero failures.
35 byte-identical repeated object pairs are deduplicated, leaving 198
distinct pairs. Functions within different program variants may
still repeat. There are 1020 matched emitted function pairs and two
KCC-only emitted helpers (dsh_append_env_record, dsh_append_record).
No zero-size claim for the other compiler; inlining and conditional
source paths need independent review.

Entry reservation is the maximum explicit net stack displacement
on the straight entry path before a branch, skip, call, return or
unrecognized stack update. Count PUSH and literal ADD SP,[n,,n];
account for an initial POP of the return address. This is a lower
bound, not a complete fixed frame or a measured dynamic high-water
mark. In particular KCC's self-pop argument convention and guarded
entries differ from GCC. No call-chain, dynamic allocation or
callee-stack cost is attributed by this diagnostic.

Shared literal pools, external runtime members, private generated
helpers, inlining and unexecuted code must be considered separately.
Neither a direct body win nor an entry-reservation win proves lower
total RAM or execution time. Measure time and peak stack for the
same real workload with the existing observer before changing GCC.
No arbitrary argument generator, new oracle or acceptance scheme.

Evidence: HOME/tmp/toolchain-deployment.R4SLel0p/userspace/{gcc,kcc}
and function-comparison (compare.py, comparison.log, label maps and
original-identical DOBJ copies).

## Results

All values are 36-bit words unless noted otherwise.

| Metric | GCC smaller | Equal | KCC smaller |
| --- | ---: | ---: | ---: |
| Matched instruction body (1020 pairs) | 937 | 37 | 46 |
| Body plus explicit in-span data | 905 | 38 | 77 |
| Observed straight-entry reservation lower bound | 638 | 295 | 87 |

Matched direct instruction totals: GCC 51827, KCC 65981.
Deduplicated whole-module TEXT totals: GCC 55209, KCC 72641;
TEXT+DATA+BSS totals 93906 and 111312. These sums include multiple
program variants, not a single linked image or simultaneous live RAM.
Only one unique whole module has smaller TEXT+DATA under KCC,
logcompat-LOGD/logstore/logcompat.s (three words). A KCC win in a
function does not imply a smaller module.

## Selected investigation leads

| Function | GCC code | KCC code | GCC entry | KCC entry | Comment |
| --- | ---: | ---: | ---: | ---: | --- |
| make_expand_value | 502 | 489 | 28 | 38 | Code win with larger KCC entry reservation |
| qsort | 214 | 204 | 22 | 10 | KCC emits seven calls to private ADJBP helper |
| make_run_commands | 204 | 194 | 7 | 9 | Trade-off, inspect call setup |
| atoi | 70 | 62 | 0 | 3 | Code win, guarded entry differs |
| util_cmd_wc | 127 | 120 | 89 | 93 | Code win; explicit data differs |
| move_cursor (S6) | 43 | 38 | 4 | 3 | Editor index and frame candidate |
| find_veneer | 25 | 21 | 4 | 2 | KCC one index with IMULI vs GCC multi-induction and four saved ACs |
| next_section_reloc | 42 | 38 | 5 | 4 | Native linker traversal |
| object_loaded | 37 | 33 | 4 | 3 | Native linker traversal |
| dsh_param_assign | 67 | 63 | 31 | 29 | Also inspect literal placement |
| dsh_glob_argv | 83 | 97 | 39 | 31 | Entry reservation vs instruction-body trade-off |
| dsh_exec_simple_node | 56 | 63 | 38 | 31 | KCC relocates return address for parameter homes |
| dsh_expand | 34 | 38 | 14 | 8 | Entry reservation vs instruction-body trade-off |

qsort_swap itself is 14 GCC vs 28 KCC instructions. The two
qsort bodies plus their swap functions are therefore 228 vs 232
before accounting for the shared ADJBP helper and literal pools.
The smaller KCC qsort body is not an end-to-end KCC size win.
GCC emits inline byte-pointer advance sequences where KCC calls
the software helper. The whole stdlib object is 721 vs 874 TEXT words.
Runtime comparison requires equal sorting workload and actual stack
and timing observation; do not infer it from instruction count.

The best current localized GCC leads are compact loop induction
and register/save selection in native DLINK, and reducing the
entry frame in the named DSH functions without making TEXT larger.
These are optimization leads, not proven defects. Preserve existing
semantics, compare whole linked size and measured stack, then time.
The earlier controlled Phase H comparison remains separately
documented in GCC-PDP6-PHASE-H-KCC-COMPARISON.MD. Its historical
speed results are not measurements of these 1020 DAIMOS functions.
No new execution-time ranking was produced for this inventory.

## All direct KCC instruction-body wins

The table includes repeated functions in different object variants.
Positive differences are not automatic acceptance decisions.
| Module | Function | GCC | KCC | Saved |
| --- | --- | ---: | ---: | ---: |
| make/exec/make.s | make_expand_value | 502 | 489 | 13 |
| dlink/libc/stdlib.s | qsort | 214 | 204 | 10 |
| make/exec/make.s | make_run_commands | 204 | 194 | 10 |
| dlink/libc/stdlib.s | atoi | 70 | 62 | 8 |
| utility-member-text/WC.s | util_cmd_wc | 127 | 120 | 7 |
| dsh/edcore/edcore_line_s6.s | move_cursor | 43 | 38 | 5 |
| logcompat-LOGD/logstore/logcompat.s | main | 10 | 5 | 5 |
| logcompat-LOGDUMP/logstore/logcompat.s | main | 10 | 5 | 5 |
| dlink/toolchain/dlink.s | find_veneer | 25 | 21 | 4 |
| dlink/toolchain/dlink.s | next_section_reloc | 42 | 38 | 4 |
| dlink/toolchain/dlink.s | object_loaded | 37 | 33 | 4 |
| dsh/dsh/dsh_env.s | dsh_param_assign | 67 | 63 | 4 |
| dsh/dsh/dsh_postfix_parse.s | pf_skip_separators | 19 | 15 | 4 |
| make/exec/make.s | make_import_environment | 63 | 60 | 3 |
| command/libc/text.s | u_text_getpacked_fd | 7 | 5 | 2 |
| dsh/libc/text.s | u_text_getpacked_fd | 7 | 5 | 2 |
| init/init/init.s | load_inittab | 66 | 64 | 2 |
| make/exec/make.s | make_assignment | 118 | 116 | 2 |
| make/exec/make.s | make_trim | 64 | 62 | 2 |
| native-tools/RAND.s | run | 68 | 66 | 2 |
| utility-member-misc/BC.s | util_expr_mul | 78 | 76 | 2 |
| utility-member-misc/EXPR.s | util_expr_mul | 78 | 76 | 2 |
| command/libc/u.s | u_crlf | 16 | 15 | 1 |
| dlink/toolchain/dlink.s | def_name | 17 | 16 | 1 |
| dlink/toolchain/dlink.s | find_def | 25 | 24 | 1 |
| dlink/toolchain/dlink.s | local_name | 17 | 16 | 1 |
| dsh/dsh/dsh_env.s | dsh_expand_prompt | 27 | 26 | 1 |
| dsh/dsh/dsh_env.s | dsh_expand_record | 5 | 4 | 1 |
| dsh/dsh/dsh_exec.s | dsh_flow_pending | 8 | 7 | 1 |
| dsh/dsh/dsh_exec.s | dsh_pipe_words | 24 | 23 | 1 |
| dsh/dsh/dsh_exec.s | dsh_prefix_separator | 12 | 11 | 1 |
| dsh/dsh/dsh_exec.s | dsh_query_path | 20 | 19 | 1 |
| dsh/dsh/dsh_exec.s | dsh_tty_give | 17 | 16 | 1 |
| dsh/libc/u.s | u_crlf | 16 | 15 | 1 |
| init/libc/u.s | u_crlf | 16 | 15 | 1 |
| make/exec/make.s | make_direct_path | 263 | 262 | 1 |
| make/exec/make.s | make_flags_inherit | 39 | 38 | 1 |
| stream/libc/u.s | u_crlf | 16 | 15 | 1 |
| tsfsprobe/tsfs/tsfs_scan.s | tsfs_checksum | 6 | 5 | 1 |
| utility-member-text/CUT.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/GREP.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/HEAD.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/SORT.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/STRINGS.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/TAIL.s | util_open_text_arg | 22 | 21 | 1 |
| utility-member-text/WC.s | util_open_text_arg | 22 | 21 | 1 |

## Complete machine-readable inventory

- [Functions](GCC-KCC-USERSPACE-FUNCTIONS.TSV): 1022 rows (including two unmatched, NA for missing comparisons), direct instruction words, explicit data and straight-entry reservation, per compiler and delta.
- [Modules](GCC-KCC-USERSPACE-MODULES.TSV): 233 rows, original DOBJ SHA256 for both compilers, TEXT/DATA/BSS, function counts, exact pair duplicate flag, unassigned TEXT.

Function data SHA256: 15a43d96242035f622ce070ed1f3bc1f3c90ce9448e59903aa7e8b4dfae174a3.
Module data SHA256: 0954d8e1f9499eeadbe2b36941f9d3fccf686a13b07ced534dc5e21d54fc97ee.

This completed diagnostic does not change the agreed libc consolidation work order.
