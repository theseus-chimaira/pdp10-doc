# Canonical production source names

2026-12-13. Continuation of the three source consolidation passes and
canonical overlay naming. Production names describe function, not the
experiment which introduced them. Git retains prior revisions. Numbers
that encode hardware, word/byte widths, ordinal fields, or assembly phases
are not revision numbers.

## Completed

DOVL, DSHOVL and DSHINT are the only current overlay artifact names.
DOVL magic is SIXBIT DOVL (0445766540000); old DOVL01 and DOVL02 magic
values are rejected. Overlay symbols, command names and paths updated
across DAS, DAIMOS and testkit. No compatibility alias. d6block, mktsfs,
tsfscheck build commands use stable names. d6block installation is pending.

Mass symbol rename in DAIMOS, DAS, shared host code, private KCC compiler,
and selected emulator/build helpers. Audit map is in HOME/tmp/
canonical-symbols.NM4rwx/mapping.tsv (2312 mapping entries, including
compiler flag prefixes and generated frame names, not distinct definitions).
Colliding functions use descriptive names (minimal pipeline worker,
direct PURE restore, storage release); the swap-victim constants use a
local VICTIM namespace to avoid duplicate .equ in concatenated assembly.
DSH counted constants use names derived from actual decoded SIXBIT text.
Canonical operational scripts, fstab/inittab, SIMH template names, and
standalone install helper paths. Five historical documents moved from
DAIMOS to pdp10-doc/KERNEL; historical document/test IDs remain historical.

Current production lexical scan: DAIMOS explicit _vNN/_VNN tokens
1793 -> 3 (P10RUN_BATCH_V1, P10RUN_STOP_V1, P10RUN_WORD_V1); versioned
tracked/untracked filenames 11 -> 0. DAS 64 -> 0 tokens, 1 -> 0 files.
These are lexical counts, not a linker definition census. They do not
include generated make targets, hidden packed command strings or arbitrary
numeric format fields. Shared host parity 35+3 PASS. Internal symbol
renaming is not a new binary format migration except the explicit DOVL
identity change. Keep distinct DOBJ relocation formats and DTFS identity
formats distinct. The legacy DTFS revalidation path is named descriptively,
not removed in this pass.

## Qualification

Fresh GCC V2214 PDP-6 96KW and KA10 64KW images: live 11/11 and 9/9 PASS,
D6FS post-HALT CLEAN seq3 179196 blocks/808 FCBs on both. KCORE low end
022677/022717 octal unchanged; DSH initial 11598/11691, live 12288 words.
PDP-6 DSH/CAT/CMP DXRs byte-identical to previous canonical-name build.
Host tool build and private KCC cross/runtime build PASS. Stack policy
regression, DSH semantic host, 8 SIXBIT C/ASM native combinations,
408 truncation oracle cases, PROCINFO three CPUs/backends plus old-code
negative PASS. Native overlay CPU 21/21, loader/chain host and eight
packer negatives PASS (including both retired magic words). Final PDP-6
rebuild after the last two DTFS symbol renames PASS. No compiler install.
GCC cc1 SHA256 unchanged: 79b80cef171b28427cc48d8a36557d64586a91e2c61be3a6f260298dcde08891.
Evidence HOME/tmp/canonical-symbols.NM4rwx and
HOME/tmp/edcore-dsh-live-v4-gcc-off.dsZ6z6.

## Boundaries and open work

Do not change installed GCC, its in-progress worktrees, shared runtime
source filenames directly consumed by its build, or the measurement
protocol/model identity without a coordinated qualification. P10RUN,
P10PERF, APR_STATUS/CLASS and related installed measurement interfaces
therefore retain their current version names. KCC runtime filenames and
installed archive member names remain. P10PERF distinct RTL models must
be given semantic names before consolidating equivalent implementations.
DARC/DOBJ, D6FS layout and DTFS format identities require separate
coordinated producer/consumer migration. The old DAS2 name denotes phase
two, not a development revision; private DASIR identities and generated
build/stamp names remain to audit. Some DSH startup modes still contain
historical numeric protocol names. No claim that all numeric suffixes
are obsolete or that all repositories have been completely cleaned.
SIMH/AAP edited source builds and full native KCC self-host replay not
qualified in this pass; tested using installed emulators. Existing
five inline emulator installation helper builders are not covered by the
shared-helper-copy check; GCC keeps its own old helper filename. No new
verification scheme introduced. Historical test sources were retargeted
where possible (1449 testkit files in the main rename), but the complete
historical replay was not performed; V198 still has the previously
removed parser API issue. Local changes only, no commit/push/install.

## Generated build and installation target names

