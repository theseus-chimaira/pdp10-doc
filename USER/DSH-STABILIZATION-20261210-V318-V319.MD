# DSH V317 stabilization, V318/V319

The exact V317 DXR remains unchanged: initial and observed peak VM
12288 words in both maximum-pressure cases. The new stabilization
runs use the existing observer and 96K GCC kernel fixture.

## DCS receive stall

On the original simulator, a profile run reproduced the timeout after
11 successful probes. The worker had exited and only WAI of WAIT
had been echoed. 22 DCS input characters were queued. The final 8192
history instructions were all in proc_idle_loop. This captured failure
is a terminal receive stall, not evidence of a shell WAIT syscall hang.

The original pdp6_dcs.c clears the device interrupt in dcs_doscan on
every poll and only sets it on a fresh scanner stop. Repeated polls
can thus discard the interrupt request before service. V318 attempted
to infer pending from the stopped state; its initial state generated
an erroneous request and login failed. V319 instead records actual
receive and transmit scanner hits in two internal STATUS bits.
Release/reset clears the applicable latch. PIA zero suppresses
delivery without discarding the hit. KA10 behavior is unchanged.
The preexisting TX correction is preserved. No guest words added.

The direct scanner regression (actual scanner function, isolated PI
bus) rejects original with exit3 and V318 with exit1, accepts V319
with exit0. It is not a hardware equivalence proof. The two complete
V319 profile runs each pass all 56 probes plus harness acceptance.

## Further checks

| Run | Probes | VM peak | BRK peak | SP peak |
| --- | ---: | ---: | ---: | ---: |
| V319 profile 1 | 56 | 12288 | 12288 | 11990 |
| V319 profile 2 | 56 | 12288 | 12288 | 11990 |
| V319 function depth | 15 | 12288 | 12288 | 12133 |
| V319 V166 swap pressure | 7 | 12288 | 12288 | 11821 |

Three nested function calls succeed, a fourth and self-recursion
beyond the limit are refused with status2. The existing V166 pressure
fixture reports SWAPPED 2. This confirms pressure and scoped child
swap behavior, not an observed swap cycle of the V317 shell itself.
The kernel source preserves the full non-PURE extent on swap because
the skipped text prefix is zero. Direct DSH swap-out/in, exhaustive
combined stack-depth workloads and post-init DATA reachability remain
unqualified. No universal peak bound claimed.

No DSH, kernel, compiler, resource limit or production changes.
The simulator correction is private and not installed or merged.
Research: daimos-tools/research/p10super-v318-v319/.
Tests: daimos-testkit/tests/host/daimos-dcs-scan-pending-20261210-v319.*
and probes/daimos-dsh-call-depth-20261210-v319.txt.
Evidence: HOME/tmp/dsh-stabilize-20261210-v318.f6Shw8.
