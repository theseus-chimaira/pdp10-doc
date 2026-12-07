# DSH packed wildcard ranges (V78)

Private V77-derived minimal-profile experiment; V54 remains the
accepted production shell. No change to syntax, public resource limits,
overlay loading frequency, kernel ABI or production source.

## Implementation

Match a bounded [first,last) range of the original SIXBIT pattern and
quote mask. The matcher uses signed nonnegative indices and -1 for no
star, and only examines quotation for actual wildcard characters.
CASE passes the complete range. GLOB scans each component once,
retaining its original offsets instead of making a second packed
component and remapping its mask. Append literal path components
straight to the current directory prefix. The empty relative prefix
uses the two-word counted record for dot. DIRREAD names have at most
24 characters; copy the four payload words and count without clearing
an entire 18-word path record first. Reject an out-of-contract length
rather than reading beyond the name. The existing bounded counted
conversion only consumes the declared number of words.

The complete original executor object was independently reproduced.
Object-only range variant: 5207 TEXT, direct field-to-S6 variant 5228,
counted-record variant 5214 (selected). The last removes the only
minimal-shell reference to u_s6_from_dirent. Audit all resident and
three overlay assembly inputs before removing that emitted function
from the private V77 u.dobj. Retain the general libc source for other
consumers; this is a measured private experiment, not an assembly
editing strategy for production integration.

| Measure | V77 | V78 |
|---|---:|---:|
| Executor TEXT | 5226 | 5214 |
| libc/u TEXT | 374 | 339 |
| Recursive GLOB stack frame (words) | 92 | 79 |
| Initial VM words | 11420 | 11373 |
| Parser window | 2004 | 2004 |

Stored image 017727 -> 017650 octal; BSS 004265 unchanged.
All 47 words from the object delta survive the fresh fold/link.
Both DOVL02 manifest builds verify; strip-on/off DXR/map/bundle
identical. Deficit 1133 to 10240; page-rounded initial extent unchanged.

## Qualification

Actual old/new matchers against an independent dynamic-programming
oracle: 12128 host cases, 548 each GCC/KCC native PDP-6 SIMH. Include
empty ranges, offset 31/32 mask boundary, unrelated suffixes, quoted
stars/question marks and backtracking. Matched AAP 192-match fixture:
117077 -> 81557 whole-fixture instructions (-30.3%). Both fixtures
construct the same reference component once, then reuse it 12 times;
the old implementation is not charged a new component per match.
An initial benchmark charged per-match copying and was superseded
because that overstates the actual gain. Not whole-shell or physical
elapsed-time measurement.

Live minimal GCC/KCC kernel suites 120/120 each; focused path/alias
suite 22/22, including six nested/relative/quoted probes. All three
media CLEAN. PS logical VM 13312 words, not measured high-water.
Native shell remains GCC; no native KCC shell build or standard-profile
regression. Full pressure and production acceptance gates remain open.

Testkit tests/experiments/daimos-dsh-glob-range{,-link,-test,-speed}-
20261207-v78.py/.c/.sh as applicable; six new live probes in
probes/daimos-dsh-glob-range-20261207-v78.txt.
Evidence HOME/tmp/dsh-glob-range-v78.C2STdG,
dsh-glob-link-v78.8pnpwvyn, dlink-strip-dsh-v76.m15_ybvi,
dsh-glob-test-v78.eafUvZ, dsh-glob-speed-v78.fVqAMa,
edcore-dsh-live-v4-gcc-off.YxEcMq, gcc-off.3MFexq, kcc-off.QIzXgc
(with edcore-dsh-live-v4- prefix). No install or commit.