2026-12-13. Remove development revisions from the active DAIMOS kernel,
boot, userland and standalone stage1 build outputs and configuration
stamps, DAS native intermediate paths, and DSH frame-pass directories.
Use canonical install-built targets in DAIMOS, DAS, daimos-tools and KCC.
The 84 generated-name mappings and changed-file list are recorded under
HOME/tmp/canonical-build-names.mCfA8S. Nine additional build/Makefile
files implement the install-target rename. Preserve hardware identifiers,
configuration discriminants, stage IDs and overlay index ordinals. Existing
owner markers and SIXMD checker CLI are unchanged pending coordinated
installation; active KCC runtime source and installed archive names remain
because GCC build scripts directly consume the shared runtime filenames.
No format/magic or executable ABI changes in this pass.

Fresh PDP-6 96KW and KA10 64KW GCC V2214 builds and live probes 11/11
and 9/9 PASS; D6FS CLEAN seq3 179196 blocks/808 FCBs both. DSH/CAT/CMP
and DAS/DOVL byte-identical to preceding canonical-symbol builds on both
CPUs; KCORE low end 022677/022717 unchanged. Stage1 DRM/DSK/DTC/MTC/PTR
builds 5/5 PASS. Existing overlay-loader CPU6/6 and packer negatives8/8
PASS. Private-prefix shared tool installation/transfer/reinstall/uninstall
and parity35+3 PASS. Install-target dry runs PASS (KCC included).
158 changed shell/Python scripts syntax checked; complete historical
replay and native KCC self-host not performed. GCC unchanged, no active
installation, commit or push. Evidence HOME/tmp/canonical-build-names.mCfA8S;
PDP-6 live HOME/tmp/edcore-dsh-live-v4-gcc-off.aH8SOO.

## Canonical tool interfaces and private phase identities

2026-12-13. Replace sixmd-check --descriptor-v189 and --bundle-v192 with
--descriptor and --bundle in both source owners and current callers.
Use HOST_TOOLS/sixmd-check for the boot build and pass the chosen checker
through to native DAS and userland. The canonical completion file is
/SYSTEM/MANUAL/COMPLETE, generated as COMPLETE.bin. Its counted SIXBIT
path is 23 characters (four payload words instead of five). Packed SCD
and SCB schemas and their contents are unchanged. Standard-profile
completion was built and its semantic host reader exercised; the full
standard DSH boot size gate was not requalified.

Canonical install ownership markers: host-tools-owner.txt and
p10run-bootstrap-owner.txt, with unversioned ownership strings. No alias
or compatibility branch. Existing installed prefix still has the old
host-tools-owner-v1.txt marker and old sixmd-check binary. Before changing
that prefix, stop overlapping installs/uninstalls and coordinate both
source owners and marker migration (or use a clean prefix); do not run
new standalone install/uninstall against an unmigrated active owner.
Two old hash-bound GCC relocation audits retain their historical source
expectations. No GCC or active toolchain installation changes.

DASLIN (0444163545156) replaces DASIR1 for the expanded line scratch
stream; DASCTX (0444163436470) replaces DASIR3 for the host phase-state
transport. Distinct live schemas are preserved; the previous phase
magic is rejected. DAS and DAS2 remain phase-paired; no DOBJ/DARC/DXR
format changes. Current DAS.SIXMD and SIXMD/DAS reference docs updated.

Qualification: 88 descriptors/170 words/17 declined; 86 names/594 bundle
words/105 lookups, native GCC/KCC x SIMH/AAP 8/8 PASS. Old CLI rejection
and identical bundle bytes PASS. Actual standard COMPLETE.bin target
4752 bytes; unchanged across manual-only wording update. DSH semantic
and 21 direct completion cases PASS. DAS long-symbol identity, spill,
file/pipe phases, object/link, 12 rejection cases and three bad streams
PASS. Fresh minimal-profile PDP-6 96KW and KA10 64KW builds, 11/11 and
9/9 boot probes PASS, D6FS CLEAN seq3. DSH/CAT/CMP byte-identical on both
CPUs, KCORE unchanged 022677/022717. Native DAS/DOVL bytes change with
new magic and checksum, DXR image=004031 BSS=024523 reloc=000072 and
rounded user extent14336 unchanged. Native live smoke 7/7 PASS, including
actual assembly and execution with exit7; repeated HALT fixture corrected
to the existing EOF expectation, D6FS CLEAN seq5. Smoke probe lives in
 daimos-testkit/tests/validation/das-native-smoke.txt. Private-prefix
installation/owner transfer/reinstall/uninstall and parity35+3 PASS.
No whole historical replay. The native DAS manual wording was changed
and validated after the full-image builds; no executable change from it.
Evidence HOME/tmp/canonical-tool-interfaces.sDXglG and
HOME/tmp/edcore-dsh-live-v4-gcc-off.B57ECH. No commit/push/active install.

