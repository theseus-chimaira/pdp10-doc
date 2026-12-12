# LOGIN native SIXBIT and stack cost V20261212.7

2026-12-12. Isolated DAIMOS candidate on 9c4861c3886f701152c24d729557ffb0716442ab.
The operator retains cleartext PASSWD for now; KDF provisioning remains
0.9 work. No kernel, stack reserve, INIT, DSH or Policy change.

## Size and lifetime

| Variant | DXR image | BSS | APR initial user words (geometry) |
| --- | ---: | ---: | ---: |
| Fresh original GCC | 2449 | 173 | 4096 |
| V20261212.2 | 1084 | 0 | 3072 |
| V20261212.7 | 1006 | 0 | 2048 |

The loader adds origin 16 and fixed stack reserve 1024, then rounds
in 1024-word quanta. V7 unrounded 2046, two words of margin.
KCC PDP-6-compatible candidate image 1303, BSS 0, DXRCHECK PASS only.
GCC main 61, find_account 42, getline 8, exec_shell 85,
DATE 1 and ulog_event 132 compiler frame words, not additive across
sequential phases. Exact stored SIXBIT password length bounds the
streaming comparison; mismatch and overflow drain the entire line.
No duplicate entered password array. No changes to account grammar,
admitted valid lengths, no-echo or session/credential transition.
The EXEC scratch uses the existing 127-character record limit: username
n, home h, shell s obey n+h+s <= 120 after delimiters and numeric fields;
s <= 96 from SHELL=; seven records contain 3s+h+2n+59 <=395 payload
characters, plus <=35 padding characters and ten headers. The bound is
81 words, without new verification, dynamic allocation or lowered limits.
Native library helpers retained. LOGIN-only guards omit unused u_crlf
and u_config_word; CRT0 handles main return. Combined error strings
change newline attempts after a failed terminal write, not ordinary output.

## Measured PDP-6 runtime

96 KW SIMH disk/full boot, GCC minimal DSH. Ordinary password/no-echo,
wrong password, home, privilege-drop path, environment and respawn PASS.
Separate clock-off 31/63 length limits, overlong rejection, empty ROOT
password, DATE and shell start PASS on installed and private observer SIMH.
V106 read-only observer rebound to exact LOGIN text and kernel map:
initial VM 2048, observed peak VM 2048, physical PROCESS 2048 + U-area
328 = 2376 words. Other resident tables/descriptor overhead separate.
First lifecycle: initial SP 1032, max 1228, +196 words, 12339 sampled
instructions, stack/BRK bad=0. Stack area starts at 1024; observed peak
204 words above that boundary (not a written-word watermark or a proof
of a universal bound). Second root lifecycle reaches same 1228, no
reported invalid stack/BRK marker. These are active user-context MM
observations, not a physical PURE DROP/idle-retained measurement.
GCC exact DXR SHA256
1b76eaa68d54766cadb80f7d85392280262af84f369809d15f30a1414ace4dec.

## Limits and policy

LOGCTL APPEND maps a full caller-owned 128-word record and writes its
magic/sequence/trailer. A smaller buffer is not legal with this ABI.
Existing EXEC has fixed 1024 stack words; no per-program stack policy
was found. Smaller reserve alone cannot reduce V7 below 2 KW with APR
rounding. RAW PURE prefix dropping is an existing separate mechanism;
zero-tail is opt-in and not generally applicable to live C stack data.
No new verifier, reduced stack policy, PURE enablement, install, commit
or merge. No AAP/KA10 runtime, 32 KW boot, or worst-case stack proof.

Tests in daimos-testkit:
- tests/validation/daimos-login-password-v20261212-2.sh
- tests/experiments/daimos-login-stack-observer-20261212-v7.py

Evidence: $HOME/tmp/login-opt-v20261212-3.4ukUG8 (source experiments,
linked DXR, map, observer, logs); runtime $HOME/tmp/daimos-login-password-v20261212-2.9INpdu,
.5d63r8 and .vfTkup (same basename). Earlier streaming candidate V3
1122 words and simple fold 2 words were not selected.

## V8 PURE functional qualification (2026-12-12)

The opt-in GCC target `make -C userland COMPILER=gcc login-pure-v20261212-8`
reproduces the 1008-word immutable image with two TEXT padding words,
zero DATA/BSS and unchanged 1024-word stack reserve. SHA256:
5af6da8e1d83fb09e6faa6fa0f3db9e1eff9bd7f6b16f96a8628cbe8fcf0e067.
Default V7 image unchanged. RAW prefix/suffix geometry is 1024/1024
words in a 2048-word APR. The resulting 1352-word process-owned
retention including U-area is calculated, not physically measured.

On installed SIMH 65e27fdb, the V8 D6FS login regression passes. On a
private 64 KW three-member TSFS image with full INIT, two INITTAB
entries and an empty diagnostic FSTAB, CTY ROOT login, DSH EXEC, EXIT
and fresh LOGIN prompt pass in 424 seconds of a 900-second wall budget.
The earlier 240-second boot limit was insufficient. Minimal INIT is
not required for this lifecycle. The testkit probe is
`probes/daimos-login-tsfs-respawn-v20261212-14.txt` (existing v4 harness).
The RAW native MM geometry suite v1921 passes all six FULL reply
faults, five geometry cases and seven negative cases after updating
its source anchors, without changing production kernel logic.
This functional gate does not qualify TSFS nonroot password input,
physical LOGIN DROP/RESTORE, or production PURE enablement.
