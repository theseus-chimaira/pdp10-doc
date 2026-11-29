# GCC v60m: addressable narrow stack parameters

GCC commit `9f21aa5d`; testkit commit `8788a2a3`.

The v60l scalar-extraction investigation exposed a separate optimized
compilation failure when a byte or halfword parameter is addressed.
Virtual-register instantiation encountered a SUBREG of a ZERO_EXTRACT
of a stack MEM, with a matching zero-extended narrow register source.
The previous canonicalization was restricted to QImode and duplicated.
The shared helper now recognizes exact lowpart QI/HI extracts and
normalizes matching assignments before virtual-stack instantiation.
Self-copy removal is restricted to identical side-effect-free extracts.
No target ABI change or additional runtime storage is introduced.

The original reproducer is registered as
`tests/semantic/regression/gcc-addressed-stack-parm-v60m.c`.
Baseline v60l: 11 passes, 33 compiler ICEs. Candidate and installed v60m:
44/44 passes each. Broad comparison: 324 identical status keys
(288 runtime passes, 36 compile-only), no new failures.

Evidence: `$HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h`,
`addressed-parm-guards-before-v60m`, `addressed-parm-guards-stage-v60m`,
`addressed-parm-installed-v60m`, `ice-gdb-v60m.log`.
Installed from `install-v60m/local.tar.gz` into `$PDP10_PREFIX`.
Archive SHA256: b3636251de0cb95d2f1ca4d72fa3618e467899e471877d6d18b9174866b72df8.
Installed cc1 SHA256: 735028bedd2b0be8d38f46a041ffa0f34b1100a8c11d7fe8f6c413fb817ecf59.
