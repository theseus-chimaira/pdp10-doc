# Native KCC v64u: direct graph reconstruction and compact references

Compiler 49070a6, parent 3f601e2. DAIMOS-testkit bcde82b.

KGEN imports each definition's nodes into one zero-initialized arena.
Stable one-based IDs resolve directly to node addresses, including
forward references. No per-node reference vector, pointer vector,
or separate per-node allocation is needed. The arena and owned strings
are released at graph end. Imported-node diagnostics locate nodes
within their owning arena. Unresolved type/symbol references store
decoded integers rather than four wire chunks; release those vectors
before reading optional strings and VLA metadata. VLA metadata is
attached directly to its resolved type or object; no full-size scratch
arrays are allocated. Remove five unused non-debug generator node
constructors. No KIR6, KPT or KPCODED version change.

New node validation rejects invalid/duplicate IDs, oversized graph
counts, invalid node opcode/mode, record lengths and out-of-range
links. VLA records reject duplicate type metadata and invalid
references. Reordered node records remain supported.

| Phase | v64t | v64u | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 65642 | 65423 | -219 |
| KOPT | 29416 | 29416 | 0 |
| Total distinct images | 190931 | 190712 | -219 |

Image plus BSS in 36-bit words. KGEN is now 113 words below 64K
as a static image, but needs another 3983 words removed for 60K
and 8079 for 56K. The load base and runtime stack/heap still
make a useful native compiler invocation impossible at this size.

## Native layout measurements

Target sizeof probes (not host sizeof):

| Structure | v64t words | v64u words |
| --- | ---: | ---: |
| NODE | 7 | 7 |
| nref | 8 | eliminated |
| tref | 7 | 3 |
| sref | 11 | 6 |
| vtref | 4 | eliminated |
| voref | 3 | eliminated |

Node pointer vector (nn+1) also eliminated. At node reconstruction,
removed simultaneously allocated reference/vector words are
9*(nn+1)+8*(nt+1)+8*ns+3, excluding allocator headers and any
other storage. For the generated 420-statement test graph this
is 13704 words (1516 nodes, optimized) or 15324 (1696 nodes,
unoptimized), with 3 types and 2 symbols in each. These are
allocation-size calculations, not measured process peak RAM.
The arena needs a single contiguous allocation; fragmentation
and actual peak native heap/stack remain untested.

Validation: 180 byte-identical KPT/KIR/KPCODE/assembly comparisons,
16 generated-program PDP-6 executions, 6 malformed graph
rejections with exit status 1, reordered node records, native
phase builds and 80 integrated/split compiler comparisons passed.
All five installed DXRs matched staged files and passed dxrcheck.
Full native compiler execution and runtime speed remain open.

Evidence HOME/tmp/kcc-nodearena-v64u.nL7A1B
(native-pruned.log, test.log, phase.log, base-sizes-v64u.s,
cand-sizes-v64u.s, stage.log, local.tar.gz).
Corpus HOME/tmp/kcc-nodearena-v64u.j3tx3dvy.
Archive SHA256:
9313b3e4e6f3c8a65adf7d819f94b228ebaad646539b8ba3cbfa915bfcf46749.
Installed matched development bootstrap into PDP10_PREFIX.
Rollback HOME/tmp/kcc-bootstrap-before-v64u.0lBcP9/local.tar.gz.

Next: resume larger KGEN-to-KOPT emission relocations, notably
constant initializer pointer interpretation and remaining fixed
register sequences. Preserve optimizer-visible operations.