## Canonical D6FS media identities and explicit layout

2026-12-13. D6FS magic is SIXBIT D6FS plus the existing numeric version
field (full word 0442646630002); root-layout magic is SIXBIT D6ROOT
(0442662575764). Canonical BLOCKSET_LAYOUT_MAGIC; matching mount handoff,
physical header readers, mkdsk, mkd6fs, d6fsck, d6maint, logstore and
mkauxstore. Explicit layout marker 1 required; remove missing-marker
inference and the redundant d6maint explicit_ranges field. No changes to
reservation semantics, BADMAP or file geometry. Keep separate numeric
format field, not a versioned name. No existing media modified. New host
writer defaults use HOST_TOOLS; EDCORE allows matching D6FSCK override.

Host build and shared source parity35+3 PASS. Existing explicit-layout
regression passes zero reservations, old layout/superblock magic and
marker rejection, unknown/high bits, mixed member markers, read-only
failure immutability. AUXSTORE conversion and maintenance (BADMAP,
LOGSTORE, PACKFS, swap resize) PASS. Source-linked multimount, reader
slab and remount PASS. First build lost BLOCKSET_BOOT_MEMBERS during
header edit; restored. First mount fixture had the old shared header
magic; matched old baseline PASS, updated shared fixture PASS. First
EDCORE repack used installed old writers; matched private tools PASS.
Fresh PDP-6 96KW and KA10 64KW GCC V2214 images, live11/11+9/9 PASS,
D6FS CLEAN seq3 179196 blocks/808 FCBs both. Canonical physical magic
confirmed on both superblock copies. KCORE end022677/022717 unchanged;
DSH/CAT/CMP/DAS/DOVL byte-identical to preceding builds on each CPU.
KA10 bootstream one block smaller (271 versus 272 blocks in formatter report); no resident KCORE change. GCC installation
unchanged. All active tools remain uninstalled; coordinated install and
fresh media required, not mixing old readers and new writers. Remaining
legacy swap-reservation migration path, DTFS identities, DOBJ/DARC,
P10RUN/P10PERF and GCC-shared runtime names not changed in this pass.
Full historical media replay not performed. Historical pinned-media
oracles retain their original identities. Evidence
HOME/tmp/canonical-d6fs.Zrauka. No commit/push/active install.

## Canonical DTFS identities and retired D6SWAP migration

2026-12-13. Remove D6SWAP --migrate-reservation and align d6fsck/d6maint
with the existing kernel requirement for explicit swap ownership when
raw tail capacity is nonzero. Retain valid zero-tail volumes and smaller
nonzero active reservations. Current resize, clone and publication
protocols unchanged. Maintenance regression verifies rejection without
changing media. DTID (0446451440000) and DTVOL (0446466575400) replace
DTVOL1/2 identity magic words; same four/six-word schemas, existing
checksum and durable state/seal rules. mkdtfs --durable replaces old
option; durable mount exclusivity symbol/source and header guards
canonical. No installed tools or existing media changed. Native MKFS
still clears RBN0 because no reliable new-ID issuance is implemented;
DTID, unstamped media and DTFS01 directory identity intentionally remain.

Fresh PDP-6 96KW and KA10 64KW GCC V2214 builds, 11/11+9/9 boot probes,
D6FS CLEAN seq3 179196 blocks/808 FCBs both. KCORE end022677/022717
unchanged; DSH/CAT/CMP byte-identical. Shared host parity35+3 PASS.
Nine DTFS source-linked regression drivers PASS (identity, intent,
probe, exclusivity, admission, revalidation, arm, physical verify,
CLEAN); updated admission 28 scenarios and 12 source mutations. The
first admission attempt failed a historical RO-only source assertion;
updated the existing oracle to current v1575 trusted-operator RW
policy and removed the obsolete RW-refusal mutation. Probe rejects both
retired identity magic words with otherwise valid checks/seals. Old
formatter CLI refuses before creating media. Maintenance PASS including
old command and missing reservation rejection. Physical full-guest
DTFS RW/reel-change matrix not replayed; physical-operation tests use
controlled I/O. Historical pinned diagnostics not replayed. GCC unchanged,
no commit/push/active install. Evidence HOME/tmp/canonical-dtfs.S3M6HK.

# Earlier qualification records

The following records describe the earlier 2026-12-13 source consolidation
passes. Later sections of the current production contract and the
project state supersede their remaining-work statements. Historical
measurements, fixture identifiers and evidence paths are retained.

## Initial production source retirement and naming

