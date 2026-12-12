# Active native toolchain object-size research V53

2026-12-11. Research only; production integration deferred. Distinguish
legacy daimos-tools/native from current DAIMOS/userland/toolchain.
Current DAIMOS HEAD at measurement 3073b121; relevant sources clean.

## Historical comparison, not a current saving

The V52 legacy linker reference reproduces byte-identically. Remove
unused local-cache section/value fields, reuse nd_strcpy, pack bounded
global and local metadata, then reuse nd_obj_each_symbol for linear
local loading. Best legacy experiment: TEXT2179->2150, BSS8438->7382;
stripped DXR image3676->3647, BSS8483->7427, combined12159->11074.
All seven legacy linked variants pass DXRCHECK, no native qualification.
The current DAIMOS linker already has dynamic tables, packed local
metadata and streaming local traversal. Do NOT count the legacy
1056-word BSS or 29-word TEXT gain as a new DAIMOS saving.

## Current sources

Transfer only the V50-V52 string reuse, name unpack/pack and native
halfword expression changes into current toolchain/dobj.c; retain all
current DOBJ1/DOBJ3 parsing, relocation and archive validation logic.
Current paired installed GCC native71 -std=gnu99 -Os -fno-builtin
-fno-common -march=pdp6 -mcpu=pdp6 and DAS -F -C: DOBJ TEXT1307->992,
DATA/BSS0. Existing libc strlen/strcmp/strcpy cost27 words.

Current dlink.c: reuse nd_strcpy in bounded store_name; pack the
15-bit global name offset and three-bit section in one word. 512
logical definitions, at most64 characters each including NUL, ensure
all name starts fit. Full object index and 36-bit value remain separate;
no new object limit, no truncation of absolute values or invalid section
codes. Struct nl_def four->three words, saving one word per allocated
entry (not a measured heap peak). At512 live entries the records occupy
512 fewer words; allocation capacity and allocator overhead are separate.
DLINK TEXT3039->3033, BSS2757 unchanged.

## Current paired stripped links (decimal 36-bit words)

| Program | Reference image | Candidate image | Gain | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2542|2254|288|557|
| DLINK |5934|5640|294|2803|
| OBJDUMP |3015|2727|288|45|

Current tool sources with identical historical shared startup/syscall/u
and (for DLINK) stdlib/memcpy/memset inputs, same installed libgcc,
DLINK --strip-unused --daimos-uuo-relax -b 020. New string objects
charged to candidate only. All six DXRCHECK PASS. Not a byte-identical
reproduction of the deployed historical full build; valid paired current
source measurements. No fold plan, no additive counting with legacy
V50-V52 experiments, no runtime timing or measured peak RAM.

## Regression evidence

Adapt V52 focused native DOBJ fixture to current streaming callback
contract (callback must not move input position). Add DOBJ3 full-word
relocation and invalid symbol index; preserve names, I/O errors, DOBJ1
and relocation field cases. Reference/reuse PDP-6 and KA10 4/4 PASS.
Initial test link had an omitted u_putc stub, which pulled conflicting
library definitions; add the missing stub, not a production workaround.
Separate focused actual-source metadata fixture: reference/packed
PDP-6 and KA10 4/4 PASS. Verify native sizeof, high name offset,
object index64, all eight section codes, duplicate/capacity refusal,
36-bit ABS WORD36 wrap. Preallocated test arrays, no allocator or whole
native tool execution qualification. No new Policy or verifier.

Research daimos-tools/research/p10super-p10fold-20261211-v53/:
legacy/current patches and sizes, source/input hashes, logs, versioned
SQLite dsh-functions-super-fold-v53.sqlite3 (integrity ok). Tests in
daimos-testkit/tests/experiments/daimos-p10super-active-native-20261211-v53
and daimos-p10super-active-meta-20261211-v53 (.c and .sh).
No production edits, installation, merge, or DSH guest work.
