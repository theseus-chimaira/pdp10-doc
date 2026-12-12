# P10OBJOPT argument-copy frame helpers V98

2026-12-11. Reuse existing V301 native71 closed-C push-frame helpers.
Two reviewed DSH groups: push2 followed by MOVE11,1 / MOVE10,2 in
four named compiler functions, push3 followed by MOVE10,1 / MOVE12,2
in four named compiler functions. Duplicate only the existing push
helper body plus the two argument copies before its existing JRST(7).
Keep original push order, input arguments and stack geometry. No extra
transfer, stack word, or new scratch register. XARGS three push2 sites
all copy MOVE10,1 / MOVE11,2; all references match, so replace the original
helper rather than duplicate it. Source binding by exact reassembly.
No handwritten assembly callers changed; no general outliner or new
verification scheme or admission rule. Existing Policy remains unchanged.

DSH four coherent linked alternatives:10240,10237,10238,10235 words;
BSS933 and fold41 unchanged. Selected both groups save5 image words.
XARGS reference737 ->733, BSS413, fold0. Total six DXRCHECK PASS,
two reference image hashes match V96/V90, DSH startup adjacency4/4.
Actual generated helpers tested on PDP6 and KA10:4/4 PASS, arguments,
callee-save words/order and restored SP. Testkit driver
 daimos-p10objopt-frame-args-20261211-v98.sh. Frozen V363 guest with
V97 expanded profile65/65 PASS, PS12288 sample not high-water.
DSH selected SHA256 342ad08a5f7d18959220049fdaafab82f5cc24c5f54344d2345668c8b47aa76a.
XARGS selected SHA256 b81dedc33ff6dc8f4b3d5a3b0e8a212dac637016f9355f449b3d74618a3cb4f3.
No full XARGS execution, peak memory or timing measurement. No fixed
TEXT target. No KCORE/MRES change, production installation or merge.
Research p10super-p10fold-20261211-v98 retains generator, selected
plans, source site records, tests and cumulative DB. All8438 previous
hashes verified. Next examine reuse of byte-pointer arithmetic and
SIXBIT library leaves before considering a general outliner.