DAIMOS kernel, userland and host-tool source names are stable rather than
revision-numbered. The explicit current consolidation request supersedes
version suffixes for these production filenames; ABI symbols, generated
artifact names, published command names and historical test IDs are not
renamed simply because they contain a version. Git retains prior revisions.

### Retired sources

- Move 28 historical codec assembly sources, five superseded PURE sources,
  two DSH worker headers and the unused packed-text assembly experiment to
  daimos-testkit/tests/fixtures/retired-daimos.
- Move the three C oracles for SIXBIT truncation, option scanning and DSH
  SIXBIT copy to daimos-testkit/tests/fixtures/native-c-reference.
- Delete the obsolete DSH layout script, heap-reserve experiment, old swap
  patch and obsolete checkpoint installer. Their history remains in Git.
- GCC and KCC use the same production native SIXBIT scanner, copy and
  packed primitives. The standalone KCC libc also uses the native scanner.

### Canonical names

178 remaining production files under DAIMOS/system, userland and tools/host
were renamed. Update source/include/object dependencies, test callers and
shared daimos-tools mirrors. Keep separate machine/native implementations
where they are genuinely distinct (for example mkimage-native.sh).
No version-suffixed C, header, assembly, include, Python, shell, make or AWK
source filenames remain in the audited three trees. Historical manifests and
installed compiler library member names remain unchanged.

### Qualification

Installed GCC V2214, cc1 SHA256
79b80cef171b28427cc48d8a36557d64586a91e2c61be3a6f260298dcde08891,
unchanged. Fresh GCC minimal DSH builds for PDP-6 96KW and KA10 64KW pass.
DSH, CAT and CMP DXRs are byte-identical to the preceding qualified release
on each machine. Initial DSH allocation: 11598 and 11691 words respectively.
KCORE low-end octal addresses unchanged: 022677 and 022717 respectively.
PDP-6 live probes 11/11, KA10 live probes 9/9; both postflight filesystems
CLEAN. KCC standalone libc build passes. DSH primitives: eight compiler /
implementation / emulator combinations PASS. Option scanner: eight native
combinations and host oracle PASS. Truncation/scanner reference V297 suite
PASS, including 408-case truncation host oracle. DSH semantic host and 35
shared host source plus three SIXMD library parity checks PASS. Syntax checks
of changed shell/Python scripts passed; full historical regression replay
was not performed. git diff --check passes in all four changed code/test
repositories.

### Remaining scope

Guarded C primitive alternatives in dsh_s6.c still support portable tests;
other C implementations still serve real compiler/profile callers. The
unbuilt historical AST parser and unused helpers need a separate dependency
review before removal. This is not a claim that every repository has no
version suffixes or all dead code has been proven absent. Independent DAS,
KCC, emulator/tool entry scripts and installed names were not comprehensively
renamed. GCC development and installation are untouched. Changes are local,
not committed or pushed. Historical fixtures and test IDs remain versioned.

Evidence: HOME/tmp/source-cleanup-v20261213-1.fT3fAt (rename-v1.tsv, fresh
builds, native/host/live logs, KA10 report); PDP-6 postflight evidence in
HOME/tmp/edcore-dsh-live-v4-gcc-off.AxKZRe.

## Portable primitives and toolchain cleanup

Continuation of V1. Keep production source names stable; historical test
identifiers, ABI symbols, generated artifacts and installed interfaces retain
their meaning. No GCC source or installation changes. No commit/push/install.

### DAIMOS

- Extract the three DSH_NATIVE_S6-guarded C primitive blocks (297 source
  lines) into daimos-testkit/tests/fixtures/native-c-reference/
  dsh_s6_primitives.c. The test-only dsh_s6_test.c includes the current
  shared C helpers plus the independent portable primitives when needed.
  The production dsh_s6.c no longer contains these fallback routines or
  needs DSH_NATIVE_S6. No second production C copy.
- Move the 718-line unlinked AST parser to the retired-daimos
  test fixture directory. Update direct test inputs and historical parser
  generation paths. The current reader/postfix parser remains authoritative.
- Delete the three unused receiver/login/initializer transformation
  functions from the active PURE DSH layout script.
- Reuse the existing V1746 SIXBIT negative control on the current native
  assembly, changing the shared divide-by-six to divide-by-five only in a
  private mutant. The original C reference lives in the testkit.

### Toolchain repositories

KCC: rename 26 private compiler headers, distinguishing simple and numeric
escapes and local/block/address peepholes. Remove the unused memcmp-v1 and
p10bytes-v1 sources; current runtime and installed member names unchanged.
DAS: four canonical source names (das_native_stage.c, das_overlay.c/.h,
das_overlay_pack.py), update build and test dependencies. DOVL02 pair
unchanged. Daimos-tools: remove ten unreferenced complete p10perf reader
revisions; rename the byte-identical current reader p10perf.py, retaining
installed command p10perf. Do not remove the KS10 preparation revision
chain: these modules still import one another. Installed tools untouched.

