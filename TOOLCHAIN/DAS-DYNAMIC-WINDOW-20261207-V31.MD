# DOVL02: explicit dynamic window contract (v31)

The shared das_overlay_pack_v1.py accepts --dynamic-window and
--manifest-symbol. Default static-BSS window and default manifest
symbol remain compatible with existing DAS and DSH builds. The on-disk
DOVL01/DOVL02 formats and the runtime loader are unchanged.

For dynamic windows derive the base from the matched fixed-base DXR2:
round_up_1024(020 + image_words + bss_words + 1024). This is the initial
EXEC BRK floor, including the stack. The manifest remains within the
resident image. Verify positive capacity, logical address bounds,
no resident symbol in the window, and the rounded end of the optional
window within the selected user budget (16K default). Link the payload
at exactly that base; the existing TEXT-only and relocation checks,
checksum and contiguous payload checks remain mandatory. A final
relink must preserve every address and all non-manifest words. With
multiple manifest regions, replace and verify each in its own relink
step; the verification does not permit unrelated manifest changes.

The packer is not a runtime allocator: the caller must check the actual
initial BRK matches the manifest base, reserve the region before any
ordinary heap allocation, and keep it valid through every live call.
No automatic dynamic-window behavior for existing applications.
The shared loader checks its supplied pointer/capacity against the
manifest, verifies disk header/length, record and checksum as before.

Testkit tests/validation/das-dynamic-window-20261207-v31.py exercises
actual DAS/DLINK links of independent static and dynamic manifests,
with two verified staged relinks. Seven rejection cases: changed base,
wrong window mode, changed resident code, zero capacity, overflowing
capacity, rounded budget violation, too-small payload capacity. PASS.
Existing v30 DSH static pair re-verifies and fresh static build succeeds.
DSH v31 integrates the contract experimentally; see
USER/DSH-DYNAMIC-INTERACTIVE-20261207-V31.MD. No production DAS change,
install, or runtime loader modification; no actual tape motion result.

Evidence: HOME/tmp/das-dynamic-window-v31.ku5qi0eo and
HOME/tmp/dsh-dynamic-window-v31.F7D1Ea. The first toy fixture used an
unprefixed octal block count where a decimal count was intended; the
corrected 0o100 block passed. This was a fixture error, not a DAS bug.

## V32 chained stream extension

Optional DAS_OVL_CHAIN_V32 with DAS_OVL_STREAM_V2 supports two separately
verified DOVL02 segments on one descriptor. The combined length is
checked once, transition requires primary segment end and no live frame,
checks the second header, and uses segment-relative cursor plus absolute
origin for seeking. Caller guarantees distinct reserved live windows.
Non-chain loader path unchanged (DSH v31 artifacts byte-identical).
Host chain and original loader tests PASS. See USER/DSH-CHAINED-OVERLAYS-20261207-V32.MD
for measured guest I/O, memory, constraints and evidence.
