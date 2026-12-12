# P10OBJOPT frame helper cost V89

2026-12-11. Continue V88 with exact existing source-bound V300/V301
helper families and V71c frame descriptor sharing. Only generated
ordinary-C native-tool alternatives; no new verifier, Policy or general
assembly rewrite. Use existing DOBJ relocation reader for helper symbol
references. Remove unused complete helper bodies, retain the transitive
POP3/POP2/POP1 fallthrough chain. Preserve actual helper instructions.
Pool identical numeric [n,,n] read operands across transformed source
objects using the existing V71c pattern and explicit octal constants.
Reassemble with DAS and run exact min1 folding before each link.

85 trimmed and80 pooled links,165 DXRCHECK PASS. Select among V88 and
V89 linked alternatives, not gross savings.16 of17 native domains
improve further. DTFSPROBE retains reference. BSS unchanged throughout.
Optimized MAKE8584->8571, DLINK5133->5124, DARC2119->2116,
OBJDUMP2593->2592. LOGDRAIN1703->1687, MOUNTALL1422->1414,
LOGIN2401->2394, INIT2125->2118, SED1680->1674, CONFIGCTL1235->1230,
XARGS741->737, TSFSPROBE1148->1146. XARGS small family removes24
unused helper words; makes prior unprofitable choice worthwhile.
Native tests: all15 selected descriptor pools on PDP6/KA10 (30),
actual pooled DLINK parser V68 fixture (2), actual trimmed XARGS
helper with V132/V301 caller (SIMH/AAP,2):34/34 PASS. These focused
tests do not qualify complete application execution or timing.

DSH V73 all existing frame helpers and frame descriptors referenced;
no unused-body gain, image10277/BSS933 unchanged. KCORE remains mature
reference only; no MRES or Libgcc transformation. Investigate descriptor
specialization and residual DSH epilogues next; no new admission without
existing Policy. V88 input hashes verified, cumulative database and
selected plans in research/p10super-p10fold-20261211-v89. No production
installation, merge, or changes to shared compiler/linker binaries.