### Qualification

Evidence HOME/tmp/source-cleanup-v20261213-2.FJdeSg. Fresh GCC V2214 PDP-6
96KW full and KA10 64KW lowmem images pass. DSH/CAT/CMP DXRs byte-identical
to the preceding V1 builds on each machine; DSH 11598/11691 initial words,
12288 live logical words observed. KCORE end unchanged 022677/022717 octal.
Live tests 11/11 and 9/9; D6FS CLEAN seq3, 179196 blocks/808 FCBs each.
PDP-6 postflight HOME/tmp/edcore-dsh-live-v4-gcc-off.n45H02.
KCC private hosted cross/runtime build passes; native DAS with that compiler
builds and produces byte-identical das.dxr and DOVL02 to V1. The DSH native
and portable primitive matrix is 8/8 PASS; actual native V1746 positive
and wrong-width negative control PASS. DSH semantic host PASS. P10PERF
aggregate regression PASS (nine reported native cases). Existing shared
source parity check PASS, 35 host plus three SIXMD files. Installed GCC
cc1 SHA256 unchanged, 79b80cef171b28427cc48d8a36557d64586a91e2c61be3a6f260298dcde08891.

### Limits and remaining work

Historical postfix test V198 fails to compile: it still calls
 dsh_parse_postfix_v197, absent even from the pre-V1 committed header/source.
Do not reintroduce the old production API. The old differential test suite
needs explicit historical-oracle binding or migration to the current reader.
No complete historical regression replay or native KCC self-host replay.
Remaining real profile-specific C implementations in libc and DSH must be
qualified before removing them. DAS DOVL01 loader/packer reference mode
still has historical test consumers; its retirement is a separate task.
Other versioned runtime/measurement components remain. No claim of complete
cross-repository dead-code proof. Local changes include the uncommitted V1
consolidation; the concurrent GCC state is preserved.

## Overlay loader retirement

DOVL02 is the only supported DAS/DSH overlay format. Remove DOVL01
loader, header, packer and old build selection; eliminate the
DAS_OVL_STREAM_V2 switch. Preserve ordinary and chained DOVL02
contexts and all cursor, extent, checksum and parent restoration
semantics. The canonical packer defaults to natural ID order and
still accepts an explicit permutation. The standalone loader target
is native-overlay-loader. Generated artifact names remain unchanged.

Migrate existing loader and child test fixtures to DOVL02, including
inline directory mutation, payload failures, full-window boundary,
short I/O and fatal parent restoration. The existing packer negative
suite also explicitly rejects the retired DOVL01 magic. Fourteen
other test drivers default to DOVL02; explicitly selected old artifacts
remain available for historical comparisons in testkit only.

Remove unused DSH C pathname-append routine, declaration and assembly
alias dsh_append_path_v65. The live counted-record helper remains.

### Qualification

Native DAS and DOVL02 byte-identical to V2. Host loader and chained
loader regressions PASS. Native CPU fixtures: 6 + 7 + 8 = 21 cases
PASS, including failed-parent payload and record restore status126.
Packer: seven negative controls PASS, including retired magic.
Fresh GCC V2214 PDP-6 96KW and KA10 64KW builds and 11/11 + 9/9 live
probes PASS. Both D6FS postflight CLEAN seq3, 179196 blocks/808 FCBs.
DSH, CAT, CMP byte-identical to V2 on each CPU; KCORE low-end addresses
022677/022717 unchanged. Source parity 38/38 PASS. GCC untouched.
Evidence HOME/tmp/source-cleanup-v20261213-3.14SpOx; PDP-6 postflight
HOME/tmp/edcore-dsh-live-v4-gcc-off.fkpMUN.

### Remaining work

No full historical replay or native KCC self-host replay. Some frozen
historical test drivers still select old artifacts explicitly. V198
parser regression remains bound to an already removed API. Real libc
profile alternatives still have live consumers. The KS10 preparation
module chain has real dependencies and distinct timing models; the
installed reference engine was prepared by V10. Do not remove these
modules or change the timing reference without output equivalence
qualification. No install, commit or push.

## Shared test fixture names

2026-12-14: The testkit fixture roots are now
`tests/fixtures/native-c-reference` and `tests/fixtures/retired-daimos`.
At the initial root rename all 41 original files retained their exact bytes; 94 consumers were updated
by path substitution. The following archival filenames have distinct
functional names within the retired tree:

