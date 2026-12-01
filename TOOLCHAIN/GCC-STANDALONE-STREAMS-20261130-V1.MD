# GCC standalone console streams (v1)

Status: verified GCC-only test environment, 2026-11-30.

The installed GCC freestanding stdio.h intentionally provides memory
formatting only. The standalone testkit now selects an explicit
stdio.h overlay for stdio-opt-1.c, stdio-opt-3.c, gofast.c and the
new gcc-console-streams-v1.c regression. The installed default header
and production GCC/DAIMOS libc are not changed by this adapter.

`support/gcc/console-streams-v1.c` implements fputc, fputs, fwrite,
fprintf, ferror and clearerr using the existing native console sink
and GCC v3 streaming formatter. stdout and stderr are distinct
logical unbuffered output streams on the same physical console;
each has one word of persistent error state. fwrite returns completed
item counts, checks zero sizes before writing, and avoids multiplying
size by count. The sink rejects unsupported nine-bit characters and
waits for real device completion. No heap, buffer or fake success
provider is used. Input, fopen, file-backed streams and general
hosted stdio are outside this adapter's scope.

The runner compiles only referenced, missing entry points and never
replaces a test's own fputs or fprintf. The formatter and console
sink are selected only when needed. KCC remains unchanged.

## Validation

- 12 historical GCC compile_fail cells now compile and link; seven
  PASS and five reach genuine guest execution failures. The remaining
  failures are stdio-opt-1.c PDP-6 O2/Os and stdio-opt-3.c PDP-6
  O1/O2/Os. These builtin optimization defects are not repaired here.
- New GCC-only regression: 44/44 native cells and exact transcripts
  PASS, including return counts, partial writes, independent error
  state, rejected characters and error clearing.
- Existing GCC standalone-console guard: 44/44 PASS and exact
  transcripts unchanged. Host selection controls PASS.

Evidence: `$HOME/tmp/gcc-streams-v1.3KU00TUt/` and
`$HOME/tmp/gcc-math-v1.RGTD4L62/originals-installed-v1/`.
Exact original transitions are in testkit
`manifests/PDP10-GCC-COMPILE-REPLAY-20261130-v1.tsv`.

The production hosted FILE/OS API remains an open library task.
