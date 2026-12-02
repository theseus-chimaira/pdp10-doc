# p10perf v9: KL10 diagnostic timing references

The reference CLI retains the original five machine datasets,
with byte-identical default output. Two supplementary KL10
datasets are now selectable:

    p10perf reference --machine kl10 --dataset dfkfb
    p10perf reference --machine kl10 --dataset zotz

The files kl10-dfkfb-v1.tsv and kl10b-zotz-v1.tsv are installed
under share/daimos-tools/p10perf-reference-v1. The default KL10
dataset retains the nine previously published class timings.
Selecting a supplementary dataset for another processor fails.

## DEC DFKFB

Source: EK-0KL20-IN-001, KL10-Based DECSYSTEM-20 Installation
Manual (1978), section 10.2.3, printed pp. 10-26--10-28.
https://www.filibeto.org/dec/hardware/EK-0KL20-IN-001.pdf

All 53 values were checked visually against the original scanned
pages (PDF pages 103--105, one-based). The printed diagnostic
header identifies version 0.1, SV 0.11, CPU G0, MCV 126,
MCO 0, HO 30, 60 Hz and zero switches. Clock source NORMAL,
rate FULL, AC block 0, CACHE: 0 1 2; 40 ns basic clock.
The specific CPU model is not stated in this diagnostic header.

The primary source prints STEOM 0 in case 9; retain this label
and note the likely SETOM typo rather than silently correcting it.
Case 51 BLT AC to memory is 1.88 us (1880 ns), not 1.88 ms
as transcribed in KLH10 doc/dfkfb.txt. All other numeric values
agree with that transcription.

## DEC-2065 ZOTZ

Source: Kenneth L. Harrenstien, KLH10 doc/dfkfb.txt, local
checkout 0525d33:
https://github.com/PDP-10/klh10/blob/master/doc/dfkfb.txt

The author describes actual ZOTZ user-mode measurements on
a DEC-2065 KL10 Model B with MCA25 cache, reorganized into
DFKFB case order. This is not a DFKFB diagnostic run.
There are 46 measured entries; cases 1, 27--30, 52--53
are explicitly unknown. No clock rate is inferred.

Neither table supplies universal per-opcode costs, guaranteed
cache-hit latency, or independent additive addressing penalties.
The cases have different operand, loop, cache and mode
conditions. Do not mix the two configurations into a single
model or treat their differences as a cache-only effect.

The KLH10 checkout includes run/dfkfb/dfkfb-all.savh and the
corresponding startup configuration. The README documents
license conditions. The binary was not executed or redistributed.
The original diagnostic source and loop setup remain to be
recovered. A dynamic KL10 model is not implemented by this
reference extension.

## Verification

Registered testkit test tools/test-p10perf-kl10-reference-v1.py
passes from source, private staged installation and shared
installed analyzer. It checks all 53 DEC numeric values, page
attribution, unknown ZOTZ values and selector validation.
Original five reference outputs are byte-identical to v8.
The existing reference suite and installed KS10 profile suite
pass. The script ownership audit reports zero issues.

The p10perf-v9 analyzer retains the KS10 class observer support
from v8 without changing its report or comparison code.
The KS10 reference subtotal is not calibrated elapsed time;
see P10PERF-KS10-REFERENCE-PROFILE-20261202-V1.MD.

Evidence: HOME/tmp/p10perf-kl10-reference-v1.Dkt6vFkV,
kl20-install.pdf and kl20-10-26-v1.jpg through
kl20-10-28-v1.jpg. Web PDF screenshot retrieval failed;
the original scan was downloaded and rendered locally instead.

SHA256 original PDF:
0c0cf65f578fcde7ccd09340702ac9bc51748d244e8d5969cc10240042686fd0

SHA256 local KLH10 dfkfb.txt:
5baa814a598444d792941637e57bf6e86d8e8e29cc5760e38ae9bedc0a587821

Installed analyzer SHA256:
26b830ebe57ddf19a5266bdb1e5edf380ea754d9f9ef87791045827b54c3c3a8

Previous analyzer retained at HOME/tmp/p10perf-v9-install.z6ywDF25.