| Current basename | Historical source identity |
| --- | --- |
| d6codec_decode.s | v053 complete-buffer decoder |
| d6codec_encode.s | v053 literal encoder |
| d6codec_kcore_abi.s | v055 register-preserving adapter |
| d6codec_block_stream.s | v1421 block stream decoder |
| proc_pure_service_pdp6.c | v1611 staged PURE service |
| dsh_pipe_worker_chunked.h | v141 chunked RUN snapshot |
| dsh_pipe_worker_chunked_flat.h | v147 chunked and flat snapshot writer |

Historical symbols, wire identities and patch hunks are unchanged.
At that point 28 other retired filenames identified distinct experiments
or coupled source/header pairs. The codec names and the remaining PURE
source/header names have now been normalized. Neither fixture tree is a
production source directory. No compatibility aliases were added.

The last two PURE source/header pairs are named
`proc_pure_ram_registry.{c,h}` (historical v1377, descriptor registry) and
`proc_pure_ram_registryfree.{c,h}` (historical v1379, MM owner lookup).
Historical transaction entry symbols and profile gates remain in place.
The two C bodies changed only by exact include/name substitutions for
current packed/storage APIs; original files and the substitutions are
retained in test evidence. Both host lifecycle variants and the native
lifecycle, registryfree and two backing variants pass with original
assertions. The shared lifecycle C fixture explicitly includes its own
archived declaration header; production-source native inplace also passes.
The host inplace model was subsequently repaired without changing the
production source: its allocator maintains sorted descriptors, its MM
table proof checks all arena and extent geometry, and it shares the
existing native provider publication state in tests/lib/pure-provider-state.h.
Its mount-17 teardown case now publishes the exact MEMFS mount root and
credential identity before DROP. Both host layouts, repeated cycles,
PI/rollback and discard assertions pass; native tests separately execute
the actual PDP-6 MM assembly. The earlier two host/four native archived
lifecycle suites and the native inplace/backing consumers were rerun.

Eight generated reservation-head label definitions and five further
scope-drain labels were corrected. The native mount-26 unpacker fixture
extracts only the actual unpack routine and uses the complete mount-root
and credential identity. The stack lifetime suite links the real ret.s
library; one positive and six deliberately unsafe variants pass their
original expectations. Seven standalone finalization/rollback consumers
of its shared extraction helper pass. The DTFS staging and other PURE
backing/mount guards also pass. Fourteen test files now have canonical
paths and 47 consumers were updated. The stack gate is invoked by
`make test-pure-stack-lifetime`. No new verification framework or
production changes. The historical prefix host, mount attach and old extended-DXR PURE I/O
fixtures have subsequently been repaired. The private lifecycle helper
body moved unchanged from the shared header to its sole implementing
translation unit (proc_pure_ram.c), without warning suppression. The
host prefix model now consumes the final pin on commit, matching the
actual MM instruction sequence. Native prefix also passes.

The Mount-26 attach fixture publishes complete roots and verifies both
provider identity and the fifth mount bit while preserving all unrelated
credential bits. It links the real VFS admission leaf. The native disk
swap test now uses the current three-word DXR, block-literal payloads,
real fixed decoder and VFS adapter, and the actual MM allocation, pin,
free and ownership proof leaves. Synthetic file and disk I/O remain
controlled in-memory callbacks; pressure and physical I/O are not
qualified by this fixture. Both Mount 1 and Mount 26 pass raw and
compressed suffix swap, resident backing ownership, detach, non-PURE
full swap and the existing verifier assertion. Both negative verifier
runs halt at the intended contract violation (linked PC 002040, object
HALT offset 000350); the unrelated restore-lost HALT is at 002047.

Thirteen test paths renamed, 34 consumers adjusted, including 17 stale
source selections of proc_pure_ram_v1381. All six canonical invocations
and make target-swap-pure-text-pdp6 pass. Native plain-prefix, MM arena
and provider identity consumers also pass. The separate historical DROP availability suite was subsequently
aligned with the already accepted mandatory one-word DTFS policy in
DECTAPE.MD: durable flag and nonzero saved ID, no old second-ID slab
requirement. Its 118 native cases and six existing negative controls
pass. The production media checks are unchanged.

The shared DXR fixture supplies TEXT,,STACK for current image readers;
its archived TX2 loader continues to receive its original format.
Corrected native fault selectors in eleven scripts, the archived
service's external identifiers, the owner-guard extraction label,
DTFS root publication and service/lost-reply call interfaces. Of the
14 remaining source-selector consumers, all now pass. The two remaining
MM precommit/persistent failures were traced to fixture arena geometry
extending beyond the declared core and a missing second-owner provider
credential. The corrected fixture shares the established two-owner
geometry and provider identity. Both native suites and all four existing
negative controls pass, retaining exact expected exits. The two drivers
share tests/lib/pure-precommit-mutants.py, which targets the current
cleanup and owner-unlock leaves. Eight canonical
suites (21 test files, 26 consumers) replay successfully. The original
29 PURE qualification reports are retained within six functional
PURE documents, without claiming their physical guest requalification.
See SWAPLESS-MEMORY.MD and daimos-testkit/TODO.MD.

