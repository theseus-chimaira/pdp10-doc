# Native DLINK capacity and DOBJ1 relocation handling

Date: 2026-12-02.

Native DLINK allocates local symbol records, reference bitmaps,
name storage, global definitions, objects and archive tables on demand.
Global definitions are limited to 512 and input archives to 16. The
local symbol record uses one word rather than four. DOBJ1 interleaved
TEXT/DATA relocations are filtered by section; a section with decreasing
offsets is processed in original order per bounded output window.
DOBJ3 retains its required strict order. No whole-image buffer or
object-format change is introduced.

A native KCPP link initially returned zero but omitted relocations;
8666 output words differed from the host reference. Corrected DLINK
produces the exact 35195-word image from all nine original native
linker inputs. SHA256:
6af4885f94f62b36e35dc0dcf04526b87ca4a7ac467c85bdcf8657b2eefa7953.
The full 256K PDP-6 disk/drum v9 regression (daimos-testkit) passes
512 definitions, rejects 513, accepts 16 archives, rejects 17,
links KCPP with status zero and compares its output exactly. RUN
argument capacity is 24; DSH's parser and argument vectors match it.
The private executive stack has 269 words. An earlier 205-word stack
run also passed but intermittent faults remain a separate concern.

Evidence: daimos-native-kcc-resume-dlink-v9.7rMyCp/report.md.
No claim of a completed KCC self-host or KGEN capacity validation.
