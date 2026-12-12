# PDP-6 GCC Phase G6 data layout (V585)

All nine G6 roadmap requirements pass on the installed V570 compiler.
The same versioned C fixture runs on base/pdp6, 71/72 integer ABI,
O0/O1/O2/Os. Sixteen compile/link profiles and 32 AAP/SIMH outcomes,
zero errors. The test accumulates nine requirement failure bits.
Reuse the existing guest and independent DOBJ/DXR replay helpers.

## Physical layout oracle

The oracle derives expected contents from fixed 9-bit CHAR, 18-bit
SHORT, 36-bit word and existing record ABI coordinates, independently
of compiler loads and object size reports. All 16 profiles agree:

| Requirement | Per-profile physical contract |
| --- | --- |
| CHAR array | Nine signed bytes including omitted zero initializer, three words |
| SHORT array | Seven signed halfwords including omitted zero initializer, four words |
| Mixed record | CHAR at bit 0, SHORT at 18, INT at 36, tail CHAR at 72, three words |
| Packed record | Three CHARs, 18-bit field crossing word boundary, tail CHAR, six-byte stride, two reserved words |
| Zero global data | Three CHAR-array, three SHORT-array and six mixed-record BSS words, plus one fail_id word |
| CONST | Three 36-bit constants, including high-bit and all-ones values |
| String table | Five string-data words, five local 9-bit pointer words at offsets 0/3/4/7/8 |
| Native CHAR records | Four three-byte records, each rounded to one word |
| Packed record array | Three six-byte records packed across five words |

Across all profiles: 464 initialized words compared separately in
DOBJ and DXR; 80 local pointer selectors, relocation target/addend
records and final addresses; 208 BSS words reserved and checked for
extent, including fail_id. BSS user objects are read initially zero
and written at runtime with neighbor checks. This is not a dirty
physical memory boot test. DATA and BSS object extents cover their
entire object sections without overlap or excess reservation.
CONST and strings may reside in TEXT. All guest image/map and result
log hashes rechecked. The packed array has an actual cross-word
field and a non-word record stride.

No new production GCC, DAS or AAP code. This is the focused G6
integer/local-data domain, not a new floating representation or
arbitrary packing/relocation qualification. The existing V73 wide
and floating layout policies remain in force. Full V54/G7 and KA10
acceptance remain separate.

Test: pdp10-testkit/tests/semantic/regression/gcc-pdp6-g6-layout-v585.c.
Runner: pdp10-testkit/tools/test-gcc-pdp6-g6-layout-v585.py.
Manifest: PDP6-GCC-PHASE-G6-LAYOUT-20261209-V585.json
SHA256 4d43cd8bdc57c7e25f50bd63ba9526f629316da1414d74c711967ca0854ab337.