The three recovery suites now use canonical paths under
`tests/validation/pure-mm-precommit`, `pure-mm-persistent`, and
`pure-restore-reply`. Thirty test files renamed, 25 consumers adjusted.
All three native runners pass after the rename, including the original
lost-reply negative control. Renamed physical guest runners were syntax
checked, not executed. No production source changes.

2026-12-14: Canonicalized six MM/no-partner paths and 51 test-only
identifiers in the native no-partner fixtures. The 50 boot/arena assertion
sites migrated from the preserved legacy host model pass against current
boot C and native MM assembly. Both no-partner native runners and all six
existing negative controls pass, as does make check. Remaining legacy
host-model and full guest qualification are open; see
KERNEL/MEMORY-MANAGEMENT.MD and daimos-testkit/TODO.MD.

2026-12-14: Native MM relocation/compaction consolidated three duplicate
runner paths into one and preserved the original fixture assertions. The
current PI6 pin-race successor retains all older checks plus additional
PI checks; the redundant obsolete global-PI injector was removed. Twelve
versioned paths normalized. Four compaction fixtures, MM relocation,
capacity, rollback and PI6 pin-race pass. See MEMORY-MANAGEMENT.MD for
the 46 migrated legacy assertion sites and remaining scope.

2026-12-14: Canonicalized twelve scheduler and checked-BACKSTORE test
paths and updated eight reference consumers. Added the original legacy
scheduler policy cases to native PDP-6/KA10 replay; the port exposed two
production compare operands, corrected without object growth. All six
canonical Make targets pass; historical scratch/evidence identities are
retained where dependent test drivers consume them. See
KERNEL/SCHEDULER.MD for qualification and remaining scope.

2026-12-14: Canonicalized eleven native disk-swap, pin, fail-stop and
shared helper paths, including backing_source.py, and 32 fixture-private
identifiers. The original victim and data/failure tests now run with
current source-linked MM/swap and actual installed MRES transfer bodies.
The DEVICE and fail-stop suites share the existing exact BACKSTORE HALT
check. Both mount variants, pin suites, real transaction, DEVICE, fail-stop,
BLOCKSET and shared ROOT/BACKSTORE pass. See KERNEL/MEMORY-MANAGEMENT.MD
for remaining legacy and guest scope.

2026-12-14: The retired MM host-model build has been replaced by the
nine-target mm-core regression suite. The native swap tests now use the
real bitmap and MM/VM/scheduler paths, including the remaining original
lifecycle cases; both mount variants pass. Seven versioned file paths
and 31 private VM-retirement fixture labels normalized. See
KERNEL/MEMORY-MANAGEMENT.MD for test boundaries.

2026-12-14: Canonicalized twelve top-level testkit analysis/media tools
and eight matching host regression filenames. The aggregate target is
`test-daimos-migrated-os-host`. All eight helper tests, dispatcher (25
suites, 71 fixtures) and make check pass. Three D6FS C helpers compile
with -Werror. D6FS reserve runner now builds mkdsk, mkd6fs and d6fsck
from the same current source; the installed mkdsk had an incompatible
root layout. Canonical reserve test passes all three capacities and
malformed-input controls. The AAP linked runtime and DAS overlay helpers
have CLI smoke coverage only in this round; no guest replay. Schema
identities and fault fixture files remain unchanged.

Consolidated 34 P10FOLD historical reports into four functional
documents: P10FOLD-SUFFIX-RESEARCH.MD, P10FOLD-NATIVE-TOOLCHAIN.MD,
P10FOLD-LIBGCC.MD and P10FOLD-DSH.MD. Report bodies, measurements and
qualification scope retained. PROJECT-STATE references resolve to the
individual report sections. No production optimizer changes.

2026-12-14: Consolidated 22 historical KS10 timing reports into five
functional documents (cache/memory, MOS timing, microcode, DSKFA,
TIMEX). The three DSKFA result tables now have descriptive names;
all three are byte-identical to their originals. Updated references
in the timing documents and pdp10-testkit/perf.md. No timing model
changes or new RTL qualification.

