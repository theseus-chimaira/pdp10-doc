# P10OBJOPT register-role census V92

2026-12-11. V91 database integrity verified. Reuse V296 source
marker and abstract register-role signatures plus V295 DOBJ reader.
Selected V91 DSH and 17 V90 native domains, 196 object occurrences,
174 unique object paths:157 instruction-bearing exact marker bindings,
17 no text instructions by census selection. 57616 confirmed source
instruction occurrences and181882 adjacent length2..6 sequences;
DSH8886/28865. Counts include overlapping windows and alternative
native domains; not independent instruction totals. Restrict tail
mining to selected ordinary MOVE/halfword/immediate/POP sequences
ending in POPJ17 or symbolic generated frame exit/POP helper, with
no known interior entry, exact relocation identity, no indirect EA
in preceding words. V296 shape only, not a legality or liveness proof.
1113 tail occurrences,65 different-raw collision groups/233 occurrences;
DSH234 tails/12 groups/66 occurrences. Most DSH differences involve
return source registers or callee-saved restoration order. No actual
register renaming or canonicalized folding applied. 1329 syntactic
V296 peephole occurrences,162 in DSH including7 R023. Existing Policy
unchanged. No MRES or KCORE changes. Preserve source/offset/shape/raw
records. Shared-byte marker scratch files can overwrite one another
sequentially; retained census records, sources and scripts are the
reproducible evidence, not a separate saved marker file per object.

Two manually reviewed R023 sites in DSH job-control block %L1735:
MOVEI7,015/CAME010,7 -> CAIE010,015 and equivalent constant013 pair.
Both skip successors converge; no entry in removed comparison word;
AC7 overwritten by second MOVEI, then by the existing dsh_job_find
JSP7 frame-entry call. Review applies to this exact closed source only,
not general dead register or flag analysis. Exact original reassembly,
4 joint alternatives scored and linked; image10273,10272,10272,10271;
BSS933/fold41 all unchanged. DXRCHECK/startup adjacency4/4 PASS,
reference DXR/map byte-identical to V91. Selected image SHA256
3b790de22999fcee32eec53ec300fb8d083e0350c1de930bcd295bb2878c023e.
Frozen V363 96K GCC guest functional profile56/56 PASS, PS12288
logical words, orderly halt; not proof of site coverage or peak RAM.
No new direct site execution measurement, depth/swap/peak test or
production qualification. Five other R023 sites not applied. Next
review remaining R023 and immediate forms; register-role matching
requires existing Policy and source-level liveness before transformation.
Research p10super-p10fold-20261211-v92 contains source, patch, selected
plans, census and cumulative DB. All8080 V91 input hashes verified
before recording new inputs. No production installation or new verifier.