Canonicalized 24 native MM test paths and 24 fixture-private symbols.
The APR handoff and relocated user-fetch cases share one runner with
current runqueue constants, context and shared return library. Both
extent-registry fixtures share one runner, retaining append and middle
insertion separately. All eleven canonical runners pass, including
capacity extremes and the original five negative controls in exhaustion
classification and pinned mutation. make check passes. Full acceptance
and physical guest replay remain separate. See MEMORY-MANAGEMENT.MD.

2026-12-14: Consolidated 52 historical Phase G GCC reports into six
functional documents: qualification, runtime and deployment, lowering
and producers, semantic repairs, context and requests, cost and policy.
All historical report bodies and finite acceptance boundaries retained;
GCC-CLEANUP.MD and PROJECT-STATE.MD point to semantic sections. No new
Phase G or full release acceptance implied.

The current installed cc1 (SHA-256
f9c50a0bbb874759c71bea47817942fd77f43b9c54a5ec2602cda2fe97aa0f55)
passes the 48 address-subtraction and eight frame-reload cells, without
the previously needed private compiler. Two aggregate runners share
one canonical driver and keep both original C fixtures. Four aggregate
SIMH/AAP cells and 16 BLT CPU/optimization cells pass before and after
rename. Six versioned test paths and six private C identifiers plus
three test environment knobs normalized. The original C bodies are
otherwise unchanged. Both canonical Make targets and make check pass.
The console ABI test remains blocked by the old installed runtime:
p10stdio-format-integer.s and canonical runtime/header installation
are missing. No production source edits or installation in this task.

2026-12-14: Nineteen historical GCC/PDP-6 DAS/DLINK reports consolidated
into five functional documents; original contents retained with semantic
anchors and cross-references. Three console reports (including one
formerly in testkit) consolidated into GCC-DAIMOS-CONSOLE.MD. The
source-built private console runtime passes real archive linkage and
eight CPU/optimization cells. Canonical ABI source and runner names plus
eight fixture identifiers normalized. Initial write-limit shadowing
introduced by the rename corrected and original assertions retained.
Default installed runtime gate remains blocked; no compatibility alias
or installation performed. See GCC-DAIMOS-CONSOLE.MD for scope.

2026-12-14: Consolidated 25 GCC/PDP-6 packed layout/addressing/access and
EXPMED/field reports into four documents, retaining every original body
and measurement with semantic section anchors. Source-built private GCC
runtime now has ten native and six raw72 archives with canonical names.
Console 8, buffer/integer 32 cells, compiler-library policy 12 controls,
and optional archive 40 configurations on both AAP and SIMH with 20
negative links PASS. Canonicalized the active optional archive runner
and registration in pdp10-testkit. Candidate directory selection now
precedes matching libc selection; all existing replay assertions remain.
Two historical rebase consumers bind the old test's existing Git blob
(54b221bc85df807c121c585cea1e626d4086aacb) with the exact original
SHA-256 recorded in both historical manifests, rather than attributing
the old evidence to the newly modified runner. Their historical complete
replay was not performed. See GCC-DAIMOS-CONSOLE.MD for the qualification
boundary. No production source edits or live installation.

2026-12-14: Canonicalized six registered KCC/common runtime test
drivers and their registry IDs. Existing active ownership rows were
updated only for the renamed callers, after confirming the old reviewed
source hashes; one delegated generator owner reference was updated.
Raw p10run ownership output is unchanged before/after (85 classified,
one pre-existing changed char-word-boundary caller). All six renamed
suites pass with the matched private KCC/GCC installation. Seven
historical runtime reports consolidated into three functional documents
with original bodies and qualification scope retained. The live prefix
remains unchanged.

2026-12-14: Canonicalized ten runtime test/helper files and seven
registered test IDs; adjusted 38 callers, including existing active
ownership references. The two shared Python modules have unchanged
bodies. Sixteen reviewed raw-caller ledger rows were updated only
after verifying the former exact hashes. Raw caller audit remains
STATIC COMPLETE 85/85; script ownership still has 854 pre-existing
diagnostics. Seven canonical registered suites, two KCC runtime
replays, two eight-cell KCC semantic oracle sweeps and the installed
selector audit pass. Historical policy markers and checkpoint identities
retained; not all 38 callers individually replayed. Four historical
libc/stdio reports integrated into the two existing functional docs
with complete bodies and updated references. No new verification
framework or live installation.

2026-12-14: Canonicalized 15 DAIMOS libc test files (seven unchanged
C fixtures and eight runners); corrected stale archive/speed member
paths. All 24 original native cells pass before rename; 20 cells replay
under canonical names, eight exact archive comparisons and all eight
control/native timing pairs pass. Native strings full matrix not
repeated after rename. Seven original libc reports integrated into
three functional documents, retaining the bodies and historical scope.
No production implementation change.
